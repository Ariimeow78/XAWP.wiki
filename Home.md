# Welcome to the XAWP wiki!
This wiki will be updated to it's stabe point soonTM.

Meanwhile, here is how to use the "stable" XAWP:

To compile use `make`, to install use `make install` as root and to use XAWP, append to the command the absolute directory + wildcard(\*) eg: `/home/foo/aniwall/*`.
<br>It won't work with pictures that are not in order, so always be sure all the frames have all the digits. You won't have to correct the frame generation numbering scheme after auto-ImageMagick generator will be integrated.
<br>Example:
```
pic001.png  pic002.png  pic003.png ...
pic010.png  pic011.png  pic012.png ...
    .           .           .
    .           .           .
    .           .           .
pic100.png  pic101.png  pic100.png ...
```
<br>Also make sure there isn't any other file in that directory.
