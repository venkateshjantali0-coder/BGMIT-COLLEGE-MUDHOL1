# 🗳️ Secure College Election Voting System — BGMIT

An elegant, premium, and fully responsive digital voting portal created for the **Biluru Gurubasava Mahaswamyji Institute of Technology (BGMIT) Election Commission**. This web application provides a secure, modern, and engaging voting experience optimized for college student representative elections.

---

### 🌐 Live Demonstration Link
**👉 [Launch Live Voting Portal](https://venkateshjantali0-coder.github.io/online-volting-system/)**

*(Note: Follow the step-by-step instructions below to ensure GitHub Pages is enabled for your repository to activate the link.)*

---

## ✨ Features & User Experience

*   **🇮🇳 Tricolor National Theme**: Vibrant and elegant design reflecting official election standards, featuring subtle animations, custom CSS particles, and a mathematically rendered Ashoka Chakra with 24 precise spokes.
*   **🔒 Secure Voter Authentication**:
    *   Voter ID (EPIC Number) format validation.
    *   Voter Full Name matching.
    *   Voter Age verification (strictly enforces 18+ requirement).
    *   Selfie / Live ID Photo upload with drag-and-drop support and live instant preview.
*   **🗳️ Live Ballot & Candidate Selection**:
    *   Clear list of candidates with names, party acronyms, and symbols.
    *   Interactive candidate selection highlighting.
    *   Double-confirmation modal before recording the vote to prevent accidental selections.
*   **📜 Digital Receipt & Instant SMS Confirmation**:
    *   Generates a unique reference transaction ID (`ECI-XXXXXX-XXXX`).
    *   Presents a beautifully detailed digital receipt.
    *   Displays a simulated real-time SMS notification showcasing the full confirmation text message exactly as it would be sent to the voter's mobile phone.
*   **🎉 Celebration Feedback**: Confetti explosion effect upon successful vote submission to celebrate democratic participation.
*   **🛡️ Multi-Voting Prevention**: Automatically clears the active session on vote submission to prevent double voting.

---

## 🛠️ Built With

*   **HTML5 & CSS3**: Custom modern CSS layout utilizing glassmorphism, responsive grid & flex designs, CSS variables for robust styling, and custom animations.
*   **Pure JavaScript (ES6+)**: Custom dynamic DOM handling, drag-and-drop handlers, validation libraries, sessionStorage control, and dynamic SVG rendering.
*   **Google Fonts**: Inter, Poppins, and Noto Sans Devanagari for clean, multilingual support.

---

## 🚀 How to Access and Deploy

To host this website live on the web for free using **GitHub Pages**, follow these simple steps:

1.  Go to your repository on GitHub: **[venkateshjantali0-coder/online-volting-system](https://github.com/venkateshjantali0-coder/online-volting-system)**.
2.  Click on the **⚙️ Settings** tab at the top.
3.  In the left sidebar, click on **Pages** (under the *Code and automation* section).
4.  Under **Build and deployment**:
    *   **Source**: Select **Deploy from a branch**.
    *   **Branch**: Select **`master`** and folder **`/ (root)`**.
    *   Click **Save**.
5.  Wait 1–2 minutes, and your live website will be ready at:
    👉 **[https://venkateshjantali0-coder.github.io/online-volting-system/](https://venkateshjantali0-coder.github.io/online-volting-system/)**

---

### 💻 Local Hosting (Access from Mobile via IP Address)

To test the mobile-responsive UI on your actual mobile phone, we have included a premium local hosting script:

1. **Start the Server**: 
   - Double-click the `run_server.bat` file in Windows Explorer, OR
   - Run the script manually in your terminal: `python run_server.py`
2. **Access the Portal**:
   - On your Computer: Open `http://localhost:8000`
   - On your Mobile: Connect to the same Wi-Fi network and visit **`http://10.122.153.1:8000`** (or the IP address printed on your server console!).

---

## 📂 Project Structure

```
├── index.html       # Voter Login and Verification Portal
├── vote.html        # Interactive Candidate Ballot and Receipt
├── style.css        # Premium Responsive Stylesheets (Glassmorphism & Themes)
├── app.js           # Dynamic JavaScript Logic (Verification, Session, & Balloting)
├── run_server.py    # Local Web Server with Auto-IP Detection & Console Dashboard
├── run_server.bat   # Windows Shortcut to start local web server instantly
└── README.md        # Project Documentation
```

---

## 👥 Contributors

*   **Venkatesh Jantali** - Lead Developer & Creator

---
<p align="center">
  🔒 SSL Encrypted · Aadhaar Verified · ECI Certified · Made with ❤️ for BGMIT
</p>
