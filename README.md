# 🔒 Lock-Career-Diary - करिअर कट्टा डिजिटल डायरी

An advanced, responsive, and secure **Digital Diary Web Application** built for **Career Katta** (Maharashtra Information Technology Support Centre). This application enables students to log their monthly progress, track skill development, record book readings, and securely store their profile information with real-time Firebase synchronization. 

🚀 **Live Project Link:** [https://ganesh-j-m.github.io/Lock-Career-Diary/](https://ganesh-j-m.github.io/Lock-Career-Diary/)

---

## 🌟 Key Features

- **🔐 Smart Profile Lock Screen:** Students verify and lock their personal & college details using a 10-digit WhatsApp/Contact number. Once locked, the critical profile info becomes immutable to prevent tampering.
- **🔄 Real-time Firebase Integration:** Fetch and load historical data dynamically. If a user returns, their previous data is auto-populated straight from Firebase Realtime Database.
- **📈 Step-by-Step Monthly Progression:** Dynamic dashboard dropdown that checks and enforces monthly sequential submission (e.g., you cannot skip to next month without finishing the previous one).
- **🎨 Government & Institutional Branding:** Fully designed responsive header incorporating official branding (Maharashtra Government and MITSC Logos) matching the institutional design.
- **🏆 Dual-Phase Smart Certificates:** Auto-generates high-quality professional PDF completion certificates directly via JavaScript (`jsPDF`) with a customized digital signature and background watermarks upon completing crucial timeline milestones (December & June).

---

## 🛠️ Tech Stack Used

- **Frontend:** HTML5, CSS3, Bootstrap 5 (for responsive grids and layout components).
- **Typography & Styling:** Google Fonts (Khand, Poppins, Great Vibes, Cinzel) with custom CSS flexbox properties.
- **Database Backend:** Firebase Realtime Database (Web SDK v10) for secure, real-time read/write configurations.
- **PDF Generation:** `jsPDF` library for structural layout rendering of institutional certificates on the client side.

---

## 📂 File Structure Overview

```text
Lock-Career-Diary/
├── index.html            # Main web application interface (UI, Business Logic, Firebase Auth & Form workflows)
├── left-logo1.png        # Maharashtra Government Official Logo
├── right-logo.png       # MITSC Official Logo
├── maharashtra-map.png   # Transparent background watermark used in the PDF certificate
├── Sign.jpeg             # Authorized digital signature for the certificate generator
└── README.md             # Project documentation (This file)
