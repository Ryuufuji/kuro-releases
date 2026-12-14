# Kuro OS — images

Images live de Kuro OS. Chaque image est un fichier ISO de 1,4 Go.

## Télécharger

- 1.3.0 : `kuro-os-1.3.0-x86_64.iso`
  SHA-256 : `6026f50187a27e21ce0596d677330046859ffebf65ff329db2328afc1edc1d55`

## Écrire la clé USB

```bash
lsblk
sudo ./tools/kuro-usb.sh /dev/sdX
```

Au démarrage, choisis « Kuro OS - persistant » pour garder le compte et les fichiers.

Secure Boot doit être désactivé : l'image n'est pas signée.

## Site

https://kuro-os-y49w83.freebuff.site
