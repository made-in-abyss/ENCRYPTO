ENCRYPTO
This is just a desktop app to encrypt/decrypt files using a key. I combine C# for the interface and Python for the background logic.It uses Fernet for  encryption/decryption.

**PLEASE READ THE README.md INSIDE EACH RELEASES**

You need to install the cryptography library in Python, or else the app will not work.
*Just type: pip install cryptography inside cmd prompt*

**What it does**
-It opens a window where you can browse for a text file.
-There is a dropdown menu to choose between encryption and decryption.
-When you encrypt, it generates a key and saves it to your file.
-When you decrypt, you have to paste that exact key back in, or your file stays locked.

**Requirements**
You need to have these installed:
-Visual Studio with .NET desktop development.
-Python 3.x.
-The cryptography library.

**How to use it**
-Run the .exe.
-Click the browse button to select a file.
-Select either "Encryptic" or "Decryption" from the dropdown list.
-If you are encrypting, just click start. The app will show you the key in the middle box.
-If you are decrypting, paste the key into the key box first, then click start.
