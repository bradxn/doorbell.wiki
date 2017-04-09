Install the full Jessie, not the lite version!

Enable SSH:
```
sudo rapi-config
```
Use the startup options screen.

Flip the screen:
```
sudo nano /boot/config.txt
```
Add this to the end of the file:
```
lcd_rotate=2
```

Update everything:
```
sudo apt-get update
sudo apt-get upgrade -y
```

