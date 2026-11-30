# Roadmap

Estat del projecte. S'actualitza a mesura que avanço.

**Llegenda:** ✅ fet · 🔄 en curs · ⏳ pendent

## Fase 1 — Base del laboratori
- 🔄 Proxmox VE instal·lat i documentat
- 🔄 Màquina de control Debian (Ansible, Docker, Apache)
- ✅ Còpies de seguretat de Proxmox cap a la màquina de control
- ⏳ Documentar l'arquitectura i les primeres decisions (ADR)

## Fase 2 — Automatització amb Ansible
- ⏳ Rol `hardening_debian`: SSH per clau, usuaris, sudo, permisos, actualitzacions automàtiques, fail2ban
- ⏳ Rol `docker`
- ⏳ Rol `apache` amb virtual host d'exemple
- ⏳ Rol `backup`: verificació i rotació de còpies
- ⏳ Suport per a Rocky Linux (a més de Debian)

## Fase 3 — Proxmox avançat
- ⏳ Plantilla Debian amb cloud-init
- ⏳ Script de clonació de VM des de plantilla
- ⏳ Procediment documentat de migració i restauració de VM

## Fase 4 — Xarxa i seguretat
- ⏳ Política base de firewall per a pime (model genèric)
- ⏳ Segmentació de xarxa al laboratori (VLAN)
- ⏳ Accés remot segur (VPN)

## Fase 5 — CI/CD i núvol
- ⏳ GitHub Actions: lint d'Ansible, YAML i scripts
- ⏳ Proves dels rols amb Molecule
- ⏳ Desplegament equivalent a AWS
