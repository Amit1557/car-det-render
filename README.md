📌 Overview
Car Damage Detection & Price Estimator is a Flask-based web app that allows users to upload a car image along with vehicle details (brand, age, mileage, base price) to get an instant AI-driven damage assessment and fair resale price estimate.
The model uses a pre-trained ONNX object detection model (damaged_car_classifier.onnx) to score the level of damage visible in the image. It then applies an India-specific pricing formula that accounts for brand value, vehicle age, mileage, and damage severity — all displayed in Indian Lakh (₹).

✨ Features

📸 Image-based damage detection using a YOLOv5-style ONNX model
💰 India-specific price estimation with brand factors for Maruti, Hyundai, Tata, Mahindra, Kia, Honda, Toyota, and more
📉 Penalty model for age, mileage, and damage severity
⚡ Fast inference using ONNX Runtime (no PyTorch/TensorFlow required)
🌐 Clean web UI served via Flask + Jinja2 templates
☁️ Deployed and hosted on Render


🧠 How It Works

User uploads a car photo and fills in details: brand, base price (₹), age (years), and mileage (km)
The image is preprocessed to 640×640 RGB and passed through the ONNX model
The model outputs a damage confidence score (0.0 – 1.0)
The pricing engine applies:

Brand factor (e.g., Maruti +10%, Tata -5%)
Age penalty (up to 70% reduction)
Mileage penalty (up to 60% reduction)
Damage penalty (up to 80% reduction)


Final estimated price is returned in Lakhs (₹)


🗂️ Project Structure
car-det-render/
│
├── app.py                        # Main Flask application
├── damaged_car_classifier.onnx   # Pre-trained ONNX damage detection model
├── requirements.txt              # Python dependencies
├── templates/
│   └── index.html                # Frontend HTML template
├── .gitignore
└── .gitattributes

🚀 Getting Started
Prerequisites

Python 3.8 or higher
pip

1. Clone the Repository
bashgit clone https://github.com/Amit1557/car-det-render.git
cd car-det-render
2. Install Dependencies
bashpip install -r requirements.txt
3. Run the App
bashpython app.py
Visit http://127.0.0.1:5000 in your browser.

📦 Dependencies
PackagePurposeFlaskWeb frameworkonnxruntimeRunning the ONNX modelPillowImage loading and preprocessingnumpyArray operations for model input/output

🌍 Deployment
This project is configured for deployment on Render. To deploy your own instance:

Push the repo to GitHub
Create a new Web Service on Render
Set the build command: pip install -r requirements.txt
Set the start command: python app.py
Done — Render will handle the rest!


🤝 Contributing
Contributions are welcome! Feel free to open an issue or submit a pull request for:

Adding more car brands
Improving the damage detection model
Enhancing the UI/UX
Adding support for multiple images
