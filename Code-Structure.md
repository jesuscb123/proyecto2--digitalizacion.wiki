# Code Structure

## Function main that contains the logic for:
- Graphical user interface ("tkinter").
- Translation ("googletrans").
- Clipboard detection ("pyperclip")


### Functions:
- update_translation(): detects changes and updates the texts.


- translate(): Translates text from English to Spanish.
- is_url(): Checks if the text is a URL to avoid translating it.


### Transparency and Always-On-Top Window:
self.root.attributes('-alpha', 0.8)
selft.root.attributes('-topmost', True)