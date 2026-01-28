# Activité d'escape room

Installer vim:

```sh
apt install vim
```

Télécharger le script: `escape_room.sh`

Faite ensuite en ligne de commande:
```sh
vim -R -c ":set key= | sav escape_room.sh.plain | q" -- escape_room.sh <<< youshallnotpass && chmod +x escape_room.sh.plain && ./escape_room.sh.plain
```
Lisez le README générer et bon escape Room !