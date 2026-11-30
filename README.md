# 0227 Serveis en Xarxa

**Alumne:** Marc Bruguera
**Cicle:** CFGM Sistemes Microinformàtics i Xarxes (2n SMX)
**Curs:** 2026-2027

## Presentació

En aquest repositori hi ha les activitats que entrego a la matèria 0227 Serveis en Xarxa. Està organitzat per resultats d'aprenentatge (RA) i unitats didàctiques (UD). Cada activitat té la seva pròpia carpeta, amb els documents, les configuracions i les captures d'evidència. L'aniré actualitzant després de cada entrega i em servirà per seguir com avanço al llarg del curs.

Estats que faig servir: ✅ Lliurada · 🔄 En curs · ⏳ Pendent · 📘 Teoria (apunts, no avaluable)

## Estructura

```
0227-Serveis-en-Xarxa/
├── README.md
├── RA01/
│   ├── UD0_Ubuntu_Server/
│   │   ├── AA1_Instalacio_Ubuntu_Server/
│   │   └── AA2_Ampliacions_Ubuntu_Server/
│   └── UD2_Serveis_DHCP/
│       ├── AA1_Teoria_DHCP/
│       └── AA2_Servidor_DHCP/
└── RA02/
    └── UD3_Serveis_de_Nom_DNS/
        ├── AA1_Teoria_i_Diagnosi_DNS/
        └── AA2_Comandes_Basiques_DNS/
```

Si una activitat té moltes evidències, les guardo en una subcarpeta (`Imatges/`, `img/`, etc.) dins de la mateixa activitat. Quan lliuri les tasques que encara estan pendents, n'afegiré les carpetes a l'estructura.

---

## RA01

### UD0 · Instal·lació i documentació d'Ubuntu Server

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 · Instal·lació i documentació inicial d'Ubuntu Server | ✅ Lliurada | [AA1_Instalacio_Ubuntu_Server](RA01/UD0_Ubuntu_Server/AA1_Instalacio_Ubuntu_Server/) |
| AA2 · Ampliacions d'Ubuntu Server (configuració de xarxa amb Netplan) | ✅ Lliurada | [AA2_Ampliacions_Ubuntu_Server](RA01/UD0_Ubuntu_Server/AA2_Ampliacions_Ubuntu_Server/) |

### UD1 · Repàs de xarxes TCP/IP

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 · Xarxes TCP/IP | ✅ Lliurada (en paper) | — (lliurada en paper, sense versió digital) |
| Repàs de xarxes TCP/IP | ✅ Lliurada (en paper) | — (lliurada en paper, sense versió digital) |

### UD2 · Serveis DHCP

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 · Teoria DHCP (apunts, base per a l'AA2) | 📘 Teoria (no avaluable) | [AA1_Teoria_DHCP](RA01/UD2_Serveis_DHCP/AA1_Teoria_DHCP/) |
| AA2 · Avaluació del servidor DHCP amb Kea (configuració, anàlisi amb Wireshark, reserves per MAC) | ✅ Lliurada | [AA2_Servidor_DHCP](RA01/UD2_Serveis_DHCP/AA2_Servidor_DHCP/) |

---

## RA02

### UD3 · Serveis de noms (DNS)

| Tasca | Estat | Carpeta |
|---|---|---|
| AA1 · Teoria i diagnosi DNS (mapa conceptual, píndola en vídeo i auditoria amb `dig`, `nslookup` i mDNS) | ✅ Lliurada | [AA1_Teoria_i_Diagnosi_DNS](RA02/UD3_Serveis_de_Nom_DNS/AA1_Teoria_i_Diagnosi_DNS/) |
| AA2 · Comandes bàsiques de resolució de noms | ✅ Lliurada | [AA2_Comandes_Basiques_DNS](RA02/UD3_Serveis_de_Nom_DNS/AA2_Comandes_Basiques_DNS/) |

---

## Ús d'intel·ligència artificial

He fet servir **Claude (Anthropic)** com a assistent en algunes activitats. Cada carpeta d'activitat té un fitxer `US_IA.md` que explica si s'hi ha fet servir IA i on són les converses d'aquella tasca.

**Converses que afecten tot el repositori.** L'estructura general del repositori (organització per RA/UD/AA, reanomenar les carpetes `Practica_DNS` i `Comandes_DNS` i crear aquest README) s'ha fet amb l'ajuda de Claude Code. La conversa és a:

- [IA/estructura_repositori.md](IA/estructura_repositori.md)
