## EndeavorOS
- Find an ISO file on [https://endeavouros.com](https://endeavouros.com).
- Flash the ISO file onto a USB with [BalenaEtcher](https://etcher.balena.io).
- Configure the boot order of the target machine to boot to the USB first.
- Enter the EndeavorOS installation environment, making sure to select the GNOME desktop environment.
<br>
<br>

## Installation Methods
- Most packages can be installed via pacman with ```sudo pacman -S [package_name]```
- Yay can be used to download from the Arch User Respository (AUR) with ```yay -S [package_name]```. From here you'll also have the option to cleanbuild the files.
- Git repositories can be downloaded with ```git clone [git_url]``` and then converted into a manageable package with ```makepkg -si``` after entering the repository.
- Packages can also be downloaded as RPM files and then - with a custom [PKGBUILD.sh](https://www.baeldung.com/linux/install-rpm-arch-based-distros) - be manageable with the makepkg command.
<br>
<br>

## ly
- Download the package via pacman.
- Enter ```systemctl disable gdm``` to disable GNOME's default login manager.
- Enter ```systemctl enable ly@tty2.service``` to enable ly as the new manager.