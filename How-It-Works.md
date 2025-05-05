# HOW IT WORKs
This real-time translator continuously monitors the clipboard every second to detect any new text. When the user copies text into the clipboard, the program checks if it’s a valid string (and not a URL). If the text is in English, the program automatically translates it to Spanish using the Google Translate API.

Once the translation is complete, a semi-transparent window appears on the screen, displaying both the original English text and its Spanish translation. This window stays on top of other applications and is semi-transparent, ensuring it doesn’t obstruct the user’s workflow while still being easily visible. The application refreshes the content in real-time, updating whenever new text is copied to the clipboard, providing a seamless experience for the user.

The program also includes error handling functionality, ensuring it doesn’t freeze when translating text that has already been translated or when a URL is copied. In those cases, the URL is simply displayed without translation, keeping the user experience smooth and intuitive.

Additionally, the interface is designed to be discreet, with a minimalist layout that avoids distractions. The window size is small, allowing the user to view translations without taking up too much screen space. There are also plans to include options to customize the transparency of the window in future versions.

The translator is also capable of efficiently handling long texts, breaking the translation into chunks that are displayed clearly and legibly. This feature allows users to copy and translate longer texts without losing detail or functionality.

This translator:  
- monitors the clipboard every second. 
- If new text is found (not a URL), it translates it from English to Spanish. 
- Displays a transparent window with both the original and translated text.

