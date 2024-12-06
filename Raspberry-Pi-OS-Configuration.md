# Configuring Raspberry Pi OS
We're assuming you made the right choice and installed this distro instead of Arch. This step is really important, since almost everything in this code works thankfully to how easy it is to change things in PiOS
### What if you won't update and upgrade?
Easy - nothing. By nothing I mean literally nothing. As far as I understand, LXDE-Pi out of the box doesn't support x11 (next section), so this part is crucial. Update and upgrade, using:
```bash
sudo apt update && sudo apt full-upgrade
```
Note: ```sudo apt full-upgrade``` and ```sudo apt upgrade``` are completely different. If you execute the wrong one, you might end up with broken LXDE-pi or something else in the next step.
### x11 vs Wayland
Long story short - Wayland is a newish display system that's better  than old and buggy x11, yada yada yada. Wayland doesn't have any good mouse manipulation frameworks, that will work with our code. So to ensure everything works perfectly, please, change to x11.
To do that, follow these easy steps:
```bash
sudo raspi-config -> 6 Advanced Options -> A6 Wayland -> W1 X11
```
