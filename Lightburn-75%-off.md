> [!WARNING]
> This is a conversion from <https://seattlemakers.org/wiki/lightburn-75-off/>. Contents are pending review.

## Download
### Free-trial option
Download the free 30-day trial of Lightburn software for use on the laser cutters [here](https://lightburnsoftware.com/pages/trial-version-try-before-you-buy).  This is a great option for the remote certifications.

### Full license option
Purchase the Lightburn software license [here](https://lightburnsoftware.com/products/lightburn-pro).  *Note: Seattle Makers monthly members get a discounted rate: use the discount code sent in your certification receipt email to pay only $50 (plus tax) instead of $200.  If you are a member certified on the lasers and don’t have the code, send us an email (contact@seattlemakers.org) and we’ll send it to you.*

## Setup after download and installation:
When prompted, enter the following settings to enter our laser’s specification:
 1. Select “create manually”
 2. Select “Ruida”
 3. Click next
 4. Select “Serial / USB”
 5. Give your laser a clever name – this won’t impact setup
 6. Dimensions: X = 900mm, Y = 600mm
 7. Click next
 8. Select origin to be in the rear right
 9. Click next
10. Click finish

To find these settings manually, click on “Window” > “laser” > select the “devices” button:
1. Select “create manually”
 2. Select “Ruida”
 3. Click next
 4. Select “Serial / USB”
 5. Give your laser a clever name – this won’t impact setup
 6. Dimensions: X = 900mm, Y = 600mm
 7. Click next
 8. Select origin to be in the rear right
 9. Click next
10. Click finish

## Setup on Linux 

Lightburn ended native Linux support after v1.7. [Winboat](https://github.com/TibixDev/winboat) provides an easy way of running recent versions in Linux using a Windows VM. In the Winboat setup wizard, select "Windows 10 Pro" as the base (Windows 11 also works, but it consumes more resources). After installation, go to "Apps" and select "Windows Desktop" to open a remote desktop window, where you can run the Lightburn installer. Tested with Lightburn v2.1.03 on NixOS.