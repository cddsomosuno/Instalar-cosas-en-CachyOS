# Instalar-cosas-en-CachyOS
Comandos para instalar Reaper, OBS, FreeShow, etc en CachyOS


····· FreeShow ·····
https://freeshow.app/downloads
El de AppImage

Instalar Octopi
Entrar en CachyOS Hello
Aplicaciones/Ajustes
CachyOSPackageInstaller
Pestaña de Repo
Buscar Octopi

En consola
sudo pacman -S --needed base-devel git
git clone https://aur.archlinux.org/freeshow-bin.git
cd freeshow-bin
makepkg -si
