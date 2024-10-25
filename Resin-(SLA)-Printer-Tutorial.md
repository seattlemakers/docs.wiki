
![unnamed](https://github.com/user-attachments/assets/74728bc7-6705-4ddc-bad2-a1f4267e974e)

Resin printers, or SLA (stereolithography) printers, are a type of 3D printer that uses UV light to solidify a liquid resin into a solid model. Because they use light, resin printers can have much higher precision than FDM or filament-based printers. Resin printers are ideal for miniatures, keycaps, and other small, high-detail parts.

The typical precision of our Elegoo Mars 3 is 0.1mm to 0.05mm in the Z direction and 0.035mm (35um) in the X and Y directions. Some resins suffer from shrinkage so their accuracy may not be as high as FDM printers.

This tutorial assumes a basic familiarity with PrusaSlicer and FDM printers.

### Important: The resin printer setup at Seattle Makers is not yet ready for member use. Resin printers require unique safety precautions and they will require a certification and PPE to operate. If you absolutely NEED to print something RIGHT NOW, ask Sam K. for guided use.

********
## Installing software

We will use PrusaSlicer to slice the 3D files, and another software called UVTools to export them to the printer.

[Install PrusaSlicer](https://help.prusa3d.com/article/install-prusaslicer_1903)

[Install UVTools](https://github.com/sn4k3/UVtools?tab=readme-ov-file#to-auto-install-on-windows-package-manager) (copy winget command into terminal)


### Install printer profiles

Now we'll install the printer we are using into PrusaSlicer.

Open PrusaSlicer and install the Prusa SL1 printer in the config menu.

Close PrusaSlicer and open UVTools.

Go to Help -> Install profiles into PrusaSlicer.

Select all print profiles. Select "Elegoo Mars 3" under Printer Profiles. Install the profiles.

![image](https://github.com/user-attachments/assets/0bbc3efc-7cad-487d-b181-05d63d41497c)

## Slicing procedure

Re-launch PrusaSlicer.

In the top-right corner, make sure "expert mode" is selected. Change the printer to "Elegoo Mars 3."

![image](https://github.com/user-attachments/assets/1260e043-4d03-4e04-b504-afa76f96ec63)

### Resin profile

Before we open a file, we need to adjust some settings.

Select "Materials." Change "Exposure time" to 3 seconds and "Initial exposure time" to 10 seconds. Different types of resin may require different exposure times; seek the manufacturer's recommendations.

![image](https://github.com/user-attachments/assets/17e1e171-b339-4208-a5bc-c68966f75b04)

Select "Material printing profile." In both columns, set "Delay before exposure" to 0.5 seconds. Set "Tower hop height" to 5mm. Turn off "tilt".

![image](https://github.com/user-attachments/assets/4a399047-3b74-474a-9581-140bd4a9471b)

### Slice model

Models in this tutorial are from ["Kitsune Collection"](https://www.printables.com/model/14761-kitsune-collection) by MZ4250 on Printables.com.

Save the file - sometimes PrusaSlicer can crash on import, and we don't want to lose any settings changes.

Return to the "Platter" and drag and drop your model file into the PrusaSlicer window. PrusaSlicer supports importing these file types: [3MF, STL, STEP, OBJ, AMF](https://help.prusa3d.com/article/supported-file-formats_1772)

![image](https://github.com/user-attachments/assets/c7a59b82-2b97-4d13-a3b5-5562d2ae4a56)

Adjust the model's size to taste.

Rotate the model so there are no flat surfaces parallel to the buildplate. Resin printers don't like having to pull up a bunch of new material at once; the surface will be warped and the print may fail. Layer lines will be more visible as the printer has less resolution in the Z direction, but it's a tradeoff.

![image](https://github.com/user-attachments/assets/0b83fde4-7a23-470f-8745-3c68e9904ef7)

Make sure you have supports enabled everywhere and the pad below the object.

![image](https://github.com/user-attachments/assets/771a2514-a2b6-4bbe-9c96-07c9c9f40e66)

Save the file before you slice.

When you are ready, click "Slice now." It may take several minutes, depending on your computer.

PrusaSlicer will automatically generate supports where needed. It might not seem like some of them are necessary, but they are much easier to remove than filament supports, so it's better to have too many than too few.

If it looks good and doesn't throw an error, click "Export" and select a file location.

PrusaSlicer will give a time estimate, but it's rarely correct.

![image](https://github.com/user-attachments/assets/8bca2686-9254-4d8f-950c-8a5524009b20)

### Convert file

PrusaSlicer will export a .SL1 file, which the printer can't read. We need to open it in UVTools to convert it to a format the printer can read.

Open UVTools and open the .SL1 file.

The supports won't show up in the viewport, this is normal.

![image](https://github.com/user-attachments/assets/00812050-1486-4378-a60a-955b52f84bb2)

Convert the file to "Chitubox CTB (Encrypted)."

![image](https://github.com/user-attachments/assets/f530636b-bc79-47e4-8f40-82cdcc3b1067)

Save the .CTB file to the printer's USB drive.

PrusaSlicer's time estimate is often very inaccurate - often the real time is double or triple what it says. UVTools will give a more accurate estimate but add an hour at least for safety, and don't forget post-processing.

## Printing procedure

### Safety gear on!

Be sure to wear **nitrile gloves**, **safety glasses**, and an [**organic vapor respirator**](https://www.homedepot.com/p/3M-P100-Household-Respirator-65021HA1-C/202080143?source=shoppingads&locale=en-US) whenever handling liquid resin or uncured parts or trash.

Open the fume hood and turn on the evacuation fan (on the right side). Remove the lid of the printer.

**If the printer's basin is empty:**

Remove the lid of the printer.

Use the touchscreen to raise the build platform halfway up the tower, so it's easily accessible.

Wipe down the bottom and sides of the basin with KimWipes and isopropanol (IPA). Ensure there are no pieces of solid resin on the film.

Remove the magnetic buildplate and clean both sides with KimWipes and IPA. Clean the build platform as well.

Replace the magnetic buildplate on the print platform (orientation doesn't matter) and align it.

**Important:** Ensure the basin screws are tight.

![image](https://github.com/user-attachments/assets/255f419a-c969-48e0-8289-b85757263bd3)

Shake the resin bottle thoroughly. Check the expiration date and ensure that it is at room temperature or warmer.

Open the bottle and pour resin into the basin almost up to the fill line. It's OK to have too much resin for your print, but it's not OK to not have enough or to go above the fill line.

![unnamed-1](https://github.com/user-attachments/assets/fb05060a-a44d-4422-b545-61caebe47194)

Put the lid back on the printer and ensure it is aligned and in place.

![unnamed](https://github.com/user-attachments/assets/bb240be3-f8dc-4afc-985c-1b427355a771)

Insert the USB drive and tap "Print." Find the file you want to print, and press the red start button.

Close the fume hood and wait for the print to finish!

## Post-Processing

### Safety gear on!

Be sure to wear **nitrile gloves**, **safety glasses**, and an [**organic vapor respirator**](https://www.homedepot.com/p/3M-P100-Household-Respirator-65021HA1-C/202080143?source=shoppingads&locale=en-US) whenever handling liquid resin, uncured parts, or trash.

Resin prints need to be washed and cured for a few minutes after printing.
