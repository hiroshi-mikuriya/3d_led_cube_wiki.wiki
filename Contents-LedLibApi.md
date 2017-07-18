# LedLib

## Introduction

LedLib controls lighting of 3D LED CUBE and show GUI simulator.

## Environment

### File Name

|OS|File|
|:--|:--|
|Windows 32bit|ledLib32.dll|
|Windows 64bit|ledLib64.dll|
|MacOS|libledLib.dylib|
|Linux|-|

### Build

|OS|OpenCV2|Boost|
|:--|:--|:--|
|Windows|○|○|
|MacOS|○|○|
|Linux|○|○|

### Link

|OS|OpenCV2|Boost|
|:--|:--|:--|
|Windows|-|-|
|MacOS|○|-|
|Linux|?|?|

## API

LedLib has following APIs.  

- Standard
    - SetUrl
    - SetLed
    - Clear
    - Show
    - Wait
- Additional
    - SetChar
    - ShowMotioningText1
    - ShowFirework

Descriptions of the APIs(doxygen format)  
https://github.com/hiroshi-mikuriya/3d_led_cube/blob/master/lib/src/led.h