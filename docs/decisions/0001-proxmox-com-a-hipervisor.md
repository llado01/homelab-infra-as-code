# ADR-0001: Proxmox VE com a hipervisor del laboratori

- **Data:** 2026-11
- **Estat:** Acceptada

## Context
Necessito un hipervisor per al laboratori que funcioni en maquinari modest (i5, 16 GB de RAM, SSD de 256 GB), sense cost de llicència i que també sigui realista per a pimes.

## Opcions considerades
1. **Proxmox VE** – gratuït, basat en Debian, KVM i contenidors LXC, còpies de seguretat integrades, API i interfície web. Molt usat en pimes.
2. **VMware ESXi** – estàndard empresarial, però amb canvis de llicenciament que el fan poc viable per a laboratori i per a pimes.
3. **Hyper-V** – el conec bé de l'entorn Microsoft, però no aporta l'aprenentatge Linux que busco.
4. **Màquines virtuals al portàtil** – simple, però no simula un servidor real i consumeix els recursos del dia a dia.

## Decisió
**Proxmox VE**, perquè combina cost zero, base Linux (reforça el meu aprenentatge), còpies de seguretat integrades i és una alternativa real per a pimes que surten de VMware.

## Conseqüències
- ✅ Pràctica directa amb plantilles, clonació, migració i còpies de seguretat.
- ✅ Coneixement aplicable a clients pime.
- ⚠️ Un sol node: no es pot practicar l'alta disponibilitat ni la migració en viu entre nodes.
- ⚠️ RAM limitada: cal dimensionar les VM de forma ajustada.
