# Code structure

### File
translator_app.py: This is the main file that contains all my application code.

### My Code Structure Explained
#### imports
- import pyperclip: access clipboard content
- from googletrans import Translator: translate text
- import tkinter as tk: build the graphical interface
- import re: detect URLs using regular expressions

![image](https://github.com/user-attachments/assets/3b601f89-7085-4f9a-88ad-3072e634714c)

### Functions
- __init__(self, root)
  - Sets up the app window: size, transparency, always-on-top behavior.
  - Creates labels to show the copied and translated text.
  - Starts the function that checks the clipboard every second.

![image](https://github.com/user-attachments/assets/32301012-1ffb-41d4-89f4-93656ba33161)


- is_url()
  - This function checks if the copied text is a URL, if it is, I don’t translate it to avoid errors or unnecessary translation.

![image](https://github.com/user-attachments/assets/82cc1c67-2c3a-4832-b27f-9caeccebcf33)

- translate(self, text)
  - Translates the text from English to Spanish using googletrans.
  - If something fails (e.g., no internet), I return "Translation Error".

![image](https://github.com/user-attachments/assets/a871b15c-5ddc-4aab-9c02-e0541fc0cc6f)

- update_translation(self)
  - his function runs every second with self.root.after(1000, ...).
  - If the clipboard content changes:
    1. I check if it’s a URL.
    2. If not, I translate it.
    3. Then I update the labels to show both the original and translated text.

![image](https://github.com/user-attachments/assets/5e42b25c-01d9-495a-b50d-eae798cfc6b4)

- Main()
  - I create the main tkinter window here.
  - I start the tkinter event loop with root.mainloop().

![image](https://github.com/user-attachments/assets/c70b95a4-9e5e-495f-bffa-3937447a6415)







