# Guió de la píndola formativa: el servei DNS

**Durada objectiu:** uns 6 minuts (el text té unes 750 paraules, que a ritme tranquil i amb les pauses per assenyalar el mapa surten cap als 6 minuts)
**Suport visual:** `mapa_conceptual_dns.html` (botons 1–7 o fletxes ← → per ressaltar cada branca)
**Públic:** personal tècnic d'Innovació Tecnològica del Maresme S.L.

## Com fer servir aquest guió

- El text en cursiva *[així]* és el que fas a la pantalla. El text normal és el que dius.
- No cal llegir-ho paraula per paraula. Si ho dius amb les teves paraules, millor: sonarà més natural.
- Parla tranquil. Les pauses per assenyalar el mapa també compten: aprofita-les.
- Abans de gravar, obre el mapa a pantalla completa i comprova que els botons 1–7 funcionen.
- Grava amb OBS o similar, amb el micro a prop. Si t'equivoques, para, respira i torna a començar la frase: després ho talles.

| # | Bloc | Branca del mapa | Temps aprox. |
|---|---|---|---|
| 0 | Presentació | Tot | 0:00 – 0:20 |
| 1 | Què és el DNS | 1 | 0:20 – 1:00 |
| 2 | Contractar un domini | 2 | 1:00 – 1:35 |
| 3 | Arquitectura i registres | 3 | 1:35 – 2:25 |
| 4 | Estructura jeràrquica | 4 | 2:25 – 3:05 |
| 5 | Procés de resolució | 5 | 3:05 – 4:15 |
| 6 | Tipus de zones i SOA | 6 | 4:15 – 5:10 |
| 7 | Resolució local: mDNS | 7 | 5:10 – 5:45 |
| 8 | Tancament | Tot | 5:45 – 6:00 |

---

## 0. Presentació (0:00 – 0:20)

*[Mapa sencer a la pantalla, botó «Tot».]*

Hola! Sóc en Marc, tècnic en pràctiques de TechCloud Solutions. Com que heu tingut problemes de webs que tarden a carregar, avui us explico com funciona el DNS amb aquest mapa de set branques. Som-hi!

---

## 1. Què és el DNS (0:20 – 1:00)

*[Botó 1.]*

DNS vol dir *Domain Name System*. És com l'agenda del mòbil: busques un nom i el mòbil ja sap el número. A Internet els ordinadors parlen amb adreces IP, però nosaltres escrivim noms com `tecnocampus.cat`, i el DNS fa la traducció.

És una base de dades **jeràrquica**, perquè va per nivells, i **distribuïda**, perquè està repartida per servidors de tot el món. Així podem fer servir noms fàcils i canviar la IP d'un servidor sense canviar-ne el nom.

*[Assenyala l'exemple Navegador → DNS → IP → Web.]*

El navegador pregunta al DNS, rep la IP i després es connecta a la web. Compte: **el DNS no porta la web**, només diu on és. Si el DNS respon bé però la web no carrega, el problema és un altre.

---

## 2. Contractar un domini (1:00 – 1:35)

*[Botó 2.]*

Per tenir un domini, la cadena és: l'**ICANN** i la **IANA** ho coordinen tot; el **registry** gestiona cada terminació, com la Fundació puntCAT amb el `.cat`; i el **registrador** és l'empresa que us el ven.

Mireu si el nom està lliure, el pagueu per anys, indiqueu els vostres servidors **NS** perquè el `.cat` us **delegui** el domini, i recordeu renovar-lo.

---

## 3. Arquitectura i registres (1:35 – 2:25)

*[Botó 3.]*

Les peces són: el **client**, que és el vostre ordinador amb el fitxer `hosts` i una cau; el **resolutor recursiu**, que busca la resposta per vosaltres, com el router o el `8.8.8.8` de Google; i el **servidor autoritatiu**, que té les dades oficials del domini. També hi ha **reenviadors**, que són servidors als quals un DNS passa les consultes que no sap resoldre. Tot va pel **port 53**, normalment per UDP.

*[Assenyala els xips de registres.]*

Les dades es guarden en **registres**: l'**A** va de nom a IPv4; l'**AAAA**, a IPv6; el **CNAME** és un àlies; l'**MX** és el correu; l'**NS** diu els servidors autoritatius; i el **PTR** va d'IP a nom.

Cada registre té un **TTL**: els segons que es pot guardar a la cau.

---

## 4. Estructura jeràrquica (2:25 – 3:05)

*[Botó 4.]*

El DNS és un **arbre al revés**. A dalt, l'**arrel**, que és un punt. A sota, els **TLD**, com `.com`, `.es` o `.cat`. Després el domini, `tecnocampus`, i a sota els hosts, com `www`.

*[Assenyala el FQDN de la capçalera.]*

El nom complet amb el punt final es diu **FQDN**, i es llegeix **de dreta a esquerra**: arrel, `.cat`, `tecnocampus`, `www`. Els TLD poden ser territorials, com `.es`, genèrics, com `.com`, o de comunitat, com el `.cat`.

---

## 5. Procés de resolució (3:05 – 4:15)

*[Botó 5. És el bloc més important: ves a poc a poc.]*

Què passa quan escrivim `tecnocampus.cat`?

*[Segueix la fletxa Client → Resolutor → Arrel → TLD → Autoritatiu.]*

L'ordinador pregunta al resolutor amb una consulta **recursiva**: «dona'm la resposta final».

El resolutor pregunta de manera **iterativa**. El **servidor arrel** li diu «pregunta al `.cat`». El `.cat` li diu «pregunta als servidors de `tecnocampus.cat`». I el **servidor autoritatiu** li dona la IP.

Aquesta resposta es guarda a la **cau** durant el TTL, i la pròxima vegada va molt més ràpid.

O sigui: a la **recursiva** demanes la resposta final; a la **iterativa** cada servidor et diu a qui has de preguntar.

Dels **root servers** n'hi ha 13 noms, però en realitat són centenars de servidors pel món gràcies a l'**anycast**.

I si la resposta ve de la cau d'un resolutor, sortirà *Non-authoritative answer*: no està malament, només que no ve del servidor oficial. Ho veurem a la pràctica amb `nslookup`.

---

## 6. Tipus de zones i SOA (4:15 – 5:10)

*[Botó 6.]*

Les dades es guarden en **zones**. La **directa** va de nom a IP. La **inversa**, d'IP a nom, amb registres **PTR**, i la IP s'escriu al revés dins d'`in-addr.arpa`.

La **zona primària** és l'original, on es fan els canvis. La **secundària** és una còpia en un altre servidor: si el primari cau, el domini continua funcionant. La còpia es fa amb una **transferència de zona**.

*[Assenyala els camps del SOA.]*

I el registre **SOA** té les dades de la zona: el servidor primari, el correu de l'administrador, que s'escriu amb un punt en lloc de l'arrova, i el **número de sèrie**. Quan es canvia la zona, el serial puja i el secundari sap que s'ha d'actualitzar.

---

## 7. Resolució local: mDNS (5:10 – 5:45)

*[Botó 7.]*

I sense servidor DNS? Aquí entra l'**mDNS**. Un equip pregunta a tota la xarxa local «qui és `zorin.local`?», i l'equip amb aquest nom contesta amb la seva IP.

Fa servir el port **UDP 5353**, l'adreça multicast **224.0.0.251** i noms acabats en **`.local`**. Només funciona dins la mateixa xarxa, perquè no passa pels routers. A Linux ho fa **Avahi**. L'avantatge: **zero configuració**, ideal per a impressores.

---

## 8. Tancament (5:45 – 6:00)

*[Botó «Tot», mapa sencer.]*

En resum: el DNS tradueix noms a IP amb un sistema en arbre, i la cau fa que vagi ràpid. Ho comprovarem a l'auditoria amb `dig` i `nslookup`. Gràcies!

---

## Consells per treure bona nota

- **Durada:** cronometra't en un assaig. La rúbrica demana **mínim 5 minuts**, així que no corris. Si et quedes per sota de 5:30, afegeix una frase del mapa: la diferència entre NOERROR, NXDOMAIN i SERVFAIL (bloc 5) o els temps refresh, retry i expire del SOA (bloc 6).
- **Visual:** canvia de branca amb els botons just quan comencis cada bloc. És el que la rúbrica valora com a «mapa conceptual visual».
- **Llenguatge per al client:** fes servir les analogies (l'agenda del mòbil, l'arbre al revés). La rúbrica valora que adaptis el llenguatge.
- **Conceptes que la rúbrica demana explícitament:** jerarquia (bloc 4), registres (bloc 3), zones (bloc 6), TTL (blocs 3 i 5), SOA (bloc 6) i mDNS (bloc 7). Encara que el guió és curt, els diu tots: no en treguis cap.
- **Càmera:** si pots, posa't en una finestreta petita a la cantonada. No és obligatori, però dona un toc més professional.
- **Enllaç:** puja'l a YouTube com a «no llistat» o a Google Drive amb permís de visualització obert per a qualsevol amb l'enllaç, i comprova-ho des d'una finestra d'incògnit.
