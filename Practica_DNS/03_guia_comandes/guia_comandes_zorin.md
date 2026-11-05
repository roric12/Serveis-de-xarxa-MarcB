# Guia de comandes: auditoria DNS amb Zorin OS

Aquesta guia és per **fer** la part pràctica pas a pas. El document que lliures és el [`guia.md`](../entrega/guia.md), que ja té l'estructura preparada perquè hi enganxis les captures i les dades.

**Ordre de treball:**

1. Configurar la VM (NAT + pont).
2. Posar la IP estàtica a la interfície pont.
3. Instal·lar les eines.
4. Part A: les 4 comandes `dig`.
5. Part B: les 2 consultes `nslookup`.
6. Part C: proves de mDNS.

> [!TIP]
> Fes **una captura per cada pas marcat amb 📸** i guarda-la a la carpeta `captures/` amb el nom que s'indica. Així el `guia.md` ja les mostrarà sense tocar res.

---

## 0. Configuració de la VM a VirtualBox

Amb la VM **apagada**, ves a **Configuració → Xarxa**:

| Adaptador | Mode | Detall |
|---|---|---|
| Adaptador 1 | **NAT** | Sortida a Internet. |
| Adaptador 2 | **Adaptador pont** (*Bridged Adapter*) | Nom: la targeta física del teu PC (la que fa servir per connectar-se: Wi-Fi o Ethernet). A **Avançat → Mode promiscu**, posa **Permetre-ho tot**. |

📸 `captures/00_virtualbox_adaptador1.png` i `captures/00_virtualbox_adaptador2.png`

> [!NOTE]
> Si el pont amb la Wi-Fi de l'institut no funciona (algunes xarxes bloquegen MAC virtuals), prova amb el cable Ethernet o demana al professor quina targeta fer servir.

---

## 1. Identificar les interfícies

Arrenca Zorin i obre una terminal:

```bash
ip -br a
nmcli device status
nmcli connection show
```

Hauries de veure dues interfícies, normalment `enp0s3` (NAT, IP `10.0.2.15`) i `enp0s8` (pont). Apunta:

- El nom de la segona interfície (si no és `enp0s8`, fes servir el teu a totes les comandes).
- El nom del perfil de NetworkManager associat a `enp0s8` (per exemple «Wired connection 2» o «Connexió amb fil 2»).

---

## 2. IP estàtica a la interfície pont

Fes servir **la IP i la màscara que t'hagi donat el professor**. A l'exemple faig servir `192.168.1.150/24`: canvia-la per la teva.

```bash
# Crea un perfil nou per a enp0s8 amb IP fixa
sudo nmcli connection add type ethernet ifname enp0s8 con-name pont-estatica \
  ipv4.method manual ipv4.addresses 192.168.1.150/24 \
  ipv4.never-default yes ipv6.method disabled

# Activa'l
sudo nmcli connection up pont-estatica
```

**Per què `ipv4.never-default yes`?** Perquè la sortida a Internet ha de continuar sortint per la NAT (`enp0s3`). Si la interfície pont també tingués porta d'enllaç, hi hauria dues rutes per defecte i els `dig` podrien fallar.

> [!TIP]
> Si el professor t'ha donat també porta d'enllaç i DNS, i vol que els posis, afegeix `ipv4.gateway X.X.X.X ipv4.dns X.X.X.X` i treu `ipv4.never-default yes`. Si tens dubtes, deixa-ho com a l'exemple.

Si el perfil automàtic antic es torna a activar sol, desactiva'l:

```bash
nmcli connection show            # mira el nom exacte del perfil antic de enp0s8
sudo nmcli connection modify "Wired connection 2" connection.autoconnect no
```

### Comprovació de la configuració (la rúbrica la demana)

```bash
ip a
ip route
resolvectl status
```

Has de veure:

- `enp0s3` amb `10.0.2.15/24` (NAT).
- `enp0s8` amb la teva IP estàtica.
- A `ip route`, **una sola** ruta `default via 10.0.2.2 dev enp0s3`.
- A `resolvectl status`, quins servidors DNS fa servir realment la interfície NAT.

📸 `captures/01_ip_a.png` (que es vegin les dues interfícies) i `captures/02_ip_route_resolvectl.png`

Comprova que tens Internet:

```bash
ping -c 3 google.com
```

---

## 3. Instal·lar les eines

```bash
sudo apt update
sudo apt install -y dnsutils avahi-daemon avahi-utils libnss-mdns tcpdump
```

| Paquet | Per a què |
|---|---|
| `dnsutils` | `dig` i `nslookup` |
| `avahi-daemon`, `avahi-utils` | Servei mDNS i eines `avahi-resolve` / `avahi-browse` |
| `libnss-mdns` | Que el sistema resolgui noms `.local` (per al `ping`) |
| `tcpdump` | Capturar el trànsit mDNS (prova extra) |

---

## Part A. Diagnosi amb `dig`

### Com es llegeix la sortida de `dig`

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
                ↑ si hi surt "aa", la resposta és AUTORITATIVA

;; ANSWER SECTION:
tecnocampus.cat.   300   IN   A   X.X.X.X
     ↑ nom        ↑ TTL  ↑ classe ↑ tipus ↑ dada

;; Query time: 24 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)   ← servidor que ha respost
```

- **status**: `NOERROR` (bé), `NXDOMAIN` (no existeix), `SERVFAIL` (error del servidor).
- **flags**: `qr` = és resposta, `rd` = hem demanat recursió, `ra` = el servidor la permet, `aa` = autoritativa.
- **Query time**: temps de resposta. Si repeteixes la comanda, baixarà gairebé a 0 ms perquè ja és a la **cau**. Això és una bona observació per a l'anàlisi (el client tenia problemes de lentitud).

### Comanda 1: registre A

```bash
dig tecnocampus.cat A
```

📸 `captures/03_dig_A.png`

**Què has d'apuntar:**

- **IP de resposta**: la que surt a la columna final de l'`ANSWER SECTION`. Si en surten diverses, apunta-les totes.
- **TTL**: el número després del nom (en segons).
- **Servidor que ha respost**: la línia `SERVER`.

> [!IMPORTANT]
> A Zorin la línia `SERVER` sortirà com `127.0.0.53`. **No és un error**: és el resolutor local de `systemd-resolved`, que reenvia la consulta al DNS real. Per treure bona nota, explica-ho i mostra quin és el DNS real amb `resolvectl status` (captura 02). Com a prova extra, pots preguntar directament a un DNS públic:
>
> ```bash
> dig @8.8.8.8 tecnocampus.cat A
> ```
>
> Ara `SERVER` serà `8.8.8.8`. 📸 `captures/03b_dig_A_8888.png`

### Comanda 2: servidors de noms (NS)

```bash
dig tecnocampus.cat NS
```

📸 `captures/04_dig_NS.png`

**Què has d'apuntar:** tots els noms que surten a l'`ANSWER SECTION` amb tipus `NS`. Aquests són els **servidors autoritatius** del domini (segons l'enunciat, són d'Akamai, acabats en `akam.net`). Apunta **el primer**, que el necessitaràs a la comanda 6.

Per veure també les seves IP:

```bash
dig tecnocampus.cat NS +short
dig a9-66.akam.net A +short      # canvia-ho pel primer NS que t'hagi sortit
```

### Comanda 3: registre SOA

```bash
dig tecnocampus.cat SOA
```

Per llegir-lo més fàcil, amb cada camp a una línia:

```bash
dig tecnocampus.cat SOA +multiline
```

📸 `captures/05_dig_SOA.png` (millor la versió `+multiline`)

La resposta té aquest ordre:

```text
tecnocampus.cat. 3600 IN SOA  <mname>  <rname>  <serial> <refresh> <retry> <expire> <minimum>
```

**Què has d'apuntar:**

- **mname**: servidor primari de la zona.
- **rname**: correu de l'administrador. El **primer punt és l'arrova**: `hostmaster.exemple.com.` vol dir `hostmaster@exemple.com`.
- **serial**: número de versió de la zona. Si té format `AAAAMMDDNN` (per exemple `2026103001`), indica la data de l'última modificació.
- **refresh, retry, expire, minimum**: anota'ls també (en segons) i explica breument què fan. No ho demanen, però suma rigor.

### Comanda 4: resolució inversa

Agafa la IP de la comanda 1:

```bash
dig -x X.X.X.X
```

📸 `captures/06_dig_x.png`

**Què has d'apuntar:**

- A la `QUESTION SECTION` veuràs el nom girat: `X.X.X.X` passa a ser `D.C.B.A.in-addr.arpa.` Explica que la IP s'escriu al revés.
- **Cas 1, hi ha resposta PTR**: apunta el nom que surt. Fixa't que **no és `tecnocampus.cat`**, sinó un nom de l'empresa propietària de la IP (proveïdor de hosting o CDN). La zona inversa la gestiona qui té el bloc d'IP, no qui té el domini.
- **Cas 2, no hi ha PTR** (`status: NXDOMAIN` o `ANSWER: 0`): també és un resultat vàlid. Explica que ningú ha creat el registre PTR per a aquesta IP i que una zona directa no crea automàticament la inversa.

---

## Part B. `nslookup` en mode interactiu

### Comanda 5: resposta no autoritativa

```bash
nslookup
```

Dins del prompt `>`:

```text
> set type=A
> tecnocampus.cat
```

📸 `captures/07_nslookup_no_autoritativa.png`

**Què has d'observar:**

- `Server: 127.0.0.53` (el resolutor local).
- La línia **`Non-authoritative answer:`** abans de la IP.

**Per què és no autoritativa:** la resposta no ve del servidor que té la zona de `tecnocampus.cat`, sinó d'un **resolutor recursiu** (passant pel `127.0.0.53` de `systemd-resolved`), que l'ha obtinguda d'un altre servidor o de la seva **cau**. És correcta, però és una còpia: el resolutor no té autoritat sobre aquella zona.

### Comanda 6: resposta autoritativa

Sense sortir de `nslookup`:

```text
> server a9-66.akam.net
> set type=A
> tecnocampus.cat
> exit
```

Fes servir **el primer NS de la comanda 2** (si el nom no funciona, posa'n la IP, que has tret amb `dig a9-66.akam.net A +short`).

📸 `captures/08_nslookup_autoritativa.png`

**Què has d'observar:**

- `Server:` ara és el servidor d'Akamai.
- **Ja no surt `Non-authoritative answer`**. La resposta ve directament del servidor autoritatiu de la zona.
- Compara la IP i comenta si és la mateixa que a la comanda 5.

**Prova extra amb `dig`** (molt clara per a la captura): demana-ho directament a l'autoritatiu sense recursió i mira els flags.

```bash
dig @a9-66.akam.net tecnocampus.cat A +norec
```

A la línia `flags` apareixerà **`aa`** (*authoritative answer*). 📸 `captures/08b_dig_aa.png`

---

## Part C. Resolució local amb mDNS

### 1. Comprovar el nom de l'equip i el servei

```bash
hostname
systemctl status avahi-daemon --no-pager
```

El servei ha d'estar `active (running)`. Si no ho està:

```bash
sudo systemctl enable --now avahi-daemon
```

Si tens el tallafoc activat (`sudo ufw status`), obre el port:

```bash
sudo ufw allow 5353/udp
```

📸 `captures/09_hostname_avahi.png`

### 2. Ping des d'un altre equip de la mateixa xarxa

Des d'un altre equip connectat a la **mateixa xarxa** que la interfície pont (el teu PC amfitrió, un company o una altra VM en pont):

```bash
ping <hostname>.local
```

Per exemple, si `hostname` ha dit `zorin-marc`: `ping zorin-marc.local`.

| Des d'on | Funciona? |
|---|---|
| Linux o macOS | Sí, amb Avahi o Bonjour. |
| Windows 10/11 | Normalment sí. Si falla, prova `ping -4 zorin-marc.local` o fes-ho des d'una altra VM Linux. |

📸 `captures/10_ping_local.png` (que es vegi la IP que respon: ha de ser la IP estàtica de `enp0s8`)

### 3. Proves extra (recomanades per al 10)

Des del mateix Zorin, resol el nom amb Avahi i mira quins equips anuncien serveis a la xarxa:

```bash
avahi-resolve -n $(hostname).local
avahi-browse -art | head -30
```

📸 `captures/11_avahi_resolve.png`

**Captura del trànsit mDNS**: obre dues terminals. A la primera:

```bash
sudo tcpdump -i enp0s8 -n udp port 5353
```

A la segona (o des de l'altre equip) fes el `ping <hostname>.local`. A `tcpdump` veuràs paquets cap a **`224.0.0.251.5353`**: és la prova que mDNS fa servir **multicast** pel **port UDP 5353**. Atura-ho amb `Ctrl+C`.

📸 `captures/12_tcpdump_mdns.png`

---

## Problemes habituals

| Problema | Solució |
|---|---|
| `dig: command not found` | `sudo apt install dnsutils` |
| `dig` triga i dona `timed out` | Mira `ip route`: només hi ha d'haver una ruta `default`, la de `enp0s3`. |
| `enp0s8` no té IP | `sudo nmcli connection up pont-estatica` i comprova que l'adaptador 2 estigui activat a VirtualBox. |
| El ping `.local` no respon | Comprova que tots dos equips són a la mateixa xarxa, que `avahi-daemon` funciona i el tallafoc (`ufw`). mDNS no passa a través de routers. |
| `nslookup` no accepta `server a9-66.akam.net` | Posa la IP del servidor en lloc del nom. |

---

## Llista de captures

| # | Fitxer | Què mostra |
|---|---|---|
| 00 | `00_virtualbox_adaptador1.png`, `00_virtualbox_adaptador2.png` | Adaptadors NAT i pont |
| 01 | `01_ip_a.png` | Les dues interfícies amb les IP |
| 02 | `02_ip_route_resolvectl.png` | Ruta per defecte i DNS real |
| 03 | `03_dig_A.png` (+ `03b_dig_A_8888.png`) | Comanda 1 |
| 04 | `04_dig_NS.png` | Comanda 2 |
| 05 | `05_dig_SOA.png` | Comanda 3 |
| 06 | `06_dig_x.png` | Comanda 4 |
| 07 | `07_nslookup_no_autoritativa.png` | Comanda 5 |
| 08 | `08_nslookup_autoritativa.png` (+ `08b_dig_aa.png`) | Comanda 6 |
| 09 | `09_hostname_avahi.png` | Hostname i servei Avahi |
| 10 | `10_ping_local.png` | Ping `.local` des d'un altre equip |
| 11 | `11_avahi_resolve.png` | Resolució amb Avahi (extra) |
| 12 | `12_tcpdump_mdns.png` | Trànsit UDP 5353 (extra) |

> [!CAUTION]
> Abans de fer les captures, comprova que no hi surti cap contrasenya ni dada personal que no vulguis lliurar.
