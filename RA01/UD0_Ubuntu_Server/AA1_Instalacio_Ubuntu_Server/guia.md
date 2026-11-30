# Instal·lació i configuració d'un servidor Ubuntu Server 24.04 LTS

**Mòdul:** 0227 Serveis en Xarxa · 2SMXA
**Alumne:** Marc Bruguera
**Data:** 21/09/2026

> Versió en Markdown del document lliurat ([PDF original](Marc_Bruguera_Ubuntu_Server_2SMXA_.pdf)). Les captures són a la carpeta [Imatges/](Imatges/).

## Índex

1. [Objectiu](#1-objectiu)
2. [Creació de la màquina virtual](#2-creació-de-la-màquina-virtual)
3. [Instal·lació i configuració](#3-installació-i-configuració)
   - [3.1 Idioma i teclat](#31-idioma-i-teclat)
   - [3.2 Tipus d'instal·lació](#32-tipus-dinstallació)
   - [3.3 Xarxa](#33-xarxa)
   - [3.4 Proxy i mirall](#34-proxy-i-mirall)
   - [3.5 Particionament](#35-particionament)
   - [3.6 Usuari i nom del servidor](#36-usuari-i-nom-del-servidor)
   - [3.7 Ubuntu Pro](#37-ubuntu-pro)
   - [3.8 OpenSSH](#38-openssh)
   - [3.9 Serveis addicionals i reinici](#39-serveis-addicionals-i-reinici)
   - [3.10 Actualització del sistema](#310-actualització-del-sistema)
   - [3.11 Canvi de nom de la màquina](#311-canvi-de-nom-de-la-màquina)
4. [Comprovacions finals](#4-comprovacions-finals)
5. [Incidències](#5-incidències)
6. [Conclusions](#6-conclusions)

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

Canvio aquesta línia:

```
127.0.1.1 server.waytoit.test server
```

per aquesta:

```
127.0.1.1 marc.waytoit.test marc
```

i deso amb `Ctrl+O` i surto amb `Ctrl+X`.

![Edició de /etc/hosts](Imatges/19_etc_hosts.png)

```bash
hostname
hostname -f
```

`hostname` retorna `marc` i `hostname -f` retorna `marc.waytoit.test`, és a dir, el nom curt i el complet (FQDN) ja coincideixen.

![Comprovació del nom curt i del FQDN](Imatges/20_hostname_f.png)

## 4. Comprovacions finals

Després de reiniciar el servidor, he executat aquestes ordres per comprovar que la configuració és correcta i que es manté.

![Comprovacions finals després del reinici](Imatges/21_comprovacions_finals.png)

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

## 5. Incidències

### 5.1 El FQDN no coincidia amb el nom nou

- **Problema:** després de fer `hostnamectl set-hostname marc`, `hostname` ja retornava `marc`, però a `/etc/hosts` encara hi havia `127.0.1.1 server.waytoit.test server`.
- **Causa:** `hostnamectl` només actualitza `/etc/hostname`. El nom complet es resol amb l'entrada `127.0.1.1` de `/etc/hosts`, i aquesta entrada encara tenia el nom antic.
- **Comprovació:** he obert `/etc/hosts` amb `nano` i he vist la línia amb el nom antic.
- **Solució:** he canviat aquella línia per `127.0.1.1 marc.waytoit.test marc` i he deixat igual la del `localhost`.
- **Verificació:** `hostname` retorna `marc` i `hostname -f` retorna `marc.waytoit.test`. Després de reiniciar dona el mateix resultat, així que el canvi és permanent.

## 6. Conclusions

- **El més fàcil:** crear la màquina virtual i fer la instal·lació, perquè l'instal·lador et guia molt i les opcions per defecte ja són les adequades.
- **El més difícil:** canviar el nom de la màquina, perquè amb `hostnamectl` no n'hi ha prou i he hagut d'editar `/etc/hosts`. També m'ha obligat a distingir bé entre el nom curt i el FQDN.
- **Què he recuperat del curs anterior:** l'ús del terminal (`sudo`, `apt`, `nano`) i els conceptes de xarxa que m'han calgut per entendre `ip -br a`, `ip route` i `resolvectl status`.
- **Què hauria de repassar:** com es configura la xarxa amb Netplan per posar una IP estàtica, i els modes de xarxa de VirtualBox.
- **Ho podria repetir sol?** Sí, i amb més autonomia: tinc clar l'ordre que cal seguir, que és instal·lar, actualitzar, posar el nom i comprovar-ho tot abans i després de reiniciar.
