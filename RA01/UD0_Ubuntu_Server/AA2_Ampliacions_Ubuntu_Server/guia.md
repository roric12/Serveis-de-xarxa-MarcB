# Instal·lació i configuració d'un servidor Ubuntu Server 24.04 LTS (amb ampliacions)

**Mòdul:** 0227 Serveis en Xarxa · 2SMXA
**Alumne:** Marc Bruguera
**Data:** 21/09/2026

> Versió en Markdown del document lliurat ([DOCX original](BRUGUERA_MARC_UbuntuServer.docx)). Les captures són a la carpeta [Imatges/](Imatges/).
>
> Els apartats **1 a 4** són la instal·lació base, que també és a l'[AA1](../AA1_Instalacio_Ubuntu_Server/guia.md). Les **ampliacions** comencen a l'apartat **5**: configuració de la xarxa amb Netplan, instantània, exportació i importació de l'OVA.

## Índex

1. [Objectiu](#1-objectiu)
2. [Creació de la màquina virtual](#2-creació-de-la-màquina-virtual)
3. [Instal·lació i configuració](#3-installació-i-configuració)
4. [Comprovacions després de la instal·lació](#4-comprovacions-després-de-la-installació)
5. [Configuració de la xarxa amb Netplan](#5-configuració-de-la-xarxa-amb-netplan)
6. [Comprovacions finals](#6-comprovacions-finals)
7. [Instantània i creació de l'OVA](#7-instantània-i-creació-de-lova)
8. [Importació i validació de l'OVA](#8-importació-i-validació-de-lova)
9. [Incidències](#9-incidències)
10. [Conclusions](#10-conclusions)

---

## 1. Objectiu

He instal·lat una màquina virtual amb **Ubuntu Server 24.04.5 LTS** sobre Oracle VirtualBox.

Aquesta màquina servirà de base per a tot el mòdul, perquè hi aniré muntant els serveis de xarxa (DNS, DHCP, web…). Per això cal que estigui actualitzada, que tingui un nom que la identifiqui i que s'hi pugui accedir per SSH.

**Coneixements recuperats del curs anterior:**

- Crear màquines virtuals amb VirtualBox i arrencar-les des d'una ISO.
- Particionar el disc i fer servir LVM.
- Treballar amb el terminal de Linux: `sudo`, `apt` i editar fitxers amb `nano`.
- Conceptes de xarxa: IP, màscara, porta d'enllaç, DHCP, DNS i noms de màquina (hostname i FQDN).

## 2. Creació de la màquina virtual

| Paràmetre | Valor |
|---|---|
| Programa de virtualització | Oracle VirtualBox |
| RAM | 4096 MB |
| Disc virtual | 10 GB (`Server Ubuntu.vdi`, dinàmic) |
| ISO | `ubuntu-24.04.5-live-server-amd64.iso` (3,80 GB) |
| Xarxa | Adaptador 1, Intel PRO/1000 MT Desktop, en mode **NAT**. Dona IP per DHCP i sortida a Internet per descarregar paquets. |

![Configuració de la màquina virtual a VirtualBox](Imatges/01_maquina_virtual.png)

> Al camp *Sistema operatiu* hi diu Ubuntu 24.10, però la ISO que he instal·lat és la 24.04.5 LTS.

## 3. Instal·lació i configuració

### 3.1 Idioma i teclat

Idioma de l'instal·lador: **Español**.

![Selecció de l'idioma](Imatges/02_idioma.png)

Teclat: disposició i variant **Spanish**.

![Selecció del teclat](Imatges/03_teclat.png)

### 3.2 Tipus d'instal·lació

He triat **Ubuntu Server** complet, perquè el servidor l'administraré a mà. No he marcat els controladors de tercers perquè en una màquina virtual no calen.

![Tipus d'instal·lació](Imatges/04_tipus_installacio.png)

### 3.3 Xarxa

La interfície és `enp0s3`. Deixo la configuració automàtica (DHCP).

![Configuració de xarxa](Imatges/05_xarxa.png)

### 3.4 Proxy i mirall

Deixo el proxy en blanc, perquè la xarxa no en fa servir.

![Proxy](Imatges/06_proxy.png)

L'instal·lador comprova la connexió amb el mirall de paquets i la dona per correcta, cosa que confirma que hi ha Internet.

![Comprovació del mirall](Imatges/07_mirall.png)

### 3.5 Particionament

Particionament guiat sobre tot el disc de 10 GB, **amb LVM** i sense xifrat. LVM permet canviar la mida dels volums més endavant sense haver de reinstal·lar.

![Particionament guiat amb LVM](Imatges/08_particionament.png)

El resum mostra `/boot/efi`, `/boot` i la resta del disc dins del grup LVM. L'avís diu que es formatarà el disc. Com que és un disc nou, accepto.

![Resum de les particions](Imatges/09_resum_particions.png)

### 3.6 Usuari i nom del servidor

Creo l'usuari `usuari`, que no és root però pot fer servir `sudo`, i poso `server` com a nom del servidor. Més endavant el canvio a `marc`.

![Usuari i nom del servidor](Imatges/10_usuari_i_servidor.png)

### 3.7 Ubuntu Pro

Trio **Skip for now**: per a un servidor de pràctiques no cal registrar la màquina amb un compte de Canonical.

![Ubuntu Pro](Imatges/11_ubuntu_pro.png)

### 3.8 OpenSSH

Marco **Install OpenSSH server**, amb autenticació per contrasenya. Així puc administrar el servidor a distància sense fer servir la finestra de VirtualBox.

![Instal·lació d'OpenSSH](Imatges/12_openssh.png)

### 3.9 Serveis addicionals i reinici

No selecciono cap dels *snaps* destacats: només s'instal·la el que cal.

![Snaps destacats](Imatges/13_snaps.png)

Quan acaba la instal·lació, faig **Reboot** perquè arrenqui des del disc.

![Final de la instal·lació i reinici](Imatges/14_reboot.png)

Quan inicio sessió per primer cop, es confirma la versió (**Ubuntu 24.04.5 LTS**) i es veu la IP.

![Primer inici de sessió](Imatges/15_primer_inici.png)

### 3.10 Actualització del sistema

```bash
sudo apt update
sudo apt upgrade
```

Actualitzo la llista de paquets dels repositoris i instal·lo les últimes actualitzacions de seguretat.

![Actualització amb apt](Imatges/16_apt_upgrade.png)

### 3.11 Canvi de nom de la màquina

```bash
sudo hostnamectl set-hostname marc
```

El prompt passa de `usuari@server` a `usuari@marc`. `hostnamectl` escriu el nom nou a `/etc/hostname`, així que el canvi és permanent.

![Canvi de nom amb hostnamectl](Imatges/17_hostnamectl.png)

![Prompt amb el nom nou](Imatges/18_prompt_nou.png)

Però `hostnamectl` no modifica `/etc/hosts`, i allà encara hi ha el nom antic:

```bash
sudo nano /etc/hosts
```

Canvio `127.0.1.1 server.waytoit.test server` per `127.0.1.1 marc.waytoit.test marc`, deso amb `Ctrl+O` i surto amb `Ctrl+X`.

![Edició de /etc/hosts](Imatges/19_etc_hosts.png)

```bash
hostname
hostname -f
```

`hostname` retorna `marc` i `hostname -f` retorna `marc.waytoit.test`, és a dir, el nom curt i el complet (FQDN) ja coincideixen.

![Comprovació del nom curt i del FQDN](Imatges/20_hostname_f.png)

## 4. Comprovacions després de la instal·lació

Després de reiniciar el servidor, he executat aquestes ordres per comprovar que la configuració és correcta i que es manté.

![Comprovacions després del reinici](Imatges/21_comprovacions_finals.png)

| Ordre | Resultat | Què vol dir |
|---|---|---|
| `whoami` / `sudo whoami` | `usuari` / `root` | Treballo amb l'usuari normal, però puc obtenir permisos d'administrador. |
| `hostname` / `hostname -f` | `marc` / `marc.waytoit.test` | El nom es manté després de reiniciar. |
| `ip -br a` | `enp0s3` UP amb `10.0.2.15/24` | La xarxa s'activa sola quan arrenca. |
| `ip route` | Ruta per defecte via `10.0.2.2` | El servidor té sortida a Internet. |
| `resolvectl status` | `systemd-resolved` actiu, DNS `172.0.2.201` i `172.0.2.200`, domini `thematrix.local` | La resolució de noms funciona. |
| `timedatectl` | 2026-09-21 16:48 UTC, rellotge sincronitzat i NTP actiu, zona `Etc/UTC` | L'hora és correcta. |
| `sudo ss -ltnp` | Només el port 22 (SSH) obert a la xarxa, i el 53 de `systemd-resolved` només per a adreces locals | No hi ha cap servei obert que no calgui. |

**Conclusió:** el servidor arrenca amb el nom correcte, amb xarxa, DNS i hora sincronitzada, i amb SSH escoltant. La configuració es manté després de reiniciar.

---

## 5. Configuració de la xarxa amb Netplan

### 5.1 Adaptadors a VirtualBox

Amb la màquina apagada, a **Configuració > Xarxa** deixo dos adaptadors activats:

- **Adaptador 1 en NAT.** Rep la IP per DHCP de la xarxa `10.0.2.0/24` que crea VirtualBox, i és el que dona sortida a Internet (apt, ping, DNS…).
- **Adaptador 2 en Xarxa interna, amb el nom `SMX-LAB`.** Serveix per comunicar el servidor amb les altres màquines del laboratori connectades a la mateixa xarxa interna. Aquí no hi ha DHCP ni Internet, i per això li poso una IP fixa.

A la pantalla de detalls de la màquina es veuen els dos adaptadors: Adaptador 1 (NAT) i Adaptador 2 (Xarxa interna, 'SMX-LAB').

![Adaptadors de xarxa a VirtualBox](Imatges/22_adaptadors_virtualbox.png)

### 5.2 Interfícies i adreces MAC

```bash
ip -br link
ip -br a
```

Ubuntu detecta tres interfícies: `lo` (loopback), `enp0s3` i `enp0s8`. La `enp0s3` està UP i té la `10.0.2.15/24` que li ha donat el DHCP del NAT. La `enp0s8` surt DOWN i sense IP, perquè encara no té cap configuració.

![Interfícies detectades](Imatges/23_ip_br_link.png)

```bash
ip link show
```

Amb `ip link show` es veu la MAC de cada interfície a la línia `link/ether`.

![MAC de cada interfície](Imatges/24_ip_link_show.png)

Per saber quina interfície correspon a cada adaptador no em fio del nom: comparo la MAC que mostra VirtualBox (**Configuració > Xarxa > Avançat**) amb la que surt a `link/ether`. VirtualBox la mostra en majúscules i sense dos punts, però és la mateixa:

| Adaptador de VirtualBox | Mode | MAC a VirtualBox | MAC a Ubuntu | IP prevista |
|---|---|---|---|---|
| Adaptador 1 | NAT | `080027260E95` | `08:00:27:26:0e:95` (`enp0s3`) | DHCP |
| Adaptador 2 | Xarxa interna `SMX-LAB` | `08002787ED31` | `08:00:27:87:ed:31` (`enp0s8`) | `192.168.50.10/24` |

Així sé segur que `enp0s3` és l'adaptador NAT i `enp0s8` és el de la xarxa interna `SMX-LAB`.

```bash
ip neigh
```

També miro la taula ARP: només hi surt `10.0.2.2`, que és la porta d'enllaç del NAT de VirtualBox. Per a `enp0s8` no hi ha res, perquè encara no té IP.

![Taula ARP](Imatges/25_ip_neigh.png)

### 5.3 Estat de la xarxa abans de canviar res

```bash
ip route
resolvectl status
```

Abans de tocar res, miro com està tot per poder-ho comparar després:

- Hi ha una sola ruta per defecte: `default via 10.0.2.2 dev enp0s3`.
- Els DNS `172.0.2.201` i `172.0.2.200` arriben pel DHCP del NAT.
- `enp0s8` (Link 3) no té ni DNS ni rutes.

![Estat inicial de la xarxa](Imatges/26_estat_inicial_xarxa.png)

### 5.4 Fitxer real de Netplan

```bash
ls -l /etc/netplan
sudo netplan get
```

A `/etc/netplan` hi ha dos fitxers:

- **`00-installer-config.yaml`:** ocupa 0 bytes, està buit. És el nom que surt a la guia, però a la meva instal·lació no té cap configuració.
- **`50-cloud-init.yaml`:** ocupa 65 bytes i és el que té la configuració de veritat.

`sudo netplan get` mostra la configuració que fa servir Netplan: només `enp0s3` amb `dhcp4: true`. També surt un **WARNING** que diu que els permisos de `00-installer-config.yaml` són massa oberts. Ho explico a la [incidència 9.2](#92-avís-de-permisos-de-netplan).

![Fitxers de /etc/netplan i netplan get](Imatges/27_netplan_get.png)

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Obro el fitxer per confirmar-ho. A baix posa `[ Read 5 lines ]` i no `[ New File ]`, és a dir, el fitxer existeix i és el correcte. El contingut és el mateix que mostra `netplan get`.

![Contingut de 50-cloud-init.yaml](Imatges/28_nano_50_cloud_init.png)

### 5.5 Còpia de seguretat i permisos

```bash
sudo cp -a /etc/netplan /root/netplan-abans-canvi
```

Abans d'editar, faig una còpia de tota la carpeta a `/root`. Així, si m'equivoco i em quedo sense xarxa, puc tornar a l'estat d'abans. L'opció `-a` manté els permisos i el propietari dels fitxers.

![Còpia de seguretat de /etc/netplan](Imatges/29_copia_seguretat.png)

```bash
sudo chown root:root /etc/netplan/50-cloud-init.yaml
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
```

M'asseguro que el propietari del fitxer és root i que només root el pot llegir i escriure (permisos 600), que és el que demana Netplan.

![Propietari i permisos 600](Imatges/30_permisos_600.png)

### 5.6 Configuració YAML

Edito `50-cloud-init.yaml` i afegeixo la interfície `enp0s8`. La configuració que vull deixar és aquesta:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.50.10/24
```

- **`renderer: networkd`:** la xarxa la gestiona `systemd-networkd`, que és el normal en un servidor.
- **`enp0s3` amb `dhcp4: true`:** l'adaptador NAT continua agafant la IP automàticament, i és d'on surten la ruta per defecte i els DNS.
- **`enp0s8` amb `dhcp4: false` i `addresses`:** IP fixa `192.168.50.10/24`.
- **A `enp0s8` no hi poso `routes`, `gateway4` ni `nameservers`.** Si li posés una porta d'enllaç hi hauria dues rutes per defecte, i el trànsit cap a Internet podria sortir per la xarxa interna, que no té sortida.

El YAML funciona amb espais (2 per nivell) i no accepta tabuladors. A la captura es veu el fitxer mentre l'editava, i hi ha un error: vaig escriure `192-168.50.10` amb un guió en lloc d'un punt. Ho vaig corregir abans d'aplicar-ho ([incidència 9.3](#93-ip-mal-escrita-al-yaml)).

![Edició del YAML amb enp0s8](Imatges/31_yaml_enp0s8.png)

### 5.7 Validar i aplicar la configuració

```bash
sudo netplan generate
```

`netplan generate` llegeix els YAML i genera la configuració per a `networkd`, però sense aplicar-la. Si hi ha un error de sintaxi o d'indentació, avisa en aquest pas.

La primera vegada va tornar a sortir el WARNING de permisos de `00-installer-config.yaml`. Li vaig canviar el propietari i li vaig posar permisos 600, vaig tornar a executar `generate` i ja no va sortir res, cosa que vol dir que no hi ha errors.

![netplan generate](Imatges/32_netplan_generate.png)

```bash
sudo netplan try
sudo netplan apply
```

- **`netplan try`** aplica la configuració de prova i, si no prems ENTER abans de 120 segons, torna sola a l'anterior. És útil per si et quedes sense connexió, sobretot quan treballes per SSH. Vaig prémer ENTER i va sortir `Configuration accepted`.
- **`netplan apply`** aplica la configuració de manera definitiva.

Després d'aplicar-la, `ip -br a` ja mostra `enp0s8` UP amb `192.168.50.10/24`, i `enp0s3` continua amb `10.0.2.15/24`.

A `sudo netplan status --all` les dues interfícies surten gestionades per `networkd`:

- `enp0s3` té l'adreça *dynamic, dhcp* i la ruta `default via 10.0.2.2`.
- `enp0s8` té `192.168.50.10/24` i només la ruta de la seva xarxa (`192.168.50.0/24`), sense ruta per defecte ni DNS.

No va sortir cap error.

![netplan try, apply i status](Imatges/33_netplan_try_apply.png)

## 6. Comprovacions finals

### 6.1 Rutes, Internet i DNS

```bash
ip route
ip route get 1.1.1.1
```

Hi ha una sola ruta per defecte, i surt per `enp0s3` (via `10.0.2.2`). La xarxa interna té la seva ruta `192.168.50.0/24 dev enp0s8`, sense passarel·la. Amb `ip route get 1.1.1.1` confirmo que, per anar a Internet, el servidor surt per `enp0s3`, que és el NAT.

![Rutes](Imatges/34_rutes.png)

```bash
getent hosts ubuntu.com
```

`getent` resol el nom `ubuntu.com` (en aquest cas surten adreces IPv6), així que el DNS funciona.

![Resolució de ubuntu.com](Imatges/35_ubuntu_getent.png)

```bash
ping -c 4 1.1.1.1
ping -c 4 ubuntu.com
```

Els dos `ping` envien 4 paquets i en reben 4, amb un 0 % de pèrdua. El primer demostra que hi ha Internet. El segon fa servir un nom, així que també demostra que la resolució DNS funciona.

![Ping a Internet](Imatges/36_ping_internet.png)

### 6.2 Prova per la xarxa interna

```bash
ip route get 192.168.50.20
ping -c 4 192.168.50.20
ip neigh
```

`ip route get` diu que, per anar a la `192.168.50.20`, el servidor sortiria per `enp0s8` amb origen `192.168.50.10`, que és el correcte. El `ping` falla amb `Destination Host Unreachable`, i a `ip neigh` la `.20` surt `FAILED`. Això vol dir que ningú respon a l'ARP, perquè no hi havia cap màquina engegada amb aquella IP a `SMX-LAB`. Per part del servidor tot és correcte, perquè fa servir la interfície que toca.

![Prova per la xarxa interna](Imatges/37_xarxa_interna.png)

### 6.3 Recuperació des de la consola

```bash
sudo cp /root/netplan-abans-canvi/50-cloud-init.yaml /etc/netplan/50-cloud-init.yaml
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan generate
sudo netplan apply
```

La guia també fa practicar com tornar enrere si, després d'aplicar Netplan, et quedes sense xarxa. Copio el fitxer de la còpia de seguretat a sobre de l'actual, torno a posar els permisos 600 i faig `generate` i `apply`. Funciona i el servidor torna a la configuració de l'inici.

Però aquella còpia era d'abans d'afegir `enp0s8`, i després no hi vaig tornar a posar la configuració. Per això, a les captures següents, `enp0s8` ja no té la `192.168.50.10` ([incidència 9.4](#94-la-configuració-de-enp0s8-es-va-perdre-en-restaurar-la-còpia)).

![Recuperació des de la còpia de seguretat](Imatges/38_recuperacio_consola.png)

### 6.4 Validació de la màquina base

```bash
whoami
sudo whoami
```

`whoami` → `usuari` i `sudo whoami` → `root`: treballo amb l'usuari normal i, quan cal, puc fer servir `sudo`.

![whoami](Imatges/39_whoami.png)

```bash
hostname
hostname -f
```

`hostname` → `marc` i `hostname -f` → `marc.waytoit.test`: el nom curt i el complet són correctes.

![hostname](Imatges/40_hostname.png)

```bash
ip -br link
ip -br a
ip link show
sudo netplan status --all
```

`enp0s3` continua UP amb `10.0.2.15/24` per DHCP. `enp0s8` surt UP, però només té l'adreça `fe80::` (IPv6 d'enllaç local), i a `netplan status` posa `unmanaged`, perquè després de restaurar la còpia ja no apareix al YAML.

![Interfícies i netplan status](Imatges/41_interficies_netplan_status.png)

```bash
ip route
resolvectl status
getent hosts ubuntu.com
```

Hi ha una sola ruta per defecte, per `enp0s3`. Els DNS `172.0.2.201` i `172.0.2.200` són a `enp0s3`, i el Link 3 (`enp0s8`) no té DNS, que és el que es demana. `getent` resol `ubuntu.com`.

![Rutes i DNS](Imatges/42_rutes_dns.png)

```bash
systemctl status ssh.service ssh.socket --no-pager
sudo ss -ltnp
```

`ssh.service` surt `inactive (dead)`, però no és un error. A Ubuntu 24.04, l'SSH s'activa per *socket*: `ssh.socket` està `active (listening)` a `0.0.0.0:22` i `[::]:22`, i engega el servei quan algú s'hi connecta.

`ss -ltnp` ho confirma: el port 22 està escoltant (el procés que hi surt és `systemd`, perquè ho gestiona el socket), i el 53 només escolta a `127.0.0.53` i `127.0.0.54`, que és el `systemd-resolved` local.

![Estat de l'SSH i ports oberts](Imatges/43_ssh.png)

```bash
df -h
```

L'arrel `/` és al volum LVM de 8,1 GB, amb un 41 % ocupat i 4,5 GB lliures. `/boot` té 1,7 GB. Hi ha prou espai per anar instal·lant els serveis del mòdul.

![Espai en disc](Imatges/44_df.png)

```bash
timedatectl
```

Data 2026-09-30, `System clock synchronized: yes` i `NTP service: active`. La zona horària és `Etc/UTC`.

![timedatectl](Imatges/45_timedatectl.png)

### 6.5 Comprovacions després de reiniciar

```bash
sudo reboot
```

![Reinici](Imatges/46_reboot_validacio.png)

Després de reiniciar, torno a executar les ordres principals:

- `hostname` → `marc` i `hostname -f` → `marc.waytoit.test`: el nom es manté.
- `enp0s3` UP amb `10.0.2.15/24` per DHCP i la ruta per defecte via `10.0.2.2` per `enp0s3`: correcte i persistent.
- `resolvectl status`: DNS a `enp0s3` i res a `enp0s8`. `timedatectl`: sincronitzat. `ss -ltnp`: port 22 escoltant.
- `enp0s8` surt DOWN i sense IP. El reinici demostra que la configuració de Netplan es guarda, però el que ha quedat guardat és la còpia restaurada a l'apartat 6.3, no la configuració final amb la `192.168.50.10` ([incidència 9.4](#94-la-configuració-de-enp0s8-es-va-perdre-en-restaurar-la-còpia)).

![Comprovacions després del reinici](Imatges/47_despres_reinici.png)

## 7. Instantània i creació de l'OVA

### 7.1 Instantània

Una **instantània** guarda l'estat de la màquina en un moment concret (el disc i la configuració). Si més endavant faig malbé alguna cosa, per exemple un servei o la xarxa, puc tornar a aquell punt en pocs segons.

El problema és que la instantània depèn de la màquina original: es guarda dins de la seva carpeta i va lligada al mateix disc `.vdi`. Si s'esborra la màquina o es fa malbé el disc, també es perden les instantànies. Per això no substitueix una còpia exportada, i cal fer l'**OVA**, que és un fitxer independent.

### 7.2 Preparació abans d'exportar

```bash
sudo apt update
```

Hi ha 1 paquet per actualitzar.

![apt update](Imatges/48_apt_update.png)

```bash
sudo apt upgrade
```

Diu que s'han actualitzat 0 paquets. El paquet que queda és `thermald`, que surt com a *deferred due to phasing*: Ubuntu el publica per fases i encara no me l'ofereix, i això no és cap error. També avisa que hi ha paquets del nucli antic `6.8.0-139` que ja no calen (es poden treure amb `sudo apt autoremove`). No hi ha cap nucli nou pendent, així que no cal reiniciar per aquest motiu.

![apt upgrade](Imatges/49_apt_upgrade_export.png)

```bash
cat /etc/machine-id
```

Apunto el `machine-id` per comparar-lo després amb el de la còpia importada.

![machine-id](Imatges/50_machine_id.png)

Apago el servidor. A VirtualBox, la màquina surt **Aturada** (no *Desada*), i a **Emmagatzematge** la unitat òptica posa `[Unitat òptica] Buit`, és a dir, la ISO ja no està muntada.

![Màquina aturada i sense ISO](Imatges/51_maquina_aturada.png)

### 7.3 Exportació de l'OVA

**Fitxer > Exporta l'aplicació virtual** i trio la màquina *Server Ubuntu Servei de Xarxa*.

![Exportar l'aplicació virtual](Imatges/52_exportar_ova.png)

A **Format settings**:

- **Format:** Open Virtualization Format 2.0.
- **Política d'adreces MAC:** incloure només la MAC de l'adaptador NAT. De totes maneres, en importar-la en genero de noves.
- **Escriu un fitxer de manifest:** marcat. Guarda els *hash* dels fitxers per poder comprovar que l'OVA no s'ha corromput.
- **Inclou els fitxers d'imatge ISO:** desmarcat, perquè la ISO no cal.

![Opcions de format de l'OVA](Imatges/53_format_ova.png)

A **Appliance settings** deixo el nom de la màquina i hi poso la descripció *Exportacio de la ova*.

![Appliance settings](Imatges/54_appliance_settings.png)

Dades del fitxer:

| Camp | Valor |
|---|---|
| Nom | `Server Ubuntu Servei de Xarxa.ova` |
| Format | OVF 2.0 en un sol fitxer `.ova` |
| Ubicació | `C:\Users\cfgm2smxa02\Documents\` |

![Fitxer OVA](Imatges/55_fitxer_ova.png)

## 8. Importació i validació de l'OVA

### 8.1 Importació

Amb la màquina original apagada, faig **Fitxer > Importa l'aplicació virtual** i trio l'OVA. Abans d'acabar, canvio aquestes opcions:

- **Nom:** *Proba de al ova Servei de Xarxa*, diferent del de l'original.
- **MAC Address Policy:** *Genera noves adreces MAC per a tots els adaptadors de xarxa*, perquè no coincideixin amb les de l'original.
- **Carpeta:** `D:\`, amb **Import Hard Drives as VDI** marcat, perquè el disc torni a ser `.vdi` com el de l'original.

![Importar l'OVA](Imatges/56_importar_ova.png)

A la llista de paràmetres es veuen els dos adaptadors de xarxa i el disc `.vmdk` que es convertirà a VDI.

![Paràmetres de la importació](Imatges/57_parametres_importacio.png)

Un cop importada, tinc les dues màquines amb noms diferents, i l'original està aturada. A la còpia, l'Adaptador 1 continua en NAT i l'Adaptador 2 a la xarxa interna `SMX-LAB`, i el disc és `Server Ubuntu Servei de Xarxa-disk001.vdi`.

![Màquines original i importada](Imatges/58_maquines_importades.png)

### 8.2 Validació de la còpia

```bash
hostname
cat /etc/machine-id
ip -br link
ip -br a
ip route
resolvectl status
timedatectl
```

![Validació de la còpia](Imatges/59_validacio_copia.png)

- La màquina arrenca bé i puc iniciar sessió amb `usuari` (surt el prompt `usuari@marc`).
- El hostname continua sent `marc`. És normal, perquè és una còpia exacta. Per això no s'han d'engegar l'original i la còpia alhora a `SMX-LAB`.
- Les interfícies es diuen igual (`enp0s3` i `enp0s8`), perquè el nom depèn de la posició de la targeta i no de la MAC. Per això el Netplan, que fa servir els noms, continua servint a la còpia.
- El `machine-id` és el mateix que el de l'original (`d221902e...`), perquè VirtualBox no el canvia. Si algun dia faig servir les dues màquines alhora, caldrà regenerar-lo.
- `enp0s3` agafa `10.0.2.15/24` per DHCP i la ruta per defecte surt per `enp0s3`. Els DNS són els mateixos que a l'original, i `timedatectl` surt sincronitzat amb NTP (2026-10-01).
- `enp0s8` surt DOWN i sense IP, igual que a l'original després del reinici. La còpia ha heretat el mateix problema ([incidència 9.4](#94-la-configuració-de-enp0s8-es-va-perdre-en-restaurar-la-còpia)), així que l'OVA que vaig exportar no té la configuració de la xarxa interna.

```bash
systemctl status ssh.service ssh.socket --no-pager
sudo ss -ltnp
```

L'SSH funciona igual que a l'original: `ssh.socket` està `active (listening)` al port 22, i `ss -ltnp` mostra el 22 escoltant.

![SSH a la còpia](Imatges/60_ssh_copia.png)

## 9. Incidències

### 9.1 El FQDN no coincidia amb el nom nou

- **Problema:** després de fer `hostnamectl set-hostname marc`, `hostname` ja retornava `marc`, però a `/etc/hosts` encara hi havia `127.0.1.1 server.waytoit.test server`.
- **Causa:** `hostnamectl` només actualitza `/etc/hostname`. El nom complet es resol amb l'entrada `127.0.1.1` de `/etc/hosts`, i aquesta entrada encara tenia el nom antic.
- **Comprovació:** he obert `/etc/hosts` amb `nano` i he vist la línia amb el nom antic.
- **Solució:** he canviat aquella línia per `127.0.1.1 marc.waytoit.test marc` i he deixat igual la del `localhost`.
- **Verificació:** `hostname` retorna `marc` i `hostname -f` retorna `marc.waytoit.test`, també després de reiniciar.

### 9.2 Avís de permisos de Netplan

- **Problema:** `netplan get` i `netplan generate` mostraven un WARNING que deia que els permisos de `/etc/netplan/00-installer-config.yaml` eren massa oberts.
- **Causa:** aquest fitxer (que està buit) tenia permisos `-rw-r--r--`, és a dir, qualsevol usuari el podia llegir. Netplan vol que només root pugui llegir els YAML, perquè hi pot haver dades sensibles, com contrasenyes de wifi.
- **Comprovació:** amb `ls -l /etc/netplan` es veu `-rw-r--r--` a `00-installer-config.yaml` i `-rw-------` a `50-cloud-init.yaml`.
- **Solució:** `sudo chown root:root` i `sudo chmod 600` a `00-installer-config.yaml`.
- **Verificació:** torno a fer `sudo netplan generate` i ja no surt cap avís.

### 9.3 IP mal escrita al YAML

- **Problema:** en editar `50-cloud-init.yaml` vaig escriure `192-168.50.10/24`, amb un guió en lloc d'un punt. Es veu a la captura de `nano` de l'apartat 5.6.
- **Causa:** un error d'escriptura. Netplan no ho hauria acceptat, perquè no és una IP vàlida.
- **Comprovació:** tornar a llegir el fitxer línia per línia abans d'aplicar-lo.
- **Solució:** canviar el guió per un punt.
- **Verificació:** `netplan generate` no dona cap error, i després de l'`apply`, `ip -br a` mostra `192.168.50.10/24` a `enp0s8`.

### 9.4 La configuració de enp0s8 es va perdre en restaurar la còpia

- **Problema:** després de la prova de recuperació (apartat 6.3), `enp0s8` es va quedar sense la IP `192.168.50.10/24`, i després del reinici surt DOWN i sense IP.
- **Causa:** la còpia de seguretat de `/root/netplan-abans-canvi` era d'abans d'afegir `enp0s8` al YAML. En restaurar-la, el fitxer va tornar a tenir només `enp0s3`, i no hi vaig tornar a afegir la configuració de la xarxa interna.
- **Comprovació:** a `sudo netplan status --all`, `enp0s8` surt com a `unmanaged` i només té l'adreça `fe80::`. Després del reinici, i també a la còpia importada de l'OVA, surt DOWN.
- **Conseqüència:** la instantània i l'OVA es van fer sense la configuració de la xarxa interna.
- **Solució pendent:** tornar a afegir el bloc d'`enp0s8` a `50-cloud-init.yaml` (apartat 5.6), fer `netplan generate`, `try` i `apply`, comprovar-ho després de reiniciar i tornar a exportar l'OVA.

## 10. Conclusions

- **El més fàcil:** crear la màquina, fer la instal·lació i exportar i importar l'OVA, perquè VirtualBox ho fa tot amb assistents i només has de revisar bé les opcions.
- **El més difícil:** Netplan. El YAML és molt delicat amb els espais i amb com s'escriuen les coses (em va passar amb la IP). Al principi també em vaig liar amb els dos fitxers de `/etc/netplan`, fins que vaig veure que el bo era `50-cloud-init.yaml` i no el que diu la guia.
- **Què he recuperat del curs anterior:** els modes de xarxa de VirtualBox, el terminal (`sudo`, `apt`, `nano`) i els conceptes d'IP, màscara, porta d'enllaç, DHCP i DNS.
- **Què he après sobre interfícies, MAC i Netplan:**
  - El nom de la interfície no et diu quin adaptador és: s'ha de comparar la MAC.
  - Netplan només configura el que hi ha al YAML: si una interfície no hi surt, es queda sense IP.
  - Només una interfície ha de tenir la ruta per defecte.
- **Per què cal comprovar-ho tot després de reiniciar:** és la manera de saber si un canvi s'ha guardat de veritat o només estava aplicat en aquell moment. A mi em va servir per veure que la `192.168.50.10` ja no hi era. Si no hagués reiniciat, no me n'hauria adonat.
- **Instantània o OVA:** la instantània és un punt per tornar enrere dins de la mateixa màquina. L'OVA és un fitxer a part amb tota la màquina, que puc guardar, copiar o importar en un altre ordinador.
- **Què hauria de repassar:** Netplan, sobretot les rutes i el DNS. També m'he d'acostumar a comprovar sempre l'estat final abans de fer la instantània i l'OVA.
- **Ho podria repetir sol?** Sí, i amb més autonomia. Ara tinc clar l'ordre:
  1. Identificar les MAC.
  2. Localitzar el fitxer real de Netplan.
  3. Fer una còpia de seguretat.
  4. Editar el YAML.
  5. Fer `generate`, `try` i `apply`.
  6. Comprovar-ho tot, reiniciar i tornar-ho a comprovar.
  7. Només llavors, fer la instantània i l'OVA.
