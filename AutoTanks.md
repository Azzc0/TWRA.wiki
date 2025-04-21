# Auto Tanks
This feature updates oRA2 tank tables with the tanks for the current section. It is designed to work with the oRA2 addon, which provides a framework for managing raid groups and assignments. The feature automatically detects the tanks assigned in the current section and updates the oRA2 tank table accordingly.

It finds tanks in the tank columns starting with the first, adding tanks in there and then proceeds to consecutive columns.

From this example we'd update our tank table with the following:

#### Example section
|icon|target|tank|tank|healer|
|:--:|:----:|:--:|:--:|:-----:|
|Skull|Anub'rekhan|Azzco|Recin|Kaydaawg|
|Cross|Crypt Fiend|Dhl||Pooras|
|Square|Crypt Fiend|Lenato||Ambulans|

##### oRA2 Tank table
1. Azzco
2. Dhl
3. Lenato
4. Recin