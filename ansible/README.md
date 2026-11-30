# Ansible

## Rols

| Rol | Estat | Què fa |
|---|---|---|
| `hardening_debian` | ⏳ | SSH només per clau, sense login de root, usuari d'admin amb sudo, actualitzacions automàtiques de seguretat, fail2ban, permisos correctes |
| `docker` | ⏳ | Instal·la Docker des del repositori oficial i afegeix l'usuari al grup |
| `apache` | ⏳ | Instal·la Apache i desplega un virtual host d'exemple |
| `backup` | ⏳ | Comprova i fa la rotació de les còpies de seguretat |

## Ús
```bash
cp inventory/hosts.example.yml inventory/hosts.yml
ansible all -i inventory/hosts.yml -m ping
ansible-playbook -i inventory/hosts.yml site.yml --ask-vault-pass
```

## Convencions
- Tots els rols han de ser **idempotents**.
- Variables per defecte a `defaults/main.yml`; secrets a `group_vars/all/vault.yml` (xifrat).
- Cada rol té el seu `README.md` amb variables i exemple d'ús.
