# Runbook: crear una VM des d'una plantilla a Proxmox

**Objectiu:** tenir una VM Debian nova, accessible per SSH amb clau, en pocs minuts.
**Requisits:** plantilla Debian amb cloud-init creada a Proxmox (ID d'exemple: `9000`).

## Passos

### 1. Clonar la plantilla
```bash
# Clon complet (independent de la plantilla)
qm clone 9000 <VMID> --name <nom-vm> --full
```

### 2. Ajustar recursos
```bash
qm set <VMID> --cores 2 --memory 2048
```

### 3. Configurar cloud-init
```bash
qm set <VMID> --ciuser admin \
  --sshkeys ~/.ssh/id_ed25519.pub \
  --ipconfig0 ip=192.168.X.Y/24,gw=192.168.X.1
```

### 4. Arrencar i comprovar
```bash
qm start <VMID>
ssh admin@192.168.X.Y
```

### 5. Afegir-la a l'inventari d'Ansible i aplicar l'enduriment
```bash
ansible-playbook -i inventory/hosts.yml site.yml --limit <nom-vm> --tags hardening
```

## Verificació
- [ ] La VM arrenca i respon al ping
- [ ] L'accés SSH funciona amb clau i **no** amb contrasenya
- [ ] El playbook d'enduriment acaba sense errors

## Marxa enrere
```bash
qm stop <VMID> && qm destroy <VMID>
```
