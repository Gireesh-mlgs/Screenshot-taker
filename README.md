# 📸 Screenshot Taker

A lightweight **Screenshot Taker** built with **Python Tkinter** and **PyAutoGUI**. Capture your screen with a single click and save the screenshot directly to your chosen location.

This project is great for beginners learning GUI programming and desktop automation with Python.

---

## ✨ Features

- 📸 Capture the entire screen with one click
- 🖱️ Simple graphical interface using Tkinter
- 💾 Save screenshots as PNG or JPG
- ⚡ Fast and lightweight
- 🐍 Easy to customize the save location

---

## 📋 Requirements

- Python 3.8+
- PyAutoGUI

Install the required package:

```bash
pip install pyautogui
```

---

## 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Gireesh-mlgs/Screenshot-taker
cd Screenshot-taker
```

Run the application:

```bash
python screenshotapp.py
```

---

## 💻 Usage

1. Launch the application.
2. Click the **"Screenshot This!"** button.
3. The current screen will be captured.
4. The screenshot will be saved to the path specified in the code.

Example:

```python
mySS.save(r'E:\PyCharm\mySSpy.jpg')
```

Replace the path above with your preferred save location.

---

## 📂 Project Structure

```
screenshot-taker/
│
├── screenshot.py
├── README.md

```

---

## 🛠️ Technologies Used

- Python
- Tkinter
- PyAutoGUI

---

## ⚙️ Customization

You can change the save location by editing this line:

```python
mySS.save(r'Your\File\Path\screenshot.jpg')
```

You can also save screenshots in PNG format:

```python
mySS.save(r'C:\Users\YourName\Pictures\screenshot.png')
```

---

## 🎯 Future Improvements

- 📁 Save As dialog
- ⌨️ Global keyboard shortcut
- 🖼️ Capture selected screen region
- 🖥️ Multi-monitor support
- 🕒 Timestamped filenames
- 📋 Copy screenshot to clipboard
- ☁️ Upload screenshots to cloud storage
- 🌙 Dark mode interface

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a Pull Request.

---

⭐ If you found this project useful, consider giving it a star!
