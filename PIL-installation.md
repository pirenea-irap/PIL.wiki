PIL is for PIRENEA LabView Software or PILotage of PIRENEA.
## Installation
### Prerequisites
* LabVIEW 18.0 (Spring 2018) 32 bits or later.
* LabVIEW Modules and Drivers to install:

![LabVIEW modules](images/PIL1.png)

### Additional libraries
* GXML for XML files, more convenient than LabVIEW XML package
1. Use JKI ==> "VI Package Manager" to find the package
1. Select NI GXML 1.4.2.8
### Setup .ini files
Add this parameter to the LabVIEW.ini located in installation directory:
* `useLocaleDecimalPt=False`

