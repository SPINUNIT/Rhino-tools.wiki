# File management
### Import
* Make new layer
* Select layers where you would like to import the file
* Write command `ImportGeoJson`
* Chose from the option how to deal with attributes and then press Enter to load the file

### Export
* Command `ExportGeoJSON`
* Click on `Save `and select destination path
* After selecting destination path press enter again in command line

# UNA preparation and export
## Import
* Build the network by command `unaAddNCurves`
* Select objects from the layer and press enter
* If everything was done correctly you will see lines connecting Origins with the street network
* Add destinations using the same procedure

### Export values
* Command `unaSaveAsWeight`
* Select objects from the Origin layers
* ( Results=Gravity  UseDefault=Off  DefaultValue=0  Override=On ): GravityLeisure600

# Gravity
*  ( Reach=Off  Gravity=On  Closeness=Off  Straitness=Off  Weight=Count  Beta=0.001  Alpha=1 )
