# DEVLOG
[devlog EN CASTELLANO en mi perfil de LinkedIn](https://www.linkedin.com/in/jes%C3%BAs-conde-8203a2364/)
### Stage 1: Planning and Initial Setup (April 15, 2025)
I started the project with the idea of creating a real-time translator that automatically translates copied text from English to Spanish. During this stage, I set up the development environment and implemented the first version of the graphical interface with tkinter. The window was designed to be semi-transparent and always stay on top of other open applications. I also implemented clipboard reading using the pyperclip library.

### Stage 2: Translation Logic Development (April 18, 2025)
I started integrating the googletrans library to translate the copied text. During this phase, I implemented the logic to detect and display the copied text in the popup window, as well as the real-time translation. There were still details to address, such as error handling and ensuring that the app wouldn't freeze when translating a text that was already translated.

### Stage 3: Real-Time Updates and URL Detection (April 22, 2025)
Here, I focused on the real-time clipboard update. I implemented a function that checks the clipboard every second and updates both the original text and the translation in the popup window. I also introduced a regular expression pattern to detect if the copied text is a URL, in which case it is not translated and only the link is displayed. Additionally, I managed to prevent the app from freezing when trying to translate a text that was already translated or a URL.

### Stage 4: Testing and Optimization (April 30, 2025)
I conducted tests to ensure that the program worked correctly. I optimized the popup window to always be visible anywhere on the desktop and display both the translation and the text that was successfully translated.