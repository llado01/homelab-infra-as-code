# Política base de firewall per a una pime

Model genèric per a una empresa petita (5–20 usuaris) sense serveis publicats a Internet. **No és la configuració de cap client real.**

## Principis
1. **Res exposat a Internet** – cap port obert d'entrada.
2. **Gestió local** – administració només des de la LAN; desactivada la gestió remota i la dependència del núvol del fabricant.
3. **Protecció raonable, no restrictiva** – en una pime, la seguretat ha de protegir sense frenar la feina.
4. **Tot documentat** – cada opció activada té el seu *què* i el seu *perquè*.

## Regles

| # | Direcció | Origen | Destí | Servei | Acció | Motiu |
|---|---|---|---|---|---|---|
| 1 | WAN → LAN | Qualsevol | Qualsevol | Qualsevol | ❌ Denegar | No hi ha serveis publicats |
| 2 | WAN → Router | Qualsevol | Router | Gestió (HTTP/HTTPS/SSH) | ❌ Denegar | Evitar l'administració des d'Internet |
| 3 | LAN → WAN | LAN | Qualsevol | Qualsevol | ✅ Permetre | Navegació i serveis al núvol |
| 4 | LAN → Router | Equip d'admin | Router | HTTPS | ✅ Permetre | Gestió només des d'un equip concret |

## Opcions del router

| Opció | Estat | Motiu |
|---|---|---|
| Gestió remota (WAN) | ❌ Desactivada | Superfície d'atac innecessària |
| Gestió al núvol del fabricant | ❌ Desactivada | Control local; sense dependència externa |
| UPnP | ❌ Desactivat | Evita que els equips obrin ports sols |
| Redirecció de ports | ❌ Cap | No hi ha serveis publicats |
| Resposta al ping des de WAN | ❌ Desactivada | Reduir visibilitat |
| Protecció DoS / SPI | ✅ Activada | Protecció bàsica sense impacte |
| Firmware | ✅ Actualitzat | Correccions de seguretat |
| Contrasenya d'administració | ✅ Canviada i robusta | Mai la de fàbrica |

## Verificació
- [ ] Escaneig de ports des de fora: cap port obert
- [ ] La gestió no és accessible des de la WAN
- [ ] Els usuaris naveguen amb normalitat
- [ ] Còpia de la configuració desada fora del router
