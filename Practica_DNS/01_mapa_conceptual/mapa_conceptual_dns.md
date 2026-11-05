# Mapa conceptual: com funciona el DNS?

![Mapa conceptual DNS](mapa_conceptual_dns.png)

Per al vídeo he fet servir la versió interactiva (`mapa_conceptual_dns.html`): amb els botons 1–7 o les fletxes ← → es ressalta la branca que estic explicant. A la carpeta `diapositives/` hi ha una imatge per a cada branca.

## Versió en Mermaid

```mermaid
flowchart TB
    DNS(("DNS<br/>Domain Name System"))

    DNS -->|es defineix com| C1["1. Què és el DNS?"]
    DNS -->|es registra amb| C2["2. Contractar un domini"]
    DNS -->|està format per| C3["3. Peces del DNS"]
    DNS -->|s'organitza en| C4["4. És un arbre al revés"]
    DNS -->|resol noms amb| C5["5. Com es busca un nom?"]
    DNS -->|guarda les dades en| C6["6. Zones"]
    DNS -->|sense servidor usa| C7["7. mDNS"]

    C1 --> C1a["Tradueix noms a IP<br/>com l'agenda del mòbil"]
    C1 --> C1b["Jeràrquic i distribuït"]
    C1 --> C1c["Navegador → DNS → IP → Web<br/>no porta la web, només diu on és"]

    C2 --> C2a["ICANN/IANA → Registry → Registrador → Titular"]
    C2 --> C2b["Mirar si està lliure → pagar → posar NS → renovar"]

    C3 --> C3a["Client: hosts + cau"]
    C3 --> C3b["Resolutor recursiu: router, 8.8.8.8"]
    C3 --> C3c["Servidor autoritatiu · Reenviador"]
    C3 --> C3d["Registres: A, AAAA, CNAME, MX, NS, PTR"]
    C3 --> C3e["Port 53 · TTL"]

    C4 --> C4a["Arrel . → TLD → domini → host"]
    C4 --> C4b["FQDN www.tecnocampus.cat.<br/>de dreta a esquerra"]
    C4 --> C4c["TLD territorials, genèrics i de comunitat"]

    C5 --> C5a["Recursiva: «dona'm la resposta final»"]
    C5 --> C5b["Iterativa: arrel → .cat → autoritatiu"]
    C5 --> C5c["Cau durant el TTL"]
    C5 --> C5d["13 root servers + anycast"]
    C5 --> C5e["Non-authoritative answer = ve de la cau"]

    C6 --> C6a["Directa: nom → IP (A)"]
    C6 --> C6b["Inversa: IP → nom (PTR, in-addr.arpa)"]
    C6 --> C6c["Primària: l'original"]
    C6 --> C6d["Secundària: còpia, transferència de zona"]
    C6 --> C6e["SOA: primari, correu admin, número de sèrie"]

    C7 --> C7a["Pregunta a tota la xarxa: qui és zorin.local?"]
    C7 --> C7b["UDP 5353 · 224.0.0.251 · .local"]
    C7 --> C7c["No passa pels routers · Avahi"]
    C7 --> C7d["Zero configuració"]

    C2b -.->|NS = delegar| C4a
    C3e -.->|cau + TTL = més ràpid| C5c
```

## Fonts

- Apunts del mòdul: `07_ServeisDeNoms.md`.
- IANA: <https://www.iana.org/domains/root/db/>
