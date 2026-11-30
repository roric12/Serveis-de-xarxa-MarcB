# UD2.AA1 · Teoria del servei DHCP

**Mòdul:** 0227 Serveis en Xarxa · CFGM SMX
**RA1:** Serveis de configuració dinàmica
**Alumne:** Marc Bruguera

> Això no és una activitat avaluable, sinó un resum de la teoria de DHCP que es va treballar a classe amb la presentació del professor (Carlos Alonso Martínez, v20250805). Aquesta teoria és la base per fer l'activitat pràctica [AA2 · Servidor DHCP](../AA2_Servidor_DHCP/).

## Índex

1. [Què és DHCP](#1-què-és-dhcp)
2. [DHCP o configuració manual](#2-dhcp-o-configuració-manual)
3. [Tipus d'assignació](#3-tipus-dassignació)
4. [Detalls del protocol](#4-detalls-del-protocol)
5. [Negociació DHCP (DORA)](#5-negociació-dhcp-dora)
6. [Configuració del client](#6-configuració-del-client)
7. [Autoconfiguració: zero conf (APIPA)](#7-autoconfiguració-zero-conf-apipa)
8. [Servidors DHCP](#8-servidors-dhcp)
9. [DHCP relay](#9-dhcp-relay)
10. [Atacs al protocol DHCP](#10-atacs-al-protocol-dhcp)
11. [Contramesures](#11-contramesures)
12. [Relació amb la pràctica AA2](#12-relació-amb-la-pràctica-aa2)

---

## 1. Què és DHCP

**DHCP** (*Dynamic Host Configuration Protocol*, RFC 2131) és un protocol que segueix el model **client/servidor**. Serveix perquè els equips d'una xarxa rebin automàticament la seva configuració de xarxa:

- adreça IP
- màscara de subxarxa
- porta d'enllaç
- servidor de noms (DNS)

## 2. DHCP o configuració manual

| Avantatges de DHCP | Inconvenient |
|---|---|
| **L'usuari no ha de configurar res.** | Si el servidor DHCP cau, els clients nous no tenen xarxa, i per això cal garantir que el servei estigui sempre disponible (alta disponibilitat). |
| **Hi ha menys errors**, perquè ningú s'equivoca escrivint una IP o una màscara a mà. | |
| **És més fàcil de mantenir:** si canvia la porta d'enllaç o el DNS, només es canvia al servidor. | |
| **Es poden reutilitzar les adreces**, per exemple la WiFi d'un bar, on els clients van i vénen. | |

## 3. Tipus d'assignació

| Tipus | Com funciona |
|---|---|
| **Estàtica o manual** | Es reserva una IP concreta per a un equip a partir de la seva **adreça MAC**. Sempre rep la mateixa. |
| **Dinàmica** | El servidor deixa una IP del rang durant un temps limitat (**lease time** o temps de concessió). És la més habitual. |
| **Permanent** | La IP queda assignada per sempre (concessió il·limitada). El protocol ho permet, però gairebé no es fa servir. |

## 4. Detalls del protocol

- Funciona sobre **UDP**:
  - El **servidor** escolta pel port **67**.
  - El **client** escolta pel port **68**.
- El client també fa servir un port fix (*well-known port*), que és una herència del protocol BOOTP. Ho necessita perquè encara no té configuració i ha de saber per on enviar i per on rebre els missatges.
- Els *well-known ports* són els ports del 0 al 1023 que l'IANA va reservar per a serveis concrets (RFC 1060).
- A la mateixa xarxa hi pot haver **més d'un servidor DHCP**.

## 5. Negociació DHCP (DORA)

L'intercanvi bàsic té quatre missatges:

| Pas | Missatge | Sentit | Com s'envia |
|---|---|---|---|
| 1 | **DISCOVER** | Client → Servidor | Broadcast. El client encara no sap on és el servidor i fa servir l'adreça d'origen 0.0.0.0. |
| 2 | **OFFER** | Servidor → Client | El servidor ofereix una IP. Segons la implementació va en broadcast o en unicast, perquè el client encara no té IP. |
| 3 | **REQUEST** | Client → Servidor | Broadcast. El client accepta una de les ofertes i així els altres servidors saben que no l'ha triat a ells. |
| 4 | **ACK** / NAK | Servidor → Client | El servidor confirma la concessió (ACK) o la rebutja (NAK). |

Altres missatges importants:

- **Renovació:** abans que s'acabi el lease time, el client envia un **REQUEST** per renovar la concessió. Normalment ho fa molt abans que s'acabi; per exemple, Windows renova al **50 %** del temps.
- **RELEASE:** el client allibera l'adreça que tenia.
- **NAK:** el servidor avisa que no queden adreces lliures o que hi ha hagut un error.
- **DECLINE:** el client avisa el servidor que l'adreça que li ha donat ja la fa servir un altre equip.

## 6. Configuració del client

Configurar un client per DHCP és molt senzill, i normalment els sistemes operatius ja vénen configurats així:

- **Linux (NetworkManager):** IPv4 → mètode *Automatic (DHCP)*.
- **Windows:** Propietats de TCP/IPv4 → *Obtenir una adreça IP automàticament*.

**I si no hi ha cap servidor DHCP?** És el cas típic quan es canvia una màquina virtual de NAT a adaptador pont i no hi ha cap servidor DHCP a la xarxa nova. En aquest cas, el client recorre a l'autoconfiguració.

## 7. Autoconfiguració: zero conf (APIPA)

- L'IETF va definir un sistema perquè un equip es pugui assignar una adreça privada automàtica quan no rep resposta de cap servidor DHCP.
- **Windows** ho fa amb **APIPA** (*Automatic Private IP Addressing*) i **Linux** amb **Avahi**.
- L'adreça s'agafa a l'atzar dins del rang **169.254.0.0/16**.
- **Només dona connectivitat local:** no hi ha porta d'enllaç ni accés a Internet.
- Per evitar IP duplicades, l'equip anuncia la seva adreça amb un **Gratuitous ARP**.
- Per això, en un grup de treball de Windows els equips es poden veure entre ells encara que ningú hagi configurat cap adreça i no hi hagi servidor DHCP.

> Si un equip té una IP 169.254.x.x, vol dir que **no ha rebut resposta de cap servidor DHCP**.

## 8. Servidors DHCP

**On pot funcionar un servidor DHCP:**

- **Routers:** els routers domèstics d'accés a Internet ja porten un servidor DHCP integrat.
- **Switches de nivell 3:** els switches més avançats també ho poden fer.
- **Servidors:** tant Windows Server com Linux poden oferir el servei. Per exemple, a la pràctica AA2 es fa servir **Kea** sobre Ubuntu Server.

**Opcions bàsiques d'un servidor DHCP:**

- **Rang d'adreces (pool o range):** les adreces que pot repartir.
- **Porta d'enllaç i servidor de noms** que s'envien als clients.
- **Temps de concessió (lease time)** de les assignacions dinàmiques.
- **Llista de reserves** per a les assignacions estàtiques per MAC.

**Funcions addicionals:**

- Crear **àmbits** (*scopes*) per gestionar diverses xarxes.
- Triar per quines **interfícies** s'accepten peticions.
- Opcions avançades: servidor horari (NTP), proxy, servidors de correu…
- **DHCP per a IPv6** (DHCPv6).

Per exemple, a Windows Server, quan es crea un àmbit s'indiquen l'adreça inicial i final, la màscara i la porta d'enllaç, i es tria si la xarxa és cablejada (concessió de 6 dies) o sense fil (concessió de 8 hores). En un router domèstic es configuren les mateixes opcions des de la interfície web.

## 9. DHCP relay

- És un **intermediari** (normalment un router o un switch L3) que rep les peticions DHCP dels clients i les reenvia al servidor.
- Permet fer servir **un sol servidor DHCP per a diverses xarxes**, perquè el broadcast no passa d'una xarxa a una altra.
- Fa que hi hagi **menys trànsit** al segment del servidor: el client envia en **broadcast** fins al relay, i el relay envia en **unicast** fins al servidor.

## 10. Atacs al protocol DHCP

DHCP no autentica ni els clients ni els servidors, i per això és vulnerable a diversos atacs:

| Atac | En què consisteix |
|---|---|
| **DHCP starvation** | L'atacant envia moltes peticions falses, amb MAC diferents, fins que el servidor es queda sense adreces lliures. Els clients legítims ja no en poden obtenir cap. Sovint és el primer pas d'un atac *rogue*. |
| **DHCP spoofing: rogue DHCP** | L'atacant posa un servidor DHCP il·legítim a la xarxa i dona als clients una configuració falsa (porta d'enllaç o DNS seus). Així pot fer atacs **Man-in-the-Middle** o **DNS spoofing**. |
| **DHCP spoofing: ACK injection** | L'atacant intercepta el REQUEST del client i li respon amb un ACK fals abans que el servidor real. El client fa cas del **primer ACK que rep**, i per això només funciona si l'atacant respon més ràpid que el servidor. |

## 11. Contramesures

- **Monitoritzar la xarxa:** detectar servidors DHCP no autoritzats amb eines d'anàlisi de trànsit com **Snort** o **Suricata**.
- **DHCP Snooping:** el switch marca els ports com a **de confiança** (*trusted*), que són els que porten al servidor DHCP legítim, o **no de confiança** (*untrusted*), que són tots els altres. Als ports *untrusted* bloqueja els missatges de servidor (OFFER, ACK, NAK), i així un servidor *rogue* connectat en un d'aquests ports no pot respondre als clients.

## 12. Relació amb la pràctica AA2

A l'[AA2](../AA2_Servidor_DHCP/) vaig aplicar aquesta teoria:

| Concepte teòric | Com apareix a la pràctica |
|---|---|
| Rang (pool), porta d'enllaç i DNS | Configuració de la subxarxa a `kea-dhcp4.conf` |
| Assignació estàtica per MAC | Reserva per a la MAC del client, fora del rang dinàmic |
| Negociació DORA | Captura de Discover, Offer, Request i ACK amb Wireshark |
| Broadcast i unicast | Anàlisi de les adreces IP i MAC de cada paquet |
| Renovació de la concessió | Paquet REQUEST de renovació capturat |
| Fitxer de concessions | Consulta de les *leases* al servidor |
