Welcome to the PakUI wiki!

Before installing **flash stock firmware first to save you from possible headaches**.

The process is very simple, you have to flash this [SD Recovery](https://github.com/trimui/firmware_brick/releases/download/v1.0.6-20241215/sd_recovery_BRICK_tg3040_v1.0.6_20241215.zip) to an sd cardusing Rufus, dd, balena etcher or whatever is convenient (it will erase everything on the card so backup first), stick it in your device, turn it on and wait for the process to end. 
When it does your brick will be turned off. Take the sd card out, format it to a big FAT32 partition (again using Rufus or whatever you're confortable) and follow the proper PakUI instructions to copy everything over. 
This will ensure you're not carrying anything from trimui_ex, crossmix, etc etc, to the new instalation and avoid weird issues with busybox, wifi, sound, etc
