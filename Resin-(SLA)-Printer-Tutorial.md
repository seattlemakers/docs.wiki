Resin printers, or SLA (stereolithography) printers, are a type of 3D printer that uses UV light to solidify a liquid resin into a solid model. Because they use light, resin printers can have much higher precision than FDM or filament-based printers. Resin printers are ideal for miniatures, keycaps, and other small, high-detail parts.

### Important: **The resin printer setup at Seattle Makers is not yet ready for member use.** Resin printers require unique safety precautions and they will require a certification and PPE to operate. If you absolutely NEED to print something RIGHT NOW, ask Sam K. for guided use.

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

### Set up model


![image](https://github.com/user-attachments/assets/d0c2b4a8-39e3-4906-b7f9-cc05f2ed274b)

