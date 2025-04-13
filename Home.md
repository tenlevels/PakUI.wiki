Welcome to the PakUI wiki!

# PakUI Installation Guide

## Who Should Read Which Section

### First-Time Users
- You have never installed PakUI before
- You need to follow the **First-Time Installation** section
- You **MUST** place the firmware file on the root of your SD card
- You **MUST** use the special button combination (Volume Down + Power)

### Existing Users
- You have successfully installed PakUI before
- Skip to the **Updating Existing Installation** section
- You do **NOT** need the firmware file
- You do **NOT** need the special button combination

## First-Time Installation

### Prerequisites
- SD card freshly formatted to FAT32
- PakUI release package downloaded from GitHub

### Step 1: Prepare Your SD Card
- Format your SD card to FAT32 (fresh format is required)
- Extract the **entire** PakUI release package to your SD card
- **IMPORTANT**: 
  - Ensure all files including hidden folders from the PakUI release are copied
  - Your SD card should contain ONLY the PakUI release files and the firmware file
  - Do not add any other files or folders before completing the installation

![PakUI_install_files](https://github.com/user-attachments/assets/984784e4-b5f2-4a50-bf09-8519d0706383)

### Step 2: Add Firmware File (REQUIRED FOR FIRST-TIME INSTALLATION)
- ⚠️ **THIS STEP IS MANDATORY FOR FIRST-TIME USERS**
- Locate the Firmware folder in the release package
- For **TrimUI Brick**: Copy `trimui_tg3040.awimg` from the Brick folder to the **root** of your SD card
- For **TrimUI Smart Pro**: Copy `trimui_tg5040.awimg` from the Smart Pro folder to the **root** of your SD card
- If this file is not on the root of your SD card, first-time installation WILL FAIL

### Step 3: Install to Your Device (FIRST-TIME INSTALLATION PROCEDURE)
- ⚠️ **THIS SPECIAL BUTTON SEQUENCE IS ONLY FOR FIRST-TIME INSTALLATION**
- Insert the SD card into your TrimUI device
- Press and hold the **Volume Down** button
- While holding Volume Down, press and hold the **Power** button
- Continue holding **both** buttons until you see the green status bar
- Release both buttons once you see the green status bar
- Wait for the installation to complete (approximately 5-10 minutes)
- **Important**: Do not interrupt the installation process
- Be patient during installation - interrupting can damage your device
  
This special button sequence is required to install the firmware onto your device and prepare the environment for TrimUI_EX and PakUI. Without this process and the firmware file, first-time installation cannot succeed.

### What Happens During Installation
The installation process will:
- Flash your device firmware
- Install TrimUI_EX files
- Install MinUI and PakUI

## Updating Existing Installation

If you've successfully installed PakUI before:

- You do **NOT** need to add the firmware file to your SD card
- You do **NOT** need to use the special Volume Down + Power button sequence
- Simply follow the standard update instructions in the release notes
- Your device already has the necessary firmware installed from your previous installation

For specific update procedures, please refer to the detailed update instructions included in the release notes.

## Troubleshooting

### Common Issues for First-Time Installation

**Screen Flashing Between Installing and Stock Firmware**
- Format your SD card to FAT32 again (completely fresh format)
- Ensure the firmware file is correctly placed on the root of your SD card
- Make sure your SD card contains ONLY the PakUI release files and the firmware file
- Check that all hidden folders were properly copied
- Restart the installation process

**Installation Taking Longer Than 20 Minutes**
- This may indicate an issue with the installation
- Try the process again with a freshly formatted SD card

**Failed Installation or Device Not Turning On**

If your device doesn't turn on or installation repeatedly fails, use the recovery process:

1. Download the recovery image from GitHub:
   - For TrimUI Brick: https://github.com/trimui/firmware_brick
   - For TrimUI Smart Pro: https://github.com/trimui/firmware_smartpro

2. Flash the recovery image to an SD card using Rufus or similar software
   - Make sure to use the correct recovery image for your device model
   - The recovery image may not be in the most recent release, so check all releases and assets

3. Insert the SD card into your device and hold the power button until you see the status bar

4. Release the button and let the recovery process complete
   - **Note**: The device will NOT boot after recovery is complete

5. After recovery, perform a fresh installation again with the firmware file on the root of your SD card
