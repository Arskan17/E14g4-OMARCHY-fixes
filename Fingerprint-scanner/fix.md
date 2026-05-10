E14 gen4 fp scanner is proprietary, so the driver doesn't come bundled with Omarchy.

This method works for the `Goodix` version of the fp scanner, commonly found on ryzen versions of the laptop.  
Check the actual model by running `lsusb`. It should give back something like:
```bash
...

Bus 003 Device 002: ID 27c6:550a Shenzhen Goodix Technology Co.,Ltd. FingerPrint

Bus 003 Device 003: ID 0bda:4853 Realtek Semiconductor Corp. Bluetooth Radio

...
```

- Checkout the correct driver
```bash
pacman -Qi libfprint-2-tod1-goodix
```

- Clean dependency clash. The current fprintd throws errors when installing `libfprint-2-tod1-goodix`.
```bash
sudo pacman -Rs fprintd libfprint
```

- Now install packages
```bash
yay -S libfprint-tod fprintd libfprint-2-tod1-goodix
```

- Load the new driver
```bash
sudo systemctl daemon-reload
sudo systemctl restart fprintd
```

- Check if the device is alive
```bash
fprintd-list $USER
```

Now try registering a finger throught the Omarchy menu.