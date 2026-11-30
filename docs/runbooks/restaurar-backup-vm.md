# Runbook: restaurar una VM des d'una còpia de seguretat

**Objectiu:** recuperar una VM a partir d'una còpia vzdump.
**Quan s'utilitza:** VM corrupta, error de configuració greu o prova periòdica de restauració.

> Una còpia de seguretat que no s'ha restaurat mai no és una còpia de seguretat verificada. Aquest procediment s'ha de provar periòdicament.

## Passos

### 1. Localitzar la còpia
```bash
# Des del host Proxmox, llistar les còpies de l'emmagatzematge de backup
pvesm list <nom-emmagatzematge> --content backup
```

### 2. Restaurar amb un VMID nou (prova sense tocar l'original)
```bash
qmrestore <ruta-al-fitxer-vzdump> <VMID-NOU> --storage local-lvm
```

### 3. Evitar conflictes de xarxa
Abans d'arrencar-la, desconnectar la interfície de xarxa o canviar-li la IP perquè no xoqui amb l'original:
```bash
qm set <VMID-NOU> --net0 virtio,bridge=vmbr0,link_down=1
```

### 4. Arrencar i validar
```bash
qm start <VMID-NOU>
```

## Verificació
- [ ] La VM arrenca correctament
- [ ] Els serveis i les dades són els esperats
- [ ] Anotar la data de la prova i el temps de restauració

## Neteja (si era una prova)
```bash
qm stop <VMID-NOU> && qm destroy <VMID-NOU>
```
