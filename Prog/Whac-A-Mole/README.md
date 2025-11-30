# Whac-A-Mole [50 pts]

**Category:** Prog
**Solves:** 230

## Description
>The Whac-A-Mole game is fairly simple. But knowing how many moles there is a clear plus. Can you count them for me?<br><br>TCP: `nc prog.heroctf.fr 8000`<br><br>**Note to begginers #1**:*Croping a mole model out, and using an exact pixel comparison is often not the best way to approach this problem. This is mainly due to different softwares blending pixels together when pasting an image on an other. In the current case, the background image and the moles have pretty different main colors. You could use this to create [a mask](https://medium.com/@sunil.veera/exploring-color-manipulation-in-images-with-opencv-masking-vs-custom-color-selection-803d9742969c). The opencv function `connectedComponentsWithStats` can count elements, when provided with a mask.*<br><br>**Note to begginers #2**: *An AI model would find a working solution very easily. I would however advise to try and work out a solution yourself if speed is not of the essence for you.* <br><br>**Note to begginers #3**: *Please find attached a template that will help you handle the interactions with the challenge.*<br><br>Format: **`^Hero{\\S+}$`**<br>Author: **Log_s**

**Hint**
* -

## Solution

### Flag

