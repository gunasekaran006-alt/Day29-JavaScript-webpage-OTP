# Admin OTP Verification System 🔐

A lightweight and responsive **OTP (One-Time Password) Authentication** interface designed for Admin Dashboard access. This project demonstrates front-end logic for security workflows using JavaScript and Bootstrap.

## 🚀 Features
- **OTP Generation:** Generates a random 6-digit secure code.
- **Persistence:** Uses `localStorage` to maintain the OTP state across page refreshes.
- **Validation:** Real-time matching logic with success/error feedback.
- **Bootstrap UI:** Fully responsive design with a modern "Admin Dashboard" look.
- **Interactive Modals:** Success message displayed via Bootstrap Modals upon successful verification.

## 🛠️ Tech Stack
- **HTML5:** Semantic structure.
- **CSS3 (Bootstrap 5):** Styling and responsive grid system.
- **JavaScript (ES6):** DOM manipulation, Event Listeners, and LocalStorage API.

## 📂 Project Structure
- `index.html` - The OTP login/validation page.
- `dashboard.html` - The protected landing page after verification.
- `script.js` - Contains the logic for generating and validating the OTP.

## ⚙️ How It Works
1. Click **"Generate OTP"**: A 6-digit code is created and stored in the browser's local storage.
2. **Enter Code**: Type the generated code into the input field.
3. **Validation**: 
   - If correct: A success modal appears, and you are redirected to the dashboard.
   - If incorrect: An error alert is displayed.
