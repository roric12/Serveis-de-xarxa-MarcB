# Mapa conceptual: el servei DNS

Píndola formativa per a **Innovació Tecnològica del Maresme S.L.** · TechCloud Solutions

![Mapa conceptual DNS](mapa_conceptual_dns.png)

> Versió interactiva: obre `mapa_conceptual_dns.html` al navegador. Amb els botons 1–7 (o les fletxes ← →) es ressalta una branca mentre l'expliques al vídeo.

## Versió Mermaid

Les frases sobre les fletxes són les **paraules d'enllaç** del mapa conceptual. Les línies discontínues són relacions transversals entre branques.

```mermaid
flowchart TB
    DNS(("DNS<br/>Domain Name System"))

    DNS -->|es defineix com| C1["1. Concepte de DNS"]
    DNS -->|es registra amb| C2["2. Gestió de dominis"]
    DNS -->|està format per| C3["3. Arquitectura"]
    DNS -->|s'organitza en| C4["4. Estructura jeràrquica"]
    DNS -->|resol noms amb| C5["5. Procés de resolució"]
    DNS -->|guarda les dades en| C6["6. Tipus de zones"]
    DNS -->|sense servidor usa| C7["7. Resolució local: mDNS"]

    %% 1. Concepte
    C1 --> C1a["Base de dades jeràrquica i distribuïda<br/>nom ↔ IP · RFC 1034/1035"]
    C1 --> C1b["Objectius: noms fàcils, independència nom/IP,<br/>escalabilitat, localitzar serveis"]
    C1 --> C1c["Exemple: Navegador → DNS → IP → web HTTPS"]

    %% 2. Gestió de dominis
    C2 --> C2a["Actors: ICANN/IANA → Registry del TLD<br/>→ Registrador → Titular"]
    C2 --> C2b["Procés: disponibilitat (WHOIS/RDAP) → registrador →<br/>dades i pagament → NS (delegació) → renovació"]

    %% 3. Arquitectura
    C3 --> C3a["Client: stub resolver, fitxer hosts, cau"]
    C3 --> C3b["Resolutor recursiu: router, ISP, 8.8.8.8, 1.1.1.1"]
    C3 --> C3c["Servidor autoritatiu · Reenviador"]
    C3 --> C3d["Registres: A, AAAA, CNAME, MX, NS, SOA, PTR, SRV"]
    C3 --> C3e["Port 53 UDP/TCP · TTL i memòria cau"]

    %% 4. Jerarquia
    C4 --> C4a["Arrel . → TLD → 2n nivell → host"]
    C4 --> C4b["FQDN: www.tecnocampus.cat.<br/>es llegeix de dreta a esquerra"]
    C4 --> C4c["TLD: ccTLD .es · gTLD .com · comunitat .cat"]
    C4 --> C4d["Domini ≠ zona · delegació amb NS"]

    %% 5. Resolució
    C5 --> C5a["Recursiva: client → resolutor<br/>«dona'm la resposta final»"]
    C5 --> C5b["Iterativa: resolutor → arrel → TLD → autoritatiu<br/>cada nivell dona una referència"]
    C5 --> C5c["Root servers: 13 identitats a–m, anycast"]
    C5 --> C5d["Autoritatiu (flag aa) vs Non-authoritative (cau)"]
    C5 --> C5e["NOERROR · NXDOMAIN · SERVFAIL"]

    %% 6. Zones
    C6 --> C6a["Directa: nom → IP (A/AAAA)"]
    C6 --> C6b["Inversa: IP → nom (PTR, in-addr.arpa)"]
    C6 --> C6c["Primària: original editable"]
    C6 --> C6d["Secundària: còpia autoritativa, AXFR/IXFR"]
    C6 --> C6e["SOA: mname, rname, serial, refresh, retry, expire, minimum"]

    %% 7. mDNS
    C7 --> C7a["Multicast DNS · RFC 6762 · noms .local"]
    C7 --> C7b["UDP 5353 · 224.0.0.251 · ff02::fb"]
    C7 --> C7c["Només l'enllaç local · Avahi / Bonjour"]
    C7 --> C7d["Avantatge: zero configuració"]

    %% Relacions transversals
    C2b -.->|delegació NS| C4d
    C3e -.->|el TTL limita la cau| C5
    C6d -.->|respostes autoritatives| C5d
    C7a -.->|mateix format de missatge| C3

    classDef core fill:#13202b,color:#ffffff,stroke:#13202b
    classDef b1 fill:#e3eef8,stroke:#1f6fb2,color:#13202b
    classDef b2 fill:#f6e9e1,stroke:#a0522d,color:#13202b
    classDef b3 fill:#e2f1ea,stroke:#2b7a5b,color:#13202b
    classDef b4 fill:#ece7f8,stroke:#6a4fb3,color:#13202b
    classDef b5 fill:#f8e4e6,stroke:#b23a48,color:#13202b
    classDef b6 fill:#f5efdc,stroke:#8a6d12,color:#13202b
    classDef b7 fill:#dff1f2,stroke:#127c86,color:#13202b
    class DNS core
    class C1,C1a,C1b,C1c b1
    class C2,C2a,C2b b2
    class C3,C3a,C3b,C3c,C3d,C3e b3
    class C4,C4a,C4b,C4c,C4d b4
    class C5,C5a,C5b,C5c,C5d,C5e b5
    class C6,C6a,C6b,C6c,C6d,C6e b6
    class C7,C7a,C7b,C7c,C7d b7
```

## Com cobreix la rúbrica

| Criteri de la rúbrica (vídeo, 3 punts) | On és al mapa |
|---|---|
| Jerarquia | Branca 4 (arbre, FQDN, TLD, domini/zona) |
| Registres | Branca 3 (A, AAAA, CNAME, MX, NS, SOA, PTR, SRV) |
| Zones | Branca 6 (directa/inversa, primària/secundària) |
| TTL | Branques 3 i 5, relació 3 ↔ 5 |
| SOA | Branca 6 (camps del SOA) |
| mDNS | Branca 7 (UDP 5353, multicast, `.local`) |
| Mapa visual i llenguatge adaptat al client | Exemples (`tecnocampus.cat`), analogia de l'agenda, colors per branca |

Els 7 punts de l'enunciat (concepte, gestió de dominis, arquitectura, jerarquia, resolució, zones i mDNS) són les 7 branques, numerades en l'ordre recomanat per al vídeo.

## Fonts

- Material del curs: `07_ServeisDeNoms.md` (apartats 1–23 i 39–41).
- RFC 1034 i 1035 (DNS), RFC 6762 (mDNS).
- IANA, base de dades de la zona arrel: <https://www.iana.org/domains/root/db/>
- root-servers.org: <https://root-servers.org/>
