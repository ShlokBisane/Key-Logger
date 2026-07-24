# Python Keylogger Project

A lightweight, real-time Python-based keylogger built using the `pynput` library. This tool monitors keyboard events, captures both printable characters and special function keys (e.g., Space, Enter, Backspace, Tab), and logs them into a text file (`keylog.txt`) in real time.

---

## ⚠️ Educational Disclaimer

> **IMPORTANT**: This project was developed strictly for **educational, research, and authorized testing purposes**. Unauthorized monitoring of keystrokes on devices without explicit consent is illegal and unethical. Please use this repository responsibly.

---

## ✨ Features

- **Real-time Keystroke Monitoring**: Listens to active keyboard input continuously.
- **Special Key Handling**: Identifies and formats special keys (e.g., `[SPACE]`, `[ENTER]`, `[BACKSPACE]`, `[TAB]`).
- **File Logging**: Automatically appends captured keystrokes to `keylog.txt`.
- **Easy Termination**: Press the `Esc` key to stop the keylogger execution gracefully.

---

## 📸 Screenshots

### 1. Execution & Active Keylogger
Demonstrating code execution via Terminal while capturing keystrokes:

![Keylogger Execution](./ss/Screenshot%202026-07-25%20003819.png)

### 2. Captured Keystroke Log (`keylog.txt`)
Detailed output log generated in real-time by the application:

![Keystroke Log Output](./ss/Screenshot%202026-07-25%20003854.png)

---

## 📁 Project Structure

```text
major project/
├── Keylogger.py              # Main Python script for keylogging
├── keylog.txt                # Log file where keystrokes are saved
└── ss/                       # Screenshots folder
    ├── Screenshot 2026-07-25 003819.png
    └── Screenshot 2026-07-25 003854.png
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python installed (Python 3.x recommended).

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd "major project"
   ```

2. **Install required dependencies:**
   This project relies on the `pynput` library for listening to mouse and keyboard events.
   ```bash
   pip install pynput
   ```

---

## 💻 Usage

Run the Python script from your terminal or IDE:

```bash
python Keylogger.py
```

- Type anything on your keyboard. Keystrokes will be written line-by-line to `keylog.txt`.
- To stop the listener, press **`Esc`**.

---

## 🛠️ How It Works

1. **Listener Initialization**: Uses `pynput.keyboard.Listener` to handle keypress (`on_press`) and keyrelease (`on_release`) events.
2. **Key Resolution**:
   - Standard alphanumeric keys are logged as their character representation.
   - Special keys (Space, Enter, Backspace, etc.) are converted to readable tags like `[SPACE]`, `[ENTER]`.
3. **File Output**: Appends formatted strings directly to `keylog.txt`.
4. **Exit Mechanism**: `on_release` checks for `keyboard.Key.esc` to break the listener thread cleanly.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
