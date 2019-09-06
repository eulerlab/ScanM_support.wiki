## "Igor has stopped working ..."

Sometimes ScanM starts completely normal and successfully connects all devices (see green indicators in the image below), but then crashes after loading all scan configurations with the following message:

![](https://github.com/eulerlab/ScanM_support/blob/master/pics/Screen-2019-09-06_09-53-35.jpg)

### Issue: 

_That all indicators are green means that here not the NI cards are causing the trouble but that the Igor code crashed. A likely reason is that ScanM was not able to write a valid `.ini` file into the `...\ScanM_Settings` folder. When it tries to load the damaged file, it crashes._

### Solution: 
