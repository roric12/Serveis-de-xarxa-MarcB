# Ús d'IA en aquesta activitat

**Eina:** Claude (Anthropic)

## Per a què l'he fet servir

- Estructurar la documentació en Markdown (índex, taules d'objectius i de dades de la pràctica).
- Resoldre dubtes sobre l'estructura del fitxer `kea-dhcp4.conf` (subxarxa, pool, opcions i reserves).
- Entendre el procés DORA i per què uns paquets van en broadcast i d'altres en unicast, per poder fer l'anàlisi de Wireshark.

## Feina meva

- Muntar l'escenari a VirtualBox (servidor Ubuntu i client Zorin OS), configurar Netplan i instal·lar i configurar Kea amb les dades del meu número de llista.
- Desactivar DHCPv6 i DDNS, fer la captura amb Wireshark i identificar-hi els paquets reals.
- Fer totes les captures de `img/` i comprovar al client l'adreça, la porta d'enllaç, el DNS i la reserva per MAC.
