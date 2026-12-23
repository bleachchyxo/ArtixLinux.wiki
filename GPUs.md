Install gpu drivers

    sudo pacman -S nvidia-open-dkms linux-headers dkms base-devel

or

    sudo pacman -S nvidia-580xx-dkms linux-headers dkms base-devel

reboot

    lspci -k -d ::03xx


temporarly setup 

    sudo pacman -S linux-headers nvidia-580xx-dkms nvidia-580xx-utils nvidia-580xx-settings