📱 QR Code Generator
A sleek, lightweight web application that converts URLs or text into scan-able QR codes instantly. This project leverages a third-party API and vanilla JavaScript to provide a seamless user experience.

🚀 Features
Real-time Generation: Create QR codes on the fly as you type or upon button click.

Custom Scaling: Adjustable sizes for different use cases.

Downloadable: Save your generated QR code as an image (PNG/JPG).

Responsive Design: Works perfectly on desktops, tablets, and smartphones.

🛠️ Tech Stack
Frontend: HTML5, CSS3, JavaScript (ES6+)

API:https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=

Styling: Custom CSS 

📖 How It Works
The app captures user input and sends a GET request to the QR API. The API processes the string and returns an image URL, which is then rendered dynamically in the browser.

The logic follows a simple request-response cycle:

User Input: Text or URL is entered.

API Call: The string is appended to the API endpoint: https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=Example

Rendering: The <img> tag's src attribute is updated with the returned URL.

⚙️ Installation & Setup
Clone the repository:

Bash
git clone 
Navigate to the project folder:

Bash
cd qr-generator-js
Open the project: Simply open index.html in your favorite browser. No build steps required!

🖥️ Usage Example
JavaScript
// Simple logic snippet used in this app
const generateQR = (text) => {
    const qrImage = document.getElementById("qr-img");
    const apiUrl = `https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=${text}`;
    qrImage.src = apiUrl;
};
🤝 Contributing
Contributions are what make the open-source community such an amazing place to learn, inspire, and create.

Fork the Project.

Create your Feature Branch (git checkout -b feature/AmazingFeature).

Commit your Changes (git commit -m 'Add some AmazingFeature').

Push to the Branch (git push origin feature/AmazingFeature).

Open a Pull Request.