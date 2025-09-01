# 🕒 Local Time Clock

A simple web-based clock that displays your **local system time** in a clean and styled interface.  
The time updates automatically every second.

---

## 🚀 Features
- Displays the current local time (based on the user’s system clock).
- Auto-refreshes every second.
- Minimal UI with centered layout.
- Styled with CSS (orange background clock display on dark theme).

---

## 🛠️ Technologies Used
- **HTML5** → Structure of the page  
- **CSS3** → Styling and layout  
- **JavaScript (Vanilla JS)** → Live clock functionality  

---

## 📂 Project Structure
📦 Local-Time-Clock
┣ 📜 index.html # Main HTML file
┣ 📜 style.css # Stylesheet
┗ 📜 script.js # JavaScript functionality

---

## 📖 How It Works
1. HTML provides the clock container.  
2. CSS centers the clock and styles it with a dark theme.  
3. JavaScript:
   - Gets the current system time using `new Date()`.
   - Formats it with `toLocaleTimeString()`.
   - Updates the clock every **1000ms (1 second)** using `setInterval`.

---


---

## 🎨 Preview
The clock will appear in the center of the screen with:
- **Orange background clock box**
- **White text**
- **Rounded corners**

---

## 📌 Future Enhancements
- Add **date display** along with time.
- Allow switching between **12-hour and 24-hour formats**.
- Add themes (dark/light mode).

---
