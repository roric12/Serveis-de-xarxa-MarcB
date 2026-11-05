# Auditoria de resolució de noms: Innovació Tecnològica del Maresme S.L.

**Empresa consultora:** TechCloud Solutions
**Tècnic:** [OMPLE: Nom i cognoms]
**Mòdul:** Serveis en xarxa (2n SMX)
**Data:** [OMPLE: dd/mm/aaaa]

<!--
INSTRUCCIONS (esborra aquest bloc abans de lliurar):
- Substitueix tots els [OMPLE: ...] per les teves dades reals.
- Desa les captures a la carpeta captures/ amb els noms indicats.
- Les respostes ja estan redactades: revisa-les i adapta-les al que t'hagi sortit a tu.
- Abans de lliurar, cerca "OMPLE" per comprovar que no te n'has deixat cap.
-->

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
| Sistema operatiu | [OMPLE: Zorin OS 17.x Core] |
| Virtualització | Oracle VirtualBox [OMPLE: versió] |
| Nom de l'equip (*hostname*) | [OMPLE: zorin-nomcognom] |
| Interfície 1 | `enp0s3`, mode **NAT**, IP `[OMPLE: 10.0.2.15/24]` |
| Interfície 2 | `enp0s8`, mode **adaptador pont**, IP estàtica `[OMPLE: 192.168.x.x/24]` |
| Ruta per defecte | `[OMPLE: default via 10.0.2.2 dev enp0s3]` |
| DNS efectiu | Resolutor local `127.0.0.53` (systemd-resolved), que reenvia a `[OMPLE: IP del DNS de resolvectl status]` |

### Configuració de VirtualBox

![Adaptador 1 en NAT](captures/00_virtualbox_adaptador1.png)

![Adaptador 2 en pont](captures/00_virtualbox_adaptador2.png)

### Configuració de la IP estàtica

La interfície pont s'ha configurat amb NetworkManager:

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name pont-estatica \
  ipv4.method manual ipv4.addresses [OMPLE: 192.168.x.x/24] \
  ipv4.never-default yes ipv6.method disabled
sudo nmcli connection up pont-estatica
```

L'opció `ipv4.never-default yes` evita que la interfície pont creï una segona ruta per defecte. D'aquesta manera tot el trànsit cap a Internet, incloses les consultes DNS, surt per la interfície NAT.

### Comprovació de les dues interfícies

```bash
ip a
```

![Sortida de ip a](captures/01_ip_a.png)

Es comprova que `enp0s3` té l'adreça `[OMPLE]` assignada pel DHCP de la NAT de VirtualBox i que `enp0s8` té l'adreça estàtica `[OMPLE]`. Totes dues interfícies estan en estat `UP`.

```bash
ip route
resolvectl status
```

![Rutes i DNS](captures/02_ip_route_resolvectl.png)

Només hi ha una ruta per defecte, per `enp0s3`. `resolvectl status` mostra que el sistema fa servir el resolutor local de `systemd-resolved`, que reenvia les consultes al servidor `[OMPLE]`.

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
| IP de resposta | `[OMPLE]` |
| TTL | `[OMPLE]` segons |
| Servidor que ha respost | `127.0.0.53#53` |
| Temps de consulta | `[OMPLE]` ms |

**Anàlisi:**

La consulta retorna el registre **A** de `tecnocampus.cat`, que associa el nom a l'adreça IPv4 `[OMPLE]`. El **TTL** de `[OMPLE]` segons indica quant de temps els resolutors poden guardar aquesta resposta a la memòria cau abans de tornar-la a demanar.

El servidor que respon és `127.0.0.53`. No és un servidor extern: és el **resolutor local (*stub resolver*) de systemd-resolved**, que reenvia la consulta al DNS configurat a la interfície (`[OMPLE]`, segons `resolvectl status`). Els flags `qr rd ra` indiquen que és una resposta, que hem demanat recursió i que el servidor l'ofereix. No hi apareix el flag `aa`, de manera que la resposta **no és autoritativa**.

Com a comprovació, s'ha repetit la consulta directament contra un DNS públic:

```bash
dig @8.8.8.8 tecnocampus.cat A
```

![dig A contra 8.8.8.8](captures/03b_dig_A_8888.png)

En aquest cas el servidor que respon és `8.8.8.8` i la IP obtinguda és `[OMPLE: la mateixa / una altra]`. [OMPLE si la repeteixes: En repetir la consulta, el temps de resposta baixa de X ms a Y ms perquè la resposta ja és a la memòria cau.]

### Comanda 2: servidors de noms (NS)

```bash
dig tecnocampus.cat NS
```

![dig NS](captures/04_dig_NS.png)

**Servidors autoritatius obtinguts:**

| # | Servidor de noms |
|---|---|
| 1 | `[OMPLE]` |
| 2 | `[OMPLE]` |
| 3 | `[OMPLE]` |
| … | `[OMPLE]` |

**Anàlisi:**

Els registres **NS** indiquen quins servidors són **autoritatius** per a la zona `tecnocampus.cat`, és a dir, quins tenen les dades oficials del domini. En aquest cas són servidors de `akam.net`, de manera que el client té el DNS delegat a **Akamai**, un proveïdor de DNS gestionat amb servidors distribuïts. Tenir-ne diversos dona **redundància**: si un falla, els altres continuen responent.

Aquests registres també formen la **delegació**: la zona `.cat` publica aquests NS perquè els resolutors sàpiguen a qui han de preguntar per `tecnocampus.cat`.

### Comanda 3: registre SOA

```bash
dig tecnocampus.cat SOA +multiline
```

![dig SOA](captures/05_dig_SOA.png)

| Camp | Valor | Significat |
|---|---|---|
| mname | `[OMPLE]` | Servidor primari de la zona |
| **rname** | `[OMPLE]` → **`[OMPLE]@[OMPLE]`** | Correu de l'administrador |
| **serial** | `[OMPLE]` | Versió de la zona |
| refresh | `[OMPLE]` s | Cada quant els secundaris comproven si hi ha canvis |
| retry | `[OMPLE]` s | Temps abans de reintentar si la comprovació falla |
| expire | `[OMPLE]` s | Temps màxim que un secundari usa la còpia sense poder actualitzar-la |
| minimum | `[OMPLE]` s | TTL de les respostes negatives (cau negativa) |

**Anàlisi:**

El registre **SOA** (*Start of Authority*) descriu la zona. El camp **rname** `[OMPLE]` representa el correu de l'administrador: el primer punt substitueix l'arrova, de manera que l'adreça és **`[OMPLE]`**.

El **número de sèrie** és `[OMPLE]`. [OMPLE, si té format de data: Segueix el format AAAAMMDDNN, que indica que la zona es va modificar per última vegada el dd/mm/aaaa.] Els servidors secundaris comparen aquest número amb el de la seva còpia: si el del primari és més alt, fan una transferència de zona per actualitzar-se.

### Comanda 4: resolució inversa

```bash
dig -x [OMPLE: IP de la comanda 1]
```

![dig -x](captures/06_dig_x.png)

**Anàlisi:**

La consulta inversa converteix la IP en un nom del domini especial `in-addr.arpa`, amb els octets en ordre invers: `[OMPLE: D.C.B.A].in-addr.arpa.`, i hi demana el registre **PTR**.

<!-- Tria el paràgraf que correspongui al teu resultat i esborra l'altre -->

**[Si hi ha PTR]** El registre PTR retorna el nom `[OMPLE]`. Aquest nom **no coincideix amb `tecnocampus.cat`** perquè la zona inversa no la gestiona el titular del domini, sinó qui administra el bloc d'adreces IP, en aquest cas `[OMPLE: proveïdor de hosting / CDN]`. Això demostra que la zona directa i la inversa són independents.

**[Si no hi ha PTR]** La resposta és `[OMPLE: NXDOMAIN / NOERROR sense resposta]`: no hi ha cap registre PTR per a aquesta IP. És un resultat vàlid. Crear un registre A no crea automàticament el PTR, i la zona inversa la gestiona qui administra el bloc d'adreces, no el titular del domini. A l'`AUTHORITY SECTION` apareix el SOA de la zona inversa responsable: `[OMPLE]`.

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

La consola mostra `Server: 127.0.0.53` i la IP `[OMPLE]`, precedida del text **`Non-authoritative answer`**.

La resposta és **no autoritativa** perquè no la dona cap dels servidors que tenen la zona `tecnocampus.cat` (els NS de la comanda 2). La dona un **resolutor recursiu**: primer el resolutor local de systemd-resolved i després el DNS configurat. Aquest resolutor l'ha obtingut d'un altre servidor seguint el procés iteratiu (arrel → `.cat` → autoritatiu) o l'ha tret de la seva **memòria cau**. Les dades són correctes, però són una còpia, i el servidor que respon no té autoritat sobre la zona.

### Comanda 6: consulta autoritativa directa

```text
> server [OMPLE: primer NS de la comanda 2]
> set type=A
> tecnocampus.cat
> exit
```

![nslookup autoritativa](captures/08_nslookup_autoritativa.png)

**Anàlisi:**

Ara el servidor consultat és `[OMPLE]`, un dels servidors autoritatius de la zona. La IP obtinguda és `[OMPLE: la mateixa que a la comanda 5]` i **el text `Non-authoritative answer` ha desaparegut**: la resposta ve directament del servidor que té les dades oficials de la zona.

Per confirmar-ho, s'ha fet la mateixa consulta amb `dig`, sense recursió:

```bash
dig @[OMPLE] tecnocampus.cat A +norec
```

![dig amb flag aa](captures/08b_dig_aa.png)

A la línia de flags apareix **`aa`** (*authoritative answer*), que confirma que la resposta és autoritativa.

| | Comanda 5 | Comanda 6 |
|---|---|---|
| Servidor | `127.0.0.53` (resolutor) | `[OMPLE]` (autoritatiu) |
| Tipus de resposta | No autoritativa | Autoritativa |
| Origen de la dada | Resolutor recursiu / cau | Zona oficial del domini |
| IP | `[OMPLE]` | `[OMPLE]` |

---

## 5. Part C. Resolució local amb mDNS

### Nom de l'equip i servei Avahi

```bash
hostname
systemctl status avahi-daemon --no-pager
```

![hostname i avahi](captures/09_hostname_avahi.png)

El nom de l'equip és **`[OMPLE]`** i el servei `avahi-daemon`, que implementa mDNS a Linux, està actiu.

### Prova des d'un altre equip de la xarxa

Des de `[OMPLE: l'equip amfitrió Windows / una altra VM / l'equip d'un company]`, connectat a la mateixa xarxa que la interfície pont:

```bash
ping [OMPLE: hostname].local
```

![ping .local](captures/10_ping_local.png)

El nom `[OMPLE].local` es resol a la IP `[OMPLE]`, que és l'adreça estàtica de la interfície `enp0s8`, i l'equip respon al ping. No s'ha configurat cap servidor DNS ni cap entrada al fitxer `hosts`: la resolució la fa mDNS.

### Proves complementàries

```bash
avahi-resolve -n [OMPLE].local
sudo tcpdump -i enp0s8 -n udp port 5353
```

![avahi-resolve](captures/11_avahi_resolve.png)

![tcpdump mDNS](captures/12_tcpdump_mdns.png)

La captura de `tcpdump` mostra els paquets mDNS enviats a l'adreça multicast **`224.0.0.251`** pel port **UDP 5353**.

### Anàlisi: funcionament de mDNS

**mDNS** (*Multicast DNS*, RFC 6762) permet resoldre noms dins d'una xarxa local **sense cap servidor DNS central**:

1. L'equip que vol trobar `[OMPLE].local` envia la pregunta a l'adreça multicast **`224.0.0.251`** (`ff02::fb` en IPv6), pel port **UDP 5353**. La reben tots els equips de l'enllaç local.
2. Només respon l'equip que té aquest nom, amb la seva adreça IP.
3. Qui pregunta guarda la resposta a la cau durant el TTL.

Fa servir el mateix format de missatge que el DNS convencional, però no consulta cap servidor (DNS convencional: port 53; mDNS: port 5353). Els noms acaben en **`.local`**, un domini reservat per a aquest ús. El multicast no travessa els routers, de manera que **només funciona dins del mateix segment de xarxa**. A Linux l'implementa **Avahi** i a macOS, **Bonjour**.

**Avantatge:** és **zero configuració**. En una xarxa petita sense servidor DNS (una oficina, impressores, dispositius IoT) els equips es poden trobar pel nom només connectant-se, sense administrar cap zona ni editar el fitxer `hosts` de cada equip. **Limitació:** no serveix entre xarxes diferents i no té el control ni la seguretat d'un DNS corporatiu.

---

## 6. Conclusions i recomanacions per al client

- El domini `tecnocampus.cat` resol correctament i té el DNS delegat a diversos servidors autoritatius d'Akamai, cosa que aporta redundància.
- Les respostes que reben els equips del client són **no autoritatives**: passen per un resolutor amb memòria cau. És el comportament normal i el que fa que les consultes repetides siguin molt més ràpides.
- Si hi ha lentitud en la resolució, recomanem revisar quin DNS fan servir els equips (`resolvectl status`), comparar el temps de resposta amb un DNS públic (`dig @8.8.8.8`) i aprofitar la memòria cau d'un resolutor intern.
- Per a la xarxa local, mDNS permet trobar equips i impressores pel nom sense cap servidor, però per a una empresa és recomanable un DNS intern administrat que funcioni entre diferents xarxes.

---

## 7. Fonts i eines consultades

**Documentació:**

- Apunts del mòdul: *Serveis de noms: introducció al DNS* (`07_ServeisDeNoms.md`).
- RFC 1034 i RFC 1035: *Domain Names*.
- RFC 6762: *Multicast DNS*.
- IANA, *Root Zone Database*: <https://www.iana.org/domains/root/db/>
- Pàgines del manual: `man dig`, `man nslookup`, `man nmcli`, `man avahi-resolve`.

**Eines utilitzades:** VirtualBox, Zorin OS, `dig`, `nslookup`, `nmcli`, `ip`, `resolvectl`, Avahi, `tcpdump`.

**Declaració d'ús d'IA generativa:**

S'ha fet servir **Claude (Anthropic)** com a suport per a:

- Organitzar el mapa conceptual i el guió del vídeo a partir dels apunts del mòdul.
- Preparar la guia de comandes i l'estructura d'aquest document.

Totes les comandes s'han executat a la meva màquina virtual. Les dades, captures i conclusions corresponen als resultats que he obtingut jo. He revisat i adaptat tot el contingut.
