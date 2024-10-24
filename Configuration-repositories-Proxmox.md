Cette manipulation est nécessaire afin de garantir le bon fonctionnement du serveur Proxmox durant l'élaboration des laboratoires.    

1. Supprimez le contenu de "/etc/apt/sources.list.d/*" (`rm -r /etc/apt/sources.list.d/*`)

2. Remplacez le contenu du fichier /etc/apt/sources.list (`nano /etc/apt/sources.list`) : 

```
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
# Proxmox VE pve-no-subscription repository provided by proxmox.com,
# NOT recommended for production use
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
# security updates
deb http://security.debian.org/debian-security bookworm-security main contrib
```

3. Sauvegarder et quitter le mode d'édition (Ctrl+O > Ctrl+X)