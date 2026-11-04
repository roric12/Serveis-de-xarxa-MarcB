# Guió de la píndola formativa: el servei DNS

**Durada objectiu:** uns 8 minuts (el text té unes 1.100 paraules, que a ritme normal surten entre 7 i 9 minuts amb les pauses)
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
| 0 | Presentació | Tot | 0:00 – 0:30 |
| 1 | Què és el DNS | 1 | 0:30 – 1:25 |
| 2 | Contractar un domini | 2 | 1:25 – 2:15 |
| 3 | Arquitectura i registres | 3 | 2:15 – 3:20 |
| 4 | Estructura jeràrquica | 4 | 3:20 – 4:15 |
| 5 | Procés de resolució | 5 | 4:15 – 5:45 |
| 6 | Tipus de zones i SOA | 6 | 5:45 – 7:00 |
| 7 | Resolució local: mDNS | 7 | 7:00 – 7:50 |
| 8 | Resum i tancament | Tot | 7:50 – 8:15 |

---

## 0. Presentació (0:00 – 0:30)

*[Mapa sencer a la pantalla, botó «Tot».]*

Hola, què tal! Sóc en Marc, tècnic en pràctiques de TechCloud Solutions. Com que heu tingut problemes de connexió i webs que tarden a obrir-se, avui us explicaré com funciona el DNS, que és una peça clau perquè tot això vagi bé.

Ho farem amb aquest mapa conceptual de set branques, i anirem una per una. Som-hi!

---

## 1. Què és el DNS (0:30 – 1:25)

*[Botó 1.]*

DNS vol dir *Domain Name System*, sistema de noms de domini. És com l'agenda del mòbil: vosaltres no us sabeu els números de memòria, busqueu el nom i el mòbil ja sap el número. A Internet passa igual: els ordinadors parlen amb adreces IP, però nosaltres escrivim noms com `tecnocampus.cat`. El DNS fa aquesta traducció.

Tècnicament és una base de dades **jeràrquica**, perquè va per nivells, i **distribuïda**, perquè està repartida per milers de servidors de tot el món.

Serveix perquè fem servir noms fàcils de recordar, perquè una empresa pugui canviar la IP sense canviar el nom, i perquè el sistema pugui créixer sense dependre d'un únic servidor.

*[Assenyala l'exemple Navegador → DNS → IP → Web.]*

A l'exemple ho veieu: el navegador pregunta al DNS, rep la IP i després es connecta a la web. Compte, **el DNS no us porta la web**, només us diu on és.

---

## 2. Contractar un domini (1:25 – 2:15)

*[Botó 2.]*

Si voleu un domini per a l'empresa, hi ha diversos actors. A dalt hi ha l'**ICANN** i la **IANA**, que ho coordinen tot a nivell mundial. Després, el **registry** de cada terminació: el `.cat` el gestiona la Fundació puntCAT i el `.es`, Red.es. Però vosaltres tractareu amb un **registrador**, que és l'empresa que us el ven. I el **titular** sou vosaltres.

Els passos són:
1. Mirar si el nom està lliure, per exemple amb un WHOIS.
2. Triar la terminació i el registrador.
3. Posar les dades i pagar, normalment per anys.
4. Indicar els vostres servidors **NS**. Així el `.cat` sap a qui ha de **delegar** el domini.
5. I renovar-lo a temps, que si no, el perdeu.

---

## 3. Arquitectura i registres (2:15 – 3:20)

*[Botó 3.]*

Quines peces té el DNS? Primer, el **client**, el vostre ordinador, que té un resolutor local, el fitxer `hosts` i una memòria cau.

Després, el **resolutor recursiu**, que és qui busca la resposta per vosaltres: el router, el del proveïdor d'Internet o un de públic com el `8.8.8.8` de Google.

Després, el **servidor autoritatiu**, que té les dades oficials d'un domini, i els **reenviadors**, als quals un DNS passa les consultes que no sap resoldre. Tot això va pel **port 53**, normalment per UDP.

*[Assenyala els xips de registres.]*

La informació es guarda en **registres**. Els més importants: l'**A**, que va de nom a IPv4, i l'**AAAA** per a IPv6; el **CNAME**, que és un àlies; l'**MX**, per al correu; l'**NS**, que diu quins servidors són autoritatius; el **SOA**, que ara veurem; i el **PTR**, que va d'IP a nom.

I cada registre té un **TTL**: els segons que es pot guardar a la cau abans de tornar a preguntar.

---

## 4. Estructura jeràrquica (3:20 – 4:15)

*[Botó 4.]*

El DNS és com un **arbre al revés**. A dalt hi ha l'**arrel**, que és un punt. A sota, els **TLD**: `.com`, `.es`, `.cat`... Després els dominis de segon nivell, com `tecnocampus`, i a sota els hosts, com `www`.

*[Assenyala el FQDN de la capçalera.]*

El nom complet amb el punt final, `www.tecnocampus.cat.`, es diu **FQDN**. El truc és que **es llegeix de dreta a esquerra**: arrel, `.cat`, `tecnocampus` i `www`.

Els TLD poden ser **territorials**, com `.es`; **genèrics**, com `.com`; o de **comunitat**, com el `.cat`.

I una última idea: un **domini** és una branca de l'arbre, i una **zona** és la part que s'administra junta. Quan una part passa a uns altres servidors, es **delega** amb registres NS.

---

## 5. Procés de resolució (4:15 – 5:45)

*[Botó 5. És el bloc més important: ves a poc a poc.]*

Què passa quan escrivim `tecnocampus.cat` al navegador?

*[Segueix la fletxa Client → Resolutor → Arrel → TLD → Autoritatiu.]*

L'ordinador pregunta al resolutor, i aquesta consulta és **recursiva**: li diu «dona'm la resposta final, fes tu la feina».

Llavors el resolutor pregunta de manera **iterativa**. Primer a un **servidor arrel**, que no sap la IP però li diu «pregunta al `.cat`». El `.cat` tampoc la sap i li diu «pregunta als servidors de `tecnocampus.cat`». I aquest, el **servidor autoritatiu**, sí que li dona la IP.

El resolutor ens la torna i la guarda a la **cau** durant el TTL. Així, la pròxima vegada no cal fer tot el camí i va molt més ràpid.

O sigui: a la **recursiva** demanes la resposta final; a la **iterativa** cada servidor et diu a qui preguntar.

Dels **root servers** n'hi ha 13 noms, de la `a` a la `m`, però no són 13 ordinadors: són centenars pel món que comparteixen IP gràcies a l'**anycast**.

I quan la resposta ve de la cau d'un resolutor, us sortirà *Non-authoritative answer*. No vol dir que estigui malament, només que no ve del servidor oficial. Ho veurem a la pràctica amb `nslookup`.

---

## 6. Tipus de zones i SOA (5:45 – 7:00)

*[Botó 6.]*

Les dades es guarden en **zones**. La **zona directa** va de nom a IP, amb registres A. La **zona inversa** fa el contrari, d'IP a nom, amb registres **PTR**, i la IP s'escriu al revés dins d'`in-addr.arpa`.

Després, la **zona primària** és l'original, on es fan els canvis. La **secundària** és una còpia de només lectura en un altre servidor, que també respon de manera autoritativa. Si el primari cau, el domini continua funcionant. La còpia es fa amb una **transferència de zona**.

*[Assenyala els camps del SOA.]*

Com sap el secundari que hi ha canvis? Pel registre **SOA**. Hi ha el servidor primari, el correu de l'administrador, que s'escriu amb un punt en lloc de l'arrova, i el **número de sèrie**. Cada cop que es canvia la zona, el serial puja, i quan el secundari veu que ha canviat, es baixa la versió nova. També té uns temps: el **refresh**, cada quant ho comprova; el **retry**, quan torna a provar; i l'**expire**, quan deixa de fer servir la còpia.

---

## 7. Resolució local: mDNS (7:00 – 7:50)

*[Botó 7.]*

I si estem en una xarxa petita sense servidor DNS? Per exemple, per trobar una impressora.

Aquí entra l'**mDNS**, el *Multicast DNS*. Un equip pregunta a tota la xarxa local «qui és `zorin.local`?», i l'equip que té aquest nom contesta ell mateix amb la seva IP. Sense servidor.

Fa servir el port **UDP 5353**, l'adreça multicast **224.0.0.251** i noms acabats en **`.local`**. Només funciona dins la mateixa xarxa, no passa pels routers. A Linux ho fa **Avahi** i a Apple, **Bonjour**.

L'avantatge és que és **zero configuració**: connectes l'equip i ja el trobes pel nom.

---

## 8. Resum i tancament (7:50 – 8:15)

*[Botó «Tot», mapa sencer.]*

Resumint: el DNS tradueix noms a IP, s'organitza en un arbre, la resolució passa per l'arrel, el TLD i l'autoritatiu, i les dades es guarden en zones amb registres. I la cau i el TTL són clau per a la velocitat.

Això és el que analitzarem a l'auditoria amb `dig` i `nslookup`. Gràcies per l'atenció!

---

## Consells per treure bona nota

- **Durada:** cronometra't en un assaig. Si et passes de 9:30, escurça el bloc 3. Si no arribes a 6 minuts, afegeix la diferència entre NOERROR, NXDOMAIN i SERVFAIL (bloc 5) o el camp *minimum* del SOA (bloc 6), que surten al mapa.
- **Visual:** canvia de branca amb els botons just quan comencis cada bloc. És el que la rúbrica valora com a «mapa conceptual visual».
- **Llenguatge per al client:** fes servir les analogies (l'agenda del mòbil, l'arbre al revés). La rúbrica valora que adaptis el llenguatge.
- **Conceptes que la rúbrica demana explícitament:** jerarquia (bloc 4), registres (bloc 3), zones (bloc 6), TTL (blocs 3 i 5), SOA (bloc 6) i mDNS (bloc 7). Assegura't de dir-los tots.
- **Càmera:** si pots, posa't en una finestreta petita a la cantonada. No és obligatori, però dona un toc més professional.
- **Enllaç:** puja'l a YouTube com a «no llistat» o a Google Drive amb permís de visualització obert per a qualsevol amb l'enllaç, i comprova-ho des d'una finestra d'incògnit.
