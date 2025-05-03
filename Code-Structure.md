# Code Structure

## Function main that contains the logic for:
- Graphical user interface ("tkinter").
- Translation ("googletrans").
- Clipboard detection ("pyperclip")

https://github.com/jesuscb123/proyecto2--digitalizacion/blob/b7a65891b4add44bc466705dab35cc749a0f533f/traductorVentana.py#L94-L103

### Functions:
- update_translation(): detects changes and updates the texts.

https://github.com/jesuscb123/proyecto2--digitalizacion/blob/b7a65891b4add44bc466705dab35cc749a0f533f/traductorVentana.py#L77-L91

- translate(): Translates text from English to Spanish.

https://github.com/jesuscb123/proyecto2--digitalizacion/blob/b7a65891b4add44bc466705dab35cc749a0f533f/traductorVentana.py#L61-L75

- is_url(): Checks if the text is a URL to avoid translating it.

https://github.com/jesuscb123/proyecto2--digitalizacion/blob/b7a65891b4add44bc466705dab35cc749a0f533f/traductorVentana.py#L43-L59

### Transparency and Always-On-Top Window:
self.root.attributes('-alpha', 0.8)

selft.root.attributes('-topmost', True)