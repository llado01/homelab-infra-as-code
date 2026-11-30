# ADR-0002: Ansible per a la gestió de configuració

- **Data:** 2026-11
- **Estat:** Acceptada

## Context
Configurar els servidors a mà no és reproduïble ni auditable. Necessito una eina que permeti descriure l'estat desitjat de cada màquina i aplicar-lo de forma repetible.

## Opcions considerades
1. **Ansible** – sense agents (només SSH), YAML llegible, gran comunitat, demandat al mercat.
2. **Scripts bash** – ràpids per a tasques soltes, però difícils de mantenir i no idempotents.
3. **Puppet / Chef** – potents, però requereixen agents i són excessius per a aquesta escala.

## Decisió
**Ansible**, organitzat en **rols** reutilitzables, amb els secrets xifrats amb **Ansible Vault**.

## Conseqüències
- ✅ Les configuracions queden versionades i revisables a Git.
- ✅ Idempotència: aplicar el mateix playbook dues vegades no trenca res.
- ✅ No cal instal·lar res a les màquines gestionades.
- ⚠️ Cal disciplina: qualsevol canvi manual als servidors s'ha de portar també al codi.
