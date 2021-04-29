Welcome to the Project3 wiki!

The AddItem class has the user choose the condition and the type of the item they are scanning. 
The barcode class receives the data, or the name of the item from the AddItem class, and initializes the variables for ImageView, EditText, button, bitmap, and QR encoder. It gets window manager service and initializes a variable for the default display. A point variable is then created to be displayed in QR code, the width and height are created, and the dimension from the width and height are generated. The dimensions in the QR code are set and received in the form of a bitmap, set inside the image view.

The Item class gets an item's name, type, brand, condition, quantity, price, color, and writes comments about said item.
The login gets the user's username and password and shows a warning if the password is incorrect, or if their fields are blank or if it is less than six characters long. It has this feature with the if statements and onClick listeners.
The main menu shows the main menu of the app with functions.
The register class gathers the email, username, and password of the user. It checks if the fields are valid and not empty, and then successfully creates the account.
The Scan class sets up permissions to use the camera in order to scan an item. Otherwise, it would ask for a request for the permission of the camera. It scans over an item's barcode and places it in the inventory.

ZenHub: https://app.zenhub.com/workspaces/group3-project-602b0692ab601d00174c3913/board?repos=321751572