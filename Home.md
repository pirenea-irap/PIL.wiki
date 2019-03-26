PIL is for PIRENEA LabView Software or PILotage of PIRENEA.
## Installation
### Prerequisites
* LabVIEW 18.0 (Spring) 32 bits or later.
* LabVIEW Modules and Drivers to install:

![test](images/PIL1.png) <!-- .element height="100%" width="100%" -->

### Additional libraries
* GXML for XML files, more convenient than LabVIEW XML package
1. Use "VI Package Manager" to find the package
1. Select NI GXML 1.4.2.8
### Setup .ini files
Add this parameter to the LabVIEW.ini located in installation directory:
* `useLocaleDecimalPt=False`

