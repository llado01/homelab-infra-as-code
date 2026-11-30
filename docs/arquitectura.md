# Arquitectura del laboratori

## Visió general

El laboratori simula la infraestructura d'una empresa petita amb recursos limitats: un únic hipervisor, una màquina de control i un firewall perimetral. L'objectiu és treballar amb restriccions reals (maquinari modest) i fer-ho tot reproduïble.

## Components

### Hipervisor — Proxmox VE
| Recurs | Valor |
|---|---|
| CPU | Intel Core i5 |
| RAM | 16 GB |
| Disc | SSD de 256 GB |
| Rol | Executa les VM de prova i les plantilles |

Amb 16 GB de RAM, les VM es dimensionen de forma ajustada (1–2 vCPU, 1–4 GB de RAM) i es prioritzen les plantilles amb cloud-init per crear i destruir màquines ràpidament.

### Màquina de control — Debian
- Executa **Ansible** contra la resta de màquines.
- Serveix **Docker** i **Apache** per a proves.
- Fa de **destí de les còpies de seguretat** de Proxmox.

### Firewall perimetral
- Gestió **local** (mode autònom, sense dependència del núvol del fabricant).
- **Cap servei exposat** a Internet.
- Política base descrita a [firewall/README.md](../firewall/README.md).

## Xarxa

| Xarxa | Rang (exemple) | Ús |
|---|---|---|
| LAN laboratori | `192.168.X.0/24` | Hipervisor, control i VM |

> Les IP d'aquesta documentació són d'exemple. L'adreçament real no es publica.

## Flux de treball

```
Canvi al repositori ──► GitHub Actions (lint) ──► Ansible des de la màquina de control ──► VM a Proxmox
                                                                │
                                                                └──► Còpies de seguretat ──► màquina de control
```

## Limitacions conegudes

- **Punt únic de fallada:** un sol hipervisor, sense clúster ni alta disponibilitat.
- **Còpies de seguretat al mateix lloc físic:** cal afegir una còpia externa (regla 3-2-1). Està al [ROADMAP](../ROADMAP.md).
