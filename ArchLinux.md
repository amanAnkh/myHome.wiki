# ArchLinux :

## Installation

Documentation:
[ [https://wiki.archlinux.org/index.php/Installation_guide](https://wiki.archlinux.org/index.php/Installation_guide) ]


### Introduction
Plusieurs point sur cette installation.

J utiliserai MBR comme table de partition.\
Pour le moment un mono boot, chiffrer avec luks et LVM sur LUKS.\
Le system et le clavier seront entirement en en_US.
Je vais essayer au maximum de documenter et expliquer les diferents intervenants et pourquoi je l'es est choisit.

## Steps

1. Telecharger l'image [archlinux](https://www.archlinux.org/) et la copier sur votre clef usb favorite.
   Il faut toujours verify la signature de l image ([surtout si vous la telecharger depuis un mirroir http   ...](http://www2.cs.arizona.edu/stork/packagemanagersecurity/attacks-on-package-managers.html#explanation))
   \(En construction ...)\
Pour trouver le nom de votre cle utilise `lsblk`\
`# dd bs=4M if=/path/to/archlinux.iso of=/dev/sdx status=progress && sync`\
>detail : 
( [man dd](https://jlk.fjfi.cvut.cz/arch/manpages/man/dd.1#DESCRIPTION) )

2. Evidament il faut passer sont Boot mode en "Legacy" dans votre BIOS et booter la clef.

3. Connectection a Internet.\
Vous venez de booter sur votre clef Arch l une des premiers chose a faire est de vous connecter au monde des internet.
Soit vous vous connecter en ethernet, sinon vous pouvez utiliser `wifi-menu`\
Tester votre connexion a l'aide de ping !\
`# ping 8.8.8.8` ou `# ping www.archlinux.org`

4. Mettre à jour l'horloge du système\
`# timedatectl set-ntp true`
