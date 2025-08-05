# 🖱️ Virtual Mouse using Hand Gestures (Python + OpenCV + MediaPipe)

Control your computer using just your hands!  
This project uses your webcam and advanced hand-tracking to transform hand gestures into mouse movements, clicks, drags, and scrolls — completely touchless.
Watch demo in repo

## 🚀 Features

- ✋ Real-time hand tracking with MediaPipe
- 🖱️ Cursor movement using your index finger
- 👆 Left click & drag using pinch gesture (thumb + index)
- 👉 Right click using pinch gesture (thumb + middle)
- 🔼 Scroll up/down with vertical finger movement
- 🧠 Smooth cursor motion using interpolation

---

## 🧰 Tech Stack

- **Python 3.7+**
- **OpenCV** – for webcam and frame processing
- **MediaPipe** – for fast and reliable hand landmark detection
- **PyAutoGUI** – to control system mouse and scroll

---

## 💻 Demo

| Gesture | Action |
|--------|--------|
| 🖐️ Index finger up | Move cursor |
| 🤏 Thumb + Index pinch | Left click / Drag |
| 🤏 Thumb + Middle pinch | Right click |
| 👆 Vertical index motion | Scroll up/down |

---

## 📦 Installation

1. **Clone the repository:**

```bash
git clone https://github.com/yourusername/virtual-mouse-gesture-control.git
cd virtual-mouse-gesture-control
Install depe

pip install -r requirements.txt
Run the virtual mouse:

python virtual_mouse.py
📁 Project Structure

virtual-mouse-gesture-control/
│
├── virtual_mouse.py        # Main code
├── requirements.txt        # Required packages
├── README.md               # Project documentation
├──gesture-mouse.mp3        # demo

🧩 Future Improvements
🔄 Gesture

🧤 Expressions

📦 Convert to executable app (using PyInstaller)

🎥 Add recording/screenshot capability

🤝 Contributing
Have ideas or improvements? Feel free to fork the repo and submit a pull request!

📄 That
This project is licensed under the MIT License.

🙋‍♂️ Author
Built with ❤️ by Taha Malik


## 📄 `requirements.txt` (minimal and clean)
```txt
opencv-python
mediapipe
pyautogui
✅ Tip: Run pip freeze > requirements.txt in your environment if you want exact versions, but for sharing publicly, the above is cleaner.
