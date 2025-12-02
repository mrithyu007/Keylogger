# Keylogger in C (Educational Cybersecurity Project)

This project is a simple **Linux-based keylogger written in C**, created strictly for **educational and cybersecurity learning purposes**. It demonstrates how keyboard events are captured at the OS level using the Linux `/dev/input/eventX` interface.

> ⚠️ **Disclaimer:**  
> This project must NOT be used on any device without explicit permission.  
> Unauthorized keylogging is illegal.  
> This repository exists only for learning system programming and cybersecurity concepts.

---

## 1. Why it is built

This project was built to understand:

- How Linux handles keyboard input events  
- How raw keypresses can be captured from `/dev/input`  
- How malware and keyloggers operate internally  
- How security systems detect unauthorized logging  
- Low-level C programming with system calls (`open`, `read`, `write`)  

This helps build awareness about **offensive techniques**, so better **defensive mechanisms** can be designed.

---

## 2. How it is built

The keylogger uses:

- **C language** for low-level, direct access  
- The Linux input event interface (`/dev/input/event2`)  
- `open()`, `read()`, and `write()` system calls  
- `struct input_event` to capture keyboard events  
- Two user-defined headers (`file2.h`, `file5.h`) for:
  - Converting key codes into readable characters  
  - Writing logged keys into a file  

The program continuously reads keyboard events, filters only `EV_KEY` type events, and logs them into a text file (`ft3.txt`).

This is a **minimal conceptual implementation**.  
Advanced or malicious features are intentionally excluded.

---

## 3. What it does

- Monitors keyboard input in real-time  
- Captures raw key codes and key states  
- Converts them into readable characters (via user-defined functions)  
- Logs keystrokes into a simple text file  
- Runs until manually terminated  

In simple terms:

> It listens for key presses, converts them, and safely logs them for educational understanding.

---

## 4. Advantages (Educational / Research Use Only)

- Helps understand Linux keyboard input architecture  
- Useful for cybersecurity research and ethical hacking training  
- Assists in testing system vulnerability to keylogging threats  
- Improves malware detection and defense knowledge  
- Useful for debugging custom input devices  
- Supports digital forensics training in controlled labs  

---

## 5. Applications (Legal & Authorized Only)

- Learning system-level C programming  
- Studying how keyloggers work internally  
- Ethical penetration testing  
- Security auditing (with permission)  
- Malware research to improve detection  
- Embedded system debugging for custom keyboards  


---
