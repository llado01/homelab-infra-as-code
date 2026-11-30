# homelab-infra-as-code

Infraestructura de laboratori **automatitzada i documentada com a codi**: virtualització amb Proxmox VE, configuració amb Ansible, contenidors amb Docker, còpies de seguretat i validació automàtica amb CI.

Aquest repositori és alhora el meu entorn de pràctiques i una mostra de com treballo: **cada canvi és reproduïble, cada decisió està justificada i cada procediment està escrit.**

> 🚧 Projecte en evolució. L'estat actual de cada part és al [ROADMAP](ROADMAP.md).

---

## 🎯 Objectius

1. **Reproduïbilitat** – poder reconstruir el laboratori des de zero seguint aquest repositori.
2. **Seguretat per defecte** – cada servidor surt enfortit (SSH, usuaris, permisos, actualitzacions).
3. **Documentació com a producte** – decisions (ADR) i procediments (runbooks) al mateix lloc que el codi.
4. **Aplicable a pimes** – els patrons d'aquí (backup, firewall base, enduriment) són els que aplicaria a una empresa petita de 5 a 20 usuaris.

## 🏗️ Arquitectura

```
                    Internet
                        │
                 ┌──────┴──────┐
                 │ Router /    │  Sense serveis exposats
                 │ Firewall    │  Gestió local (sense núvol del fabricant)
                 └──────┬──────┘
                        │  LAN de laboratori
        ┌───────────────┼──────────────────┐
        │               │                  │
┌───────┴───────┐ ┌─────┴──────────┐ ┌─────┴──────┐
│ Proxmox VE    │ │ Màquina de     │ │ Portàtil   │
│ (hipervisor)  │ │ control Debian │ │ d'admin    │
│               │ │ · Ansible      │ └────────────┘
│ ├─ VM Debian  │ │ · Docker       │
│ ├─ VM Rocky   │ │ · Apache       │
│ └─ plantilles │ │ · destí backup │◄── còpies de seguretat de Proxmox
└───────────────┘ └────────────────┘
```

Detall complet a [docs/arquitectura.md](docs/arquitectura.md).

## 🧰 Tecnologies

| Àrea | Eines |
|---|---|
| Virtualització | Proxmox VE (plantilles, cloud-init, clonació, migració) |
| Sistemes operatius | Debian, Rocky Linux |
| Gestió de configuració | Ansible (rols, inventari, Ansible Vault) |
| Contenidors | Docker, Docker Compose |
| Serveis web | Apache |
| Còpies de seguretat | vzdump de Proxmox cap a la màquina de control |
| Xarxa i seguretat | Firewall perimetral, enduriment SSH, fail2ban |
| CI/CD | GitHub Actions (ansible-lint, yamllint, shellcheck) |
| Núvol (en curs) | AWS |

## 📁 Estructura del repositori

```
.
├── proxmox/          # Plantilles, cloud-init, scripts de clonació i notes de migració
├── ansible/          # Rols i playbooks (enduriment, Docker, Apache, backup)
│   ├── roles/
│   └── inventory/    # Només exemples; l'inventari real no es publica
├── firewall/         # Política base per a una pime, documentada i justificada
├── docs/
│   ├── arquitectura.md
│   ├── decisions/    # ADR: per què cada cosa està com està
│   └── runbooks/     # Procediments pas a pas
└── .github/workflows # Validació automàtica a cada push
```

## 🚀 Com reproduir-ho

### Requisits
- Un host amb Proxmox VE instal·lat
- Una màquina de control Linux amb Ansible ≥ 2.15 i accés SSH per clau a les VM

### Passos
```bash
# 1. Clonar el repositori
git clone https://github.com/llado01/homelab-infra-as-code.git
cd homelab-infra-as-code/ansible

# 2. Crear l'inventari a partir de l'exemple
cp inventory/hosts.example.yml inventory/hosts.yml
# editar IPs i noms de host

# 3. Crear els secrets xifrats
ansible-vault create group_vars/all/vault.yml

# 4. Comprovar connectivitat
ansible all -i inventory/hosts.yml -m ping

# 5. Aplicar l'enduriment base
ansible-playbook -i inventory/hosts.yml site.yml --tags hardening --ask-vault-pass
```

## 📚 Documentació

- **Decisions d'arquitectura (ADR):** [docs/decisions/](docs/decisions/)
- **Procediments (runbooks):** [docs/runbooks/](docs/runbooks/)
- **Política de firewall per a pimes:** [firewall/README.md](firewall/README.md)

## 🔐 Seguretat

- Aquest repositori **no conté** IPs reals, contrasenyes, claus ni dades de clients.
- Els secrets es gestionen amb **Ansible Vault** i els fitxers sensibles estan exclosos al `.gitignore`.
- Les configuracions de firewall són **models genèrics**, no còpies d'instal·lacions reals.

## 👤 Autor

**Josep Lladó Gil** – Administrador de sistemes sènior (més de 25 anys en IT)
Entorns Microsoft, virtualització, núvol híbrid, seguretat (EDR, SOC, ENS) · ampliant cap a Linux, cloud i DevOps · Microsoft AZ-104

📍 Manresa · 🔗 [LinkedIn](https://www.linkedin.com/in/joseplladogil)

## 📄 Llicència

[MIT](LICENSE)
