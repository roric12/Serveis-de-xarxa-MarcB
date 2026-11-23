# UD3.AA2. Comandes bàsiques de resolució de noms

**Mòdul:** 0227 Serveis de Xarxa · CFGM SMX
**RA2:** Serveis de resolució de noms
**Entorn de proves:** màquina virtual Zorin OS (VirtualBox) · usuari `usuari@usuari-VirtualBox`

---

## Introducció

Les comandes bàsiques per fer consultes de noms són:

| Sistema | Comandes |
|---|---|
| Windows | `nslookup`, `Resolve-DnsName` |
| Linux | `nslookup`, `dig` |

Totes les proves d'aquesta pràctica s'han fet des de la terminal de Linux amb `nslookup` i `dig`. Abans de començar es comprova que les eines estan instal·lades:

```bash
which dig nslookup avahi-resolve
```

Totes tres eines són a `/usr/bin`, així que no cal instal·lar res.

---

## 1. Consulta la IP de www.xtec.cat i comprova que la resposta és no autoritativa

**Comandes:**

```bash
nslookup www.xtec.cat
dig www.xtec.cat
```

![nslookup www.xtec.cat](captures/01a_nslookup_xtec.png)

![dig www.xtec.cat](captures/01b_dig_xtec.png)

**Resultat:**
- La IP de `www.xtec.cat` és **83.247.151.214**.
- `nslookup` indica **"Non-authoritative answer"**.
- A `dig`, la línia `flags: qr rd ra` **no** conté el flag `aa` (*authoritative answer*).
- El servidor que ha respost és `127.0.0.53`, el resolutor local del sistema (systemd-resolved). No té la zona `xtec.cat` i ha hagut de fer ell la consulta, així que la resposta és de "segona mà".

---

## 2. Consulta el NS del domini upf.edu fent servir el servidor de Google 8.8.8.8

**Comanda:**

```bash
dig @8.8.8.8 upf.edu ns
```

> Equivalent amb nslookup: `nslookup -type=ns upf.edu 8.8.8.8`

![dig @8.8.8.8 upf.edu ns](captures/02_ns_upf_8888.png)

**Resultat:**
- La línia `SERVER: 8.8.8.8#53(8.8.8.8)` confirma que ha respost el servidor de Google.
- El domini `upf.edu` té **4 servidors de noms**:
  - `ns1.upf.edu`
  - `ns2.upf.edu`
  - `ns3.upf.edu`
  - `ns6.upf.edu`

---

## 3. Consulta www.upf.edu a un servidor de noms de la UPF i comprova que la resposta és autoritativa

**Comanda** (amb `ns1.upf.edu`, obtingut a l'exercici anterior):

```bash
dig @ns1.upf.edu www.upf.edu
```

![dig @ns1.upf.edu www.upf.edu](captures/03_dig_autoritatiu_upf.png)

**Resultat:**
- Ara la línia de flags és `flags: qr aa rd`. Hi apareix el flag **`aa`**, així que la resposta és **autoritativa**: el servidor té la zona `upf.edu`.
- També surt `WARNING: recursion requested but not available`. El servidor de la UPF només respon sobre els seus dominis i no fa consultes recursives per a altres.
- `www.upf.edu` és un **CNAME** de `www.upf.edu.cdn.cloudflare.net` (la web es publica a través de Cloudflare).
- El servidor que ha respost és `84.89.128.12` (`ns1.upf.edu`).

---

## 4. Consulta els servidors de correu (MX) de upf.edu

**Comanda:**

```bash
nslookup -type=mx upf.edu
```

> Equivalent amb dig: `dig upf.edu mx`

![nslookup -type=mx upf.edu](captures/04_mx_upf.png)

**Resultat:** el correu de la UPF està gestionat per Google. Aquests són els registres MX (com més baix el número, més prioritat):

| Prioritat | Servidor de correu |
|---|---|
| 1 | aspmx.l.google.com |
| 5 | alt1.aspmx.l.google.com |
| 5 | alt2.aspmx.l.google.com |
| 10 | alt3.aspmx.l.google.com |
| 10 | alt4.aspmx.l.google.com |

---

## 5. Comprova que el servidor de noms de la UPF no resol el domini escolapia.cat

**Comanda:**

```bash
dig @ns1.upf.edu escolapia.cat
```

![dig @ns1.upf.edu escolapia.cat](captures/05_refused_escolapia.png)

**Resultat:**
- `status: REFUSED`: el servidor rebutja la consulta.
- `ANSWER: 0`: no retorna cap adreça IP.
- `WARNING: recursion requested but not available`.

El motiu és que `ns1.upf.edu` és un servidor **autoritatiu** només per als dominis de la UPF. No té la zona `escolapia.cat` i no fa consultes recursives per a altres dominis, així que no pot respondre.

---

## 6. Mostra el registre SOA del domini escolapia.cat

**Comanda:**

```bash
dig escolapia.cat soa
```

> Equivalent amb nslookup: `nslookup -type=soa escolapia.cat`

![dig escolapia.cat soa](captures/06_soa_escolapia.png)

**Resultat:** el registre SOA (*Start Of Authority*) és:

```
escolapia.cat. 899 IN SOA dns1.nominalia.com. root.dns1.nominalia.com. 1793976590 86400 7200 2592000 300
```

| Camp | Valor | Significat |
|---|---|---|
| Servidor primari (MNAME) | `dns1.nominalia.com` | Servidor DNS principal de la zona |
| Responsable (RNAME) | `root.dns1.nominalia.com` | Correu de l'administrador (`root@dns1.nominalia.com`) |
| Serial | `1793976590` | Versió de la zona |
| Refresh | `86400` s (24 h) | Cada quant els secundaris comproven si hi ha canvis |
| Retry | `7200` s (2 h) | Temps d'espera per tornar-ho a provar si falla el refresh |
| Expire | `2592000` s (30 dies) | Temps a partir del qual els secundaris deixen de respondre si no contacten el primari |
| Minimum TTL | `300` s (5 min) | TTL per a les respostes negatives |

El domini `escolapia.cat` està allotjat als servidors DNS de **Nominalia**.

---

## 7. Consulta mDNS entre dues màquines virtuals

**Comandes:**

```bash
hostname                      # nom de la pròpia màquina
avahi-browse -at              # equips i serveis mDNS de la xarxa local
```

![avahi-browse](captures/07_avahi_browse.png)

**Resultat:** la màquina es diu `usuari-VirtualBox`, així que a mDNS és `usuari-VirtualBox.local`. Pel moment, `avahi-browse` només troba una impressora (EPSON AM-C4000) a la interfície `enp0s8`. Encara no hi ha cap segona màquina virtual engegada a la xarxa.

> ⚠️ **Pendent:** cal engegar una segona VM a la mateixa xarxa (adaptador pont, xarxa NAT o xarxa interna) i fer la consulta des d'una màquina a l'altra:
>
> ```bash
> getent hosts <nom-altra-vm>.local
> avahi-resolve -n <nom-altra-vm>.local
> ping -c 3 <nom-altra-vm>.local
> ```
>
> Des de Windows: `Resolve-DnsName <nom-altra-vm>.local`

---

## Conclusions

- **`nslookup`** és ràpida i fàcil de llegir. Indica explícitament si la resposta és *Non-authoritative*.
- **`dig`** dona molta més informació: capçalera, flags, seccions i servidor que respon. El flag **`aa`** indica si la resposta és autoritativa.
- Amb `@servidor` (a dig) o amb el segon paràmetre (a nslookup) es pot triar a quin servidor DNS es fa la consulta.
- Un servidor **autoritatiu** respon amb el flag `aa` per als seus dominis. Si no fa recursió, rebutja (`REFUSED`) les consultes per a dominis que no són seus.
- Els registres **NS**, **MX** i **SOA** donen informació de la infraestructura d'un domini: qui en resol els noms, qui en gestiona el correu i qui n'és el responsable.
