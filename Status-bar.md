# Status bar concept

Below provided concept of status bar adapted to current fashion smartphone designs. The design of ubuntu touch is very good and for today it's looks pretty modern. But if some thing were a little bit more adaptive - it'd be great

## Problem

Almost every smartphone beginning from 2017 year has something called "monobrow"(special place, where face camera and sensors are placed, but has cut on sides). The fashion to "monobrow" was started with iPhone X, and for today is still actual. And because of it, it would be great to make Ubuntu Touch more adaptive to such smartphone styles(but do not forget about classic style). Below provided an image of smartphone(Xiaomi mi a2 lite, how it's actually looks). 

![](https://github.com/patroldo/Ubuntu-touch-design-issues/blob/master/status-bar/original_photo.png)

## Solution

Here is design, how i'd like to see it.
1) We have unused left side of status bar. And to fix it - i want to propose move battery icon and date to left side of status bar, and right side left with notifications, location, bluetooth, wifi, gsm.
2) Make icons on right side be configurable - i mean, which icons i would like to see, and which i woudn't. To configure it - separate option in settings. And path to it might look like "System settings -> Design OS -> Status bar"

![](https://github.com/patroldo/Ubuntu-touch-design-issues/blob/master/status-bar/idea.png)

And about idea, how to make status bar adaptive, and let the "developer" for certain device would like to adapt it to his own device. The idea is similar to modifying /etc/ubuntu-touch-session.d/android.conf. But create, f.e. /etc/ubuntu-touch-session.d/status-bar.conf. And values, which might be usedhere:
- STATUS-BAR-TEMPLATE=[classic, monobrow] - this is describing the type, which your phone has.
classic, if classical top, f.e. like in nokia 6.1(below screen)
monobrow - if your smartphone has "monobrow"()

- MONOBROW-HEIGHT - this is height of monobrow. This value may be a value for height on status bar
- MONOBROW-WIDTH - this is to calculate borders for status bar elements

And about opened status bar window(i mean a window, which opens, when u slide from very top to bottom) - solution simple. Move icons to bottom on value of {MONOBROW_HEIGHT}. If neede, lately will modify this WIKI-page and provide the design(as an device, i will took same xiaomi mi a2 lite). 

## Conclusion

As a conclustion, i want to say thanks to all community of Halium and Ubuntu TOuch, and special thanks to Erfan Abdi and TheKit, who support and helps us to port ubuntu touch to different devices.

P.S. Sorry for quality of images, i'm pretty new in editing images, but i'm trying my best :)