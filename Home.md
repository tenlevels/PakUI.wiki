Welcome to the PakUI wiki!

## Installation

To get started with PakUI:

1. **Prepare Your SD Card:**  
   Format a fresh SD card to FAT32 with MBR (Master Boot Record) partition scheme.

**PakUI requires that you use a freshly formatted card and FAT32 only.**

2. **Extract & Install:**  
Unzip the entire release package—**do not unzip individual folders inside**. Make sure that all folders and hidden files are preserved. The release includes both MinUI and TrimUI_EX (NOTE: this changes your device and upgrades some internal files needed. A fresh format card is required and ALL files in the release for this reason) along with everything you need for a complete installation. Copy all the files and folders directly onto your formatted SD card. Paks are not compatible with other MinUI variations/forks and the full package needs to stay together for everything to work.

- **Your SD card should look like this**
  
   ![PakUI_install_files](https://github.com/user-attachments/assets/307a4bef-f774-49c3-b3e9-171e175d4359)


4. **Add Your Own Files:**  
   Once the file transfer to your SD card is complete, simply add your games and BIOS files to the appropriate folders.

5. **Boot Up:**  
   Insert the SD card into your TrimUI Brick or TrimUI Smart Pro, then power on your device and let the magic happen!

It's that simple—enjoy and happy gaming!

## Updating to a new Release

**Option 1: Fresh Install (Recommended)**
* Format a fresh SD card to FAT32
* Extract the entire PakUI v1.2 package to your card
* Follow the standard installation instructions

**Option 2: Keep Your Files**
* Back up your SD card
* You can keep your Roms, Bios, Saves, and userdata folders
* **Important:** BitPal is updated and located in the Roms folder - allow these files to be overwritten (Windows) or merged (Mac) when prompted
* **Warning for Emulator Sort users:** If you've used Emulator Sort or renamed your ROM folders, you'll need to rename the new version of BitPal's folders to match your custom folder structure
* Extract the PakUI v1.2 package and replace all other files

## Did you dabble with other CFW before?

Before installing PakUI please **flash stock firmware first to save you from possible headaches**.

You have to flash this [SD Recovery](https://github.com/trimui/firmware_brick/releases/download/v1.0.6-20241215/sd_recovery_BRICK_tg3040_v1.0.6_20241215.zip) to an SD card using Rufus, dd, Balena Etcher or whatever is convenient (it will erase everything on the card so backup first), stick it in your device, turn it on and wait for the process to end.
 
When it is finished your Brick will be powered off. Take the SD card out, format it to a large FAT32 partition (again using Rufus or whatever you're comfortable) and follow the proper PakUI instructions below. 

This will ensure you're not carrying anything from Trimui_ex, NextUI, spruceOS, Crossmix, etc, to the new installation and avoid weird issues with busybox, WiFi, sound, LEDs etc.
