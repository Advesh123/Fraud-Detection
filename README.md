# 🛡️ Insurance Fraud Detection System

A machine learning-powered web application that predicts whether insurance claims are fraudulent or legitimate using a Random Forest classifier. Built with Flask and deployed on Render.

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.2+-green.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Model Information](#model-information)
- [Deployment](#deployment)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Insurance fraud costs the industry billions of dollars annually. This system leverages machine learning to identify potentially fraudulent claims, helping insurance companies reduce losses and process claims more efficiently.

The application provides:

- **Real-time predictions** on claim legitimacy
- **User-friendly interface** for claim assessment
- **Production-ready deployment** on cloud platforms
- **Scalable architecture** for handling multiple users

## ✨ Features

- 🤖 **Machine Learning Prediction**: Random Forest classifier trained on insurance claims data
- 🎨 **Modern UI**: Clean, responsive design with Tailwind CSS
- 🌙 **Dark Mode Support**: Automatically adapts to system preferences
- 📊 **Interactive Forms**: Dynamic dropdowns with pre-validated options
- 🔒 **Session Management**: Secure result handling with Flask sessions
- ⚡ **Fast Response**: Real-time predictions in milliseconds
- 🚀 **Cloud Deployment**: Production-ready with Gunicorn and Render

## 🛠️ Technology Stack

### Backend

- **Flask** - Lightweight Python web framework
- **Pandas** - Data manipulation and preprocessing
- **Scikit-learn** - Machine learning library
- **Imbalanced-learn** - Handling imbalanced datasets
- **Pickle** - Model serialization

### Frontend

- **HTML5/CSS3** - Structure and styling
- **Jinja2** - Template engine
- **Tailwind CSS** - Modern CSS framework

### Deployment

- **Gunicorn** - WSGI HTTP server
- **Render** - Cloud platform hosting

## 📁 Project Structure

```
fraud-detection-app/
├── app.py                      # Main Flask application
├── requirements.txt            # Python dependencies
├── render.yaml                 # Deployment configuration
├── README.md                   # Project documentation
├── .gitignore                  # Git ignore rules
│
├── fraud_rf_model.pkl          # Trained Random Forest model
├── scaler.pkl                  # StandardScaler for feature normalization
├── selected_features.pkl       # List of features used in model
├── label_encoders.pkl          # Label encoders for categorical variables
├── input_options.pkl           # Valid options for form inputs
│
├── static/
│   └── images/
│       └── bg.png              # Background image
│
└── templates/
    ├── base.html               # Base template with navigation
    ├── home.html               # Landing page
    ├── about.html              # About page
    ├── contact.html            # Contact page
    ├── predict.html            # Prediction form
    └── result.html             # Results display
```

## 🚀 Installation

### Prerequisites

- Python 3.11 or higher
- pip (Python package manager)
- Git

### Setup Instructions

1. **Clone the repository**

   ```bash
   git clone https://github.com/v1shwaj1th/fraud-detection-app.git
   cd fraud-detection-app
   ```

2. **Create a virtual environment** (recommended)

   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # Linux/Mac
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Verify required model files**
   Ensure the following `.pkl` files are present:
   - `fraud_rf_model.pkl`
   - `scaler.pkl`
   - `selected_features.pkl`
   - `label_encoders.pkl`
   - `input_options.pkl`

## 💻 Usage

### Running Locally

1. **Start the Flask development server**

   ```bash
   python app.py
   ```

2. **Access the application**
   Open your browser and navigate to:

   ```
   http://localhost:5000
   ```

3. **Make a prediction**
   - Click on "Predict" in the navigation menu
   - Fill out the claim details in the form
   - Submit to get instant fraud prediction
   - View color-coded results (Red = Fraudulent, Green = Legitimate)

### Running with Gunicorn (Production)

```bash
gunicorn app:app
```

## 🔄 How It Works

### End-to-End Flow

```
User Input → Form Validation → Label Encoding → Feature Scaling →
ML Model Prediction → Result Display
```

### Detailed Process

1. **User Interaction**

   - User navigates to the prediction page
   - Fills out a form with claim details (policy type, amount, incident type, etc.)

2. **Data Preprocessing**

   - Form data is converted to a Pandas DataFrame
   - Categorical variables are encoded using pre-trained label encoders
   - Numerical features are scaled using StandardScaler

3. **Model Prediction**

   - Processed data is fed to the Random Forest classifier
   - Model returns prediction: 0 (Legitimate) or 1 (Fraudulent)

4. **Result Display**
   - Prediction is stored in Flask session
   - User is redirected to results page
   - Color-coded result is displayed with option to predict again

## 🤖 Model Information

### Algorithm: Random Forest Classifier

**Why Random Forest?**

- Handles non-linear relationships effectively
- Resistant to overfitting with ensemble approach
- Provides feature importance for interpretability
- Works well with imbalanced datasets
- No extensive feature engineering required

### Model Pipeline

```python
Raw Data → Label Encoding → Feature Selection →
Scaling → Random Forest → Prediction
```

### Performance Considerations

- **Imbalanced Data Handling**: Uses techniques from `imbalanced-learn`
- **Feature Selection**: Only most relevant features used
- **Scaling**: StandardScaler ensures all features contribute equally
- **Evaluation Metrics**:
  - Precision (minimize false positives)
  - Recall (catch all fraud cases)
  - F1-Score (balance between precision and recall)
  - ROC-AUC (overall model performance)

## 🌐 Deployment

### Deploying to Render

This project is configured for easy deployment on Render:

1. **Push code to GitHub**

   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Connect to Render**

   - Go to [Render Dashboard](https://render.com)
   - Create new Web Service
   - Connect your GitHub repository

3. **Configuration**

   - Render automatically detects `render.yaml`
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app`

4. **Deploy**
   - Render builds and deploys automatically
   - Access your app at the provided URL

### Environment Variables

For production, consider setting:

- `SECRET_KEY`: Flask secret key (replace "your_secret_key" in app.py)
- `FLASK_ENV`: Set to "production"

## 📸 Screenshots

### Home Page

Clean landing page with call-to-action

### Prediction Form

Interactive form with dropdown selections for all features

### Results Page

Color-coded results indicating fraud likelihood

## 🔮 Future Enhancements

### Planned Features

- [ ] **User Authentication**: Multi-user support with role-based access
- [ ] **Admin Dashboard**: View all predictions and statistics
- [ ] **Model Explainability**: SHAP values to explain predictions
- [ ] **REST API**: Programmatic access for integration
- [ ] **Database Integration**: Store predictions for analysis
- [ ] **Model Monitoring**: Track model performance over time
- [ ] **Automated Retraining**: Pipeline for model updates
- [ ] **Batch Predictions**: Upload CSV for bulk processing
- [ ] **Email Notifications**: Alert admins for high-risk claims
- [ ] **Advanced Analytics**: Trends, patterns, and insights dashboard

### Technical Improvements

- Add comprehensive unit tests
- Implement CI/CD pipeline
- Add logging and monitoring
- Optimize model inference speed
- Add caching layer for frequent predictions
- Implement rate limiting
- Add data validation middleware

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Advesh Darvekar**

- GitHub: [@v1shwaj1th](https://github.com/v1shwaj1th)
- Repository: [fraud-detection-app](https://github.com/v1shwaj1th/fraud-detection-app)

## 🙏 Acknowledgments

- Insurance industry data for model training
- Flask framework and community
- Scikit-learn for machine learning capabilities
- Tailwind CSS for beautiful UI components

## 📞 Support

For support, questions, or feedback, please open an issue in the GitHub repository.

---

**Made with ❤️ for fighting fraud and protecting trust**
