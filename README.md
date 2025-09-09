Web Clipboard
A simple, multi-device clipboard application that allows you to seamlessly share text between your computer and your phone.

Features
Cross-Device Sync: Share text between any device with a web browser and your computer.
Persistent History: All shared text is saved to a local clipboard_history.txt file on your computer, with older entries automatically cleaned up after three days.
Background Listener: A silent background process on your computer automatically copies new text from the web clipboard to your system clipboard.
QR Code Convenience: Easily connect your phone by scanning a QR code generated at startup.
Modern Web UI: A clean, responsive interface built with HTML, CSS, and JavaScript.

How to Run
Clone this repository to your local machine.
Install the required libraries using pip:

Bash
pip install Flask qrcode requests pyperclip
Run the main Python script:

Bash
python main.py
A QR code will be displayed in your terminal. Scan it with your phone to open the web clipboard interface.
The application will run silently in the background. Press CTRL+C in the terminal to stop the application.

Project Structure
main.py: The core Flask application. It handles the web server, clipboard logic, history management, and background listener.
index.html: The user interface for the web clipboard.
script.js: The JavaScript code that handles user interactions and API calls to the Flask server.
style.css: The styling for the web interface.

clipboard_history.txt: The text file where all shared clipboard content is logged. This file is created automatically when you run main.py
