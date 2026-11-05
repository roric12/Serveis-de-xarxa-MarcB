# Auditoria de resolució de noms: Innovació Tecnològica del Maresme S.L.

**Empresa consultora:** TechCloud Solutions
**Tècnic:** [OMPLE: Nom i cognoms]
**Mòdul:** Serveis en xarxa (2n SMX)
**Data:** 05/11/2026

<!-- Abans de lliurar: omple els [OMPLE] (nom, enllaç del vídeo i durada) i esborra aquest comentari. -->

## Índex

1. [Píndola formativa](#1-píndola-formativa)
2. [Entorn de treball](#2-entorn-de-treball)
3. [Part A. Diagnosi amb dig](#3-part-a-diagnosi-amb-dig)
4. [Part B. Comprovació amb nslookup](#4-part-b-comprovació-amb-nslookup)
5. [Part C. Resolució local amb mDNS](#5-part-c-resolució-local-amb-mdns)
6. [Conclusions i recomanacions per al client](#6-conclusions-i-recomanacions-per-al-client)
7. [Fonts i eines consultades](#7-fonts-i-eines-consultades)

---

## 1. Píndola formativa

**Enllaç al vídeo:** [OMPLE: enllaç de YouTube (no llistat) o Google Drive amb permís de visualització obert]

**Durada:** [OMPLE: mm:ss]

El vídeo explica el funcionament del DNS al personal tècnic del client fent servir el mapa conceptual següent, que cobreix: concepte de DNS, gestió de dominis, arquitectura, estructura jeràrquica, procés de resolució, tipus de zones i resolució local amb mDNS.

![Mapa conceptual DNS](captures/mapa_conceptual_dns.png)

---

## 2. Entorn de treball

| Element | Valor |
|---|---|
| Sistema operatiu | Zorin OS (base Ubuntu 24.04), DiG 9.18.39 |
| Virtualització | Oracle VirtualBox |
| Nom de l'equip (*hostname*) | `usuari-VirtualBox` |
| Interfície 1 | `enp0s3`, mode **NAT**, IP `10.0.2.8/24` (DHCP de VirtualBox) |
| Interfície 2 | `enp0s8`, IP `192.168.56.104/24` |
| Ruta per defecte | `default via 10.0.2.1 dev enp0s3` |
| DNS efectiu | Resolutor local `127.0.0.53` (systemd-resolved), que reenvia a `172.0.2.201` i `172.0.2.200` (DNS de la xarxa del centre, domini `thematrix.local`) |

### Observació sobre la interfície 2

L'enunciat demana que la segona interfície estigui en mode **adaptador pont** amb una IP estàtica. A la màquina utilitzada, `enp0s8` té l'adreça `192.168.56.104/24` marcada com a `dynamic`. Aquest rang és el de la xarxa **només amfitrió** (*host-only*) de VirtualBox i l'adreça l'ha assignat el seu DHCP.

Per complir el requisit caldria canviar l'adaptador 2 a **Adaptador pont** a VirtualBox i configurar la IP estàtica amb NetworkManager:

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name pont-estatica \
  ipv4.method manual ipv4.addresses <IP/prefix> \
  ipv4.never-default yes ipv6.method disabled
sudo nmcli connection up pont-estatica
```

L'opció `ipv4.never-default yes` evita que la interfície pont creï una segona ruta per defecte. D'aquesta manera el trànsit cap a Internet continua sortint per la NAT.

### Comprovació de les dues interfícies

```bash
ip a
```

![Sortida de ip a](captures/01_ip_a.png)

Es comprova que `enp0s3` té l'adreça `10.0.2.8/24`, assignada pel DHCP de la NAT de VirtualBox, i que `enp0s8` té l'adreça `192.168.56.104/24`, assignada pel DHCP de la xarxa només amfitrió. Totes dues interfícies estan en estat `UP`.

```bash
ip route
resolvectl status
```

![Rutes i DNS](captures/02_ip_route_resolvectl.png)

Només hi ha una ruta per defecte, `default via 10.0.2.1 dev enp0s3`, de manera que la sortida a Internet és per la NAT. `resolvectl status` mostra que el sistema fa servir el resolutor local de systemd-resolved (`resolv.conf mode: stub`), que reenvia les consultes als servidors **`172.0.2.201`** (actual) i **`172.0.2.200`**, amb el domini de cerca `thematrix.local`. La interfície `enp0s8` no té cap DNS assignat (`Current Scopes: none`), cosa correcta perquè no ha de fer servir aquesta interfície per resoldre noms d'Internet.

---

## 3. Part A. Diagnosi amb `dig`

### Comanda 1: consulta del registre A

```bash
dig tecnocampus.cat A
```

![dig A](captures/03_dig_A.png)

| Dada | Valor obtingut |
|---|---|
| Estat | `NOERROR` |
| IP de resposta | `108.157.113.59`, `108.157.113.90`, `108.157.113.8`, `108.157.113.83` |
| TTL | `60` segons |
| Servidor que ha respost | `127.0.0.53#53` (UDP), que reenvia a `172.0.2.201` |
| Temps de consulta | 21 ms |

**Anàlisi:**

La consulta retorna **quatre registres A** per a `tecnocampus.cat`. Que un nom tingui diverses IP permet **repartir la càrrega i tenir alta disponibilitat**: si una adreça no respon, el client pot fer servir una altra. Com es veurà a la comanda 4, aquestes adreces pertanyen a la xarxa de distribució de continguts **Amazon CloudFront**.

El **TTL és de només 60 segons**. Els resolutors poden guardar la resposta a la memòria cau durant un minut com a màxim abans de tornar-la a demanar. És un valor baix, típic de les CDN, perquè així poden canviar ràpidament les IP que reben els clients.

El servidor que respon és `127.0.0.53`. No és un servidor extern: és el **resolutor local (*stub resolver*) de systemd-resolved**, que reenvia la consulta al DNS del centre, `172.0.2.201` (vegeu `resolvectl status` a la secció 2). Els flags `qr rd ra` indiquen que és una resposta, que hem demanat recursió i que el servidor l'ofereix. No hi apareix el flag `aa`, de manera que la resposta **no és autoritativa**.

### Comanda 2: servidors de noms (NS)

```bash
dig tecnocampus.cat NS
```

![dig NS](captures/04_dig_NS.png)

**Servidors autoritatius obtinguts:**

| # | Servidor de noms | IPv4 | IPv6 |
|---|---|---|---|
| 1 | `ns-1071.awsdns-05.org` | `205.251.196.47` | `2600:9000:5304:2f00::1` |
| 2 | `ns-1689.awsdns-19.co.uk` | `205.251.198.153` | `2600:9000:5306:9900::1` |
| 3 | `ns-130.awsdns-16.com` | `205.251.192.130` | `2600:9000:5300:8200::1` |
| 4 | `ns-535.awsdns-02.net` | `205.251.194.23` | `2600:9000:5302:1700::1` |

**Anàlisi:**

Els registres **NS** indiquen quins servidors són **autoritatius** per a la zona `tecnocampus.cat`, és a dir, quins tenen les dades oficials del domini. Tots quatre pertanyen a **Amazon Route 53**, el servei de DNS gestionat d'AWS. Per tant, el titular té la zona delegada a Amazon.

La configuració és **molt redundant**: hi ha quatre servidors, i cadascun és sota un TLD diferent (`.org`, `.co.uk`, `.com` i `.net`). Així, si un TLD sencer tingués problemes, el domini continuaria resolent-se. L'`ADDITIONAL SECTION` ja inclou les adreces IPv4 i IPv6 de cada servidor, i el resolutor no les ha de buscar a part.

Aquests registres també formen la **delegació**: la zona `.cat` publica aquests NS perquè els resolutors sàpiguen a qui han de preguntar per `tecnocampus.cat`.

El TTL dels registres és `11624` segons, una xifra que no és rodona. És el temps que **queda** a la memòria cau del resolutor. A més, el temps de consulta és de només **3 ms**, la qual cosa indica que la resposta ja era a la cau.

### Comanda 3: registre SOA

```bash
dig tecnocampus.cat SOA
dig tecnocampus.cat SOA +multiline
```

![dig SOA](captures/05_dig_SOA.png)

![dig SOA multiline](captures/05b_dig_SOA_multiline.png)

| Camp | Valor | Significat |
|---|---|---|
| mname | `ns-1071.awsdns-05.org.` | Servidor primari de la zona |
| **rname** | `awsdns-hostmaster.amazon.com.` → **`awsdns-hostmaster@amazon.com`** | Correu de l'administrador |
| **serial** | **`1`** | Versió de la zona |
| refresh | `7200` s (2 hores) | Cada quant els secundaris comproven si hi ha canvis |
| retry | `900` s (15 minuts) | Temps abans de reintentar si la comprovació falla |
| expire | `1209600` s (2 setmanes) | Temps màxim que un secundari usa la còpia sense poder actualitzar-la |
| minimum | `86400` s (1 dia) | TTL de les respostes negatives (cau negativa) |

**Anàlisi:**

El registre **SOA** (*Start of Authority*) descriu la zona. El servidor primari indicat és `ns-1071.awsdns-05.org`, el primer dels NS de la comanda 2.

El camp **rname** és `awsdns-hostmaster.amazon.com.`. El primer punt substitueix l'arrova, de manera que el correu de l'administrador és **`awsdns-hostmaster@amazon.com`**. És un contacte genèric d'Amazon, no del titular del domini. Això és habitual quan la zona està allotjada a Route 53.

El **número de sèrie és `1`**. No fa servir el format de data `AAAAMMDDNN`. Route 53 no fa transferències de zona clàssiques entre primari i secundaris (AXFR/IXFR): replica les dades internament entre els seus servidors i no necessita incrementar el serial a cada canvi. Per això el valor es manté a 1.

Entre les dues consultes, el TTL del registre baixa de `317` a `282` segons i el temps de consulta passa a **0 ms**. És una prova directa que la segona resposta ve de la **memòria cau** i que el TTL va comptant cap enrere.

### Comanda 4: resolució inversa

```bash
dig -x 108.157.113.59
```

![dig -x](captures/06_dig_x.png)

**Anàlisi:**

La consulta inversa converteix la IP en un nom del domini especial `in-addr.arpa`, amb els octets en ordre invers: `59.113.157.108.in-addr.arpa.`, i hi demana el registre **PTR**.

El registre PTR retorna **`server-108-157-113-59.mad56.r.cloudfront.net.`**. D'aquest nom se'n treuen dues conclusions:

- La IP pertany a **Amazon CloudFront**, la xarxa de distribució de continguts d'Amazon. La web de `tecnocampus.cat` se serveix des d'una CDN, no des d'un servidor propi.
- `mad56` indica un node de CloudFront situat a **Madrid**, el més proper a nosaltres.

El nom **no coincideix amb `tecnocampus.cat`**. La zona inversa no la gestiona el titular del domini, sinó qui administra el bloc d'adreces IP, en aquest cas Amazon. Això demostra que **la zona directa i la inversa són independents**.

---

## 4. Part B. Comprovació amb `nslookup`

### Comanda 5: consulta no autoritativa

```text
$ nslookup
> set type=A
> tecnocampus.cat
```

![nslookup no autoritativa](captures/07_nslookup_no_autoritativa.png)

**Anàlisi:**

La consola mostra `Server: 127.0.0.53` i les quatre IP `108.157.113.83`, `.8`, `.90` i `.59`, precedides del text **`Non-authoritative answer`**.

La resposta és **no autoritativa** perquè no la dona cap dels servidors que tenen la zona `tecnocampus.cat` (els servidors de Route 53 de la comanda 2). La dona un **resolutor recursiu**: primer el resolutor local de systemd-resolved i després el DNS del centre (`172.0.2.201`). Aquest resolutor l'ha obtinguda d'un altre servidor seguint el procés iteratiu (arrel → `.cat` → autoritatiu) o l'ha tret de la seva **memòria cau**. Les dades són correctes, però són una còpia, i el servidor que respon no té autoritat sobre la zona.

### Comanda 6: consulta autoritativa directa

```text
$ nslookup
> server ns-1071.awsdns-05.org
> tecnocampus.cat
```

![nslookup autoritativa](captures/08_nslookup_autoritativa.png)

**Anàlisi:**

Ara el servidor consultat és **`ns-1071.awsdns-05.org` (`205.251.196.47`)**, el primer servidor autoritatiu de la comanda 2. **El text `Non-authoritative answer` ha desaparegut**: la resposta ve directament del servidor que té les dades oficials de la zona.

Un detall important és que les IP obtingudes (**`18.172.213.8`, `.22`, `.97` i `.110`**) **no són les mateixes** que a la comanda 5 (`108.157.113.x`). No és un error. Totes són adreces de CloudFront, i Route 53 retorna nodes diferents segons des d'on es fa la pregunta (**resolució per geolocalització o latència**). A la comanda 5 qui preguntava a Amazon era el DNS del centre. A la comanda 6 la pregunta surt directament de la nostra màquina, i Amazon tria un altre grup de nodes. El TTL de 60 segons de la comanda 1 és el que permet a la CDN fer aquests canvis tan ràpid.

| | Comanda 5 | Comanda 6 |
|---|---|---|
| Servidor | `127.0.0.53` → `172.0.2.201` (resolutor) | `ns-1071.awsdns-05.org` (autoritatiu) |
| Tipus de resposta | No autoritativa | Autoritativa |
| Origen de la dada | Resolutor recursiu / cau | Zona oficial a Route 53 |
| IP | `108.157.113.8`, `.59`, `.83`, `.90` | `18.172.213.8`, `.22`, `.97`, `.110` |

---

## 5. Part C. Resolució local amb mDNS

### Nom de l'equip i servei Avahi

```bash
hostname
systemctl status avahi-daemon
```

![hostname i avahi](captures/09_hostname_avahi.png)

El nom de l'equip és **`usuari-VirtualBox`** i el servei `avahi-daemon`, que implementa mDNS a Linux, està **actiu** (`active (running)`). La línia `avahi-daemon: running [usuari-VirtualBox.local]` mostra que l'equip anuncia el nom **`usuari-VirtualBox.local`** a la xarxa. Als registres es veu com Avahi s'uneix al grup multicast mDNS a la interfície `enp0s8`.

### Resolució local amb Avahi

```bash
avahi-resolve -n usuari-VirtualBox.local
avahi-resolve -4 -n usuari-VirtualBox.local
```

![avahi-resolve IPv6](captures/11_avahi_resolve.png)

![avahi-resolve IPv4](captures/11b_avahi_resolve_ipv4.png)

El nom `usuari-VirtualBox.local` es resol per mDNS sense cap servidor DNS, tant en IPv6 (`fe80::c5ec:a0a1:df4f:395d`, adreça d'enllaç local) com en IPv4 (`10.0.2.8`). Fixeu-vos que l'adreça IPv4 anunciada és la de la interfície NAT, i això explica el resultat de la prova següent.

### Prova des d'un altre equip de la xarxa

Des de l'equip amfitrió Windows:

```powershell
ping -4 usuari-VirtualBox.local
```

![Ping .local des de Windows](captures/10_ping_local_intent1_fallat.png)

**Resultat:** Windows **resol el nom** `usuari-VirtualBox.local` a l'adreça `10.0.2.8` sense cap servidor DNS ni cap entrada al fitxer `hosts`. Això demostra que la resolució per mDNS funciona. En canvi, el ping no rep resposta (`Request timed out`).

**Diagnosi:** Avahi anuncia l'adreça de **totes** les interfícies, també la de la NAT (`10.0.2.8`). Aquesta adreça pertany a una xarxa privada interna de VirtualBox i no és accessible des de l'amfitrió, per això els paquets ICMP no arriben. El problema no és de resolució de noms, sinó que l'adreça anunciada no és útil per arribar a l'equip.

**Solució proposada:** limitar Avahi a la interfície de la xarxa local (`enp0s8`), perquè només anunciï aquella adreça, i reiniciar el servei:

```bash
sudo sed -i 's/^#\?allow-interfaces=.*/allow-interfaces=enp0s8/' /etc/avahi/avahi-daemon.conf
sudo systemctl restart avahi-daemon
```

Amb aquest canvi, `usuari-VirtualBox.local` es resoldria a l'adreça de `enp0s8`, que sí que és accessible des de l'amfitrió.

### Anàlisi: funcionament de mDNS

**mDNS** (*Multicast DNS*, RFC 6762) permet resoldre noms dins d'una xarxa local **sense cap servidor DNS central**:

1. L'equip que vol trobar `usuari-VirtualBox.local` envia la pregunta a l'adreça multicast **`224.0.0.251`** (`ff02::fb` en IPv6), pel port **UDP 5353**. La reben tots els equips de l'enllaç local.
2. Només respon l'equip que té aquest nom, amb la seva adreça IP.
3. Qui pregunta guarda la resposta a la cau durant el TTL.

Fa servir el mateix format de missatge que el DNS convencional, però no consulta cap servidor (DNS convencional: port 53; mDNS: port 5353). Els noms acaben en **`.local`**, un domini reservat per a aquest ús. El multicast no travessa els routers, de manera que **només funciona dins del mateix segment de xarxa**. A Linux l'implementa **Avahi** i a macOS, **Bonjour**.

**Avantatge:** és **zero configuració**. En una xarxa petita sense servidor DNS (una oficina, impressores, dispositius IoT) els equips es poden trobar pel nom només connectant-se, sense administrar cap zona ni editar el fitxer `hosts` de cada equip. **Limitacions:** no serveix entre xarxes diferents, no té el control ni la seguretat d'un DNS corporatiu i, com s'ha vist a la prova, en equips amb diverses interfícies cal controlar quina adreça s'anuncia.

---

## 6. Conclusions i recomanacions per al client

- El domini `tecnocampus.cat` resol correctament. La zona està allotjada a **Amazon Route 53**, amb quatre servidors autoritatius sota quatre TLD diferents, i la web se serveix des de la CDN **Amazon CloudFront**, amb quatre IP i un TTL de 60 segons.
- Les respostes que reben els equips són **no autoritatives**: passen pel resolutor local i pel DNS de la xarxa (`172.0.2.201`). És el comportament normal. Les consultes repetides baixen de 21 ms a 0–3 ms gràcies a la memòria cau.
- L'autoritatiu retorna IP diferents de les del resolutor perquè la CDN tria el node segons l'origen de la consulta. Si hi ha problemes intermitents en accedir a una web d'aquest tipus, cal comparar les respostes de diferents resolutors (`dig @servidor`) abans de concloure que hi ha un error de DNS.
- **Recomanació important:** la xarxa fa servir `thematrix.local` com a domini intern. El sufix `.local` està reservat per a mDNS (RFC 6762) i pot provocar conflictes entre el DNS corporatiu i mDNS en equips Linux i macOS. Per a una xarxa empresarial es recomana un domini intern propi, com ara un subdomini d'un domini registrat (`intern.empresa.cat`), o el sufix reservat `home.arpa`.
- En equips amb diverses interfícies, cal configurar Avahi perquè només anunciï la interfície de la xarxa local. Si no, els altres equips poden rebre adreces que no són accessibles.

---

## 7. Fonts i eines consultades

**Documentació:**

- Apunts del mòdul: *Serveis de noms: introducció al DNS* (`07_ServeisDeNoms.md`).
- RFC 1034 i RFC 1035: *Domain Names*.
- RFC 6762: *Multicast DNS*.
- IANA, *Root Zone Database*: <https://www.iana.org/domains/root/db/>
- Documentació d'Amazon Route 53 sobre els registres NS i SOA: <https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html>
- Pàgines del manual: `man dig`, `man nslookup`, `man nmcli`, `man avahi-daemon.conf`.

**Eines utilitzades:** VirtualBox, Zorin OS, `dig`, `nslookup`, `nmcli`, `ip`, `resolvectl`, Avahi (`avahi-daemon`, `avahi-resolve`), PowerShell (`ping`).

**Declaració d'ús d'IA generativa:**

S'ha fet servir **Claude (Anthropic)** com a suport per a:

- Organitzar el mapa conceptual i el guió del vídeo a partir dels apunts del mòdul.
- Preparar la guia de comandes, l'estructura d'aquest document i la redacció de les anàlisis a partir de les meves captures.
- Diagnosticar el resultat de la prova de mDNS (adreça de la NAT anunciada per Avahi).

Totes les comandes s'han executat a la meva màquina virtual i les dades i captures corresponen als resultats que he obtingut jo. He revisat i validat tot el contingut.
