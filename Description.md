### Design Document

![](https://github.com/Smacias777/Project3/blob/master/interface_project3.PNG)
![](https://github.com/Smacias777/Project3/blob/master/Project3_Use%20Case%20Diagram.png)

# State of System
The current state of the system is fully operational. There have been some bugs along the way, like the app crashing when launching a new activity, but they have since been figured out. We have 4 main buttons in our app. The buttons are "Add New Item", "Scan In", "Scan Out", and "Price/Quantity". "Add New Item" will simply get the users input for what and item is, and add it to the firebase real time database. "Scan In" will scan the barcode of an item, and generate a QR code for the item as well as add it to the firebase real time database. There is an option within scan in that will save the QR code to the devices camera roll to be later used to find the item. "Scan Out" will scan the QR code of an item and remove it from the firebase real time database. 