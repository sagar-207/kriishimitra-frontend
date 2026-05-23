# 🌾 KriishiMitra — Farm-to-Table Marketplace

> **किसान से थाली तक** | Connecting farmers directly with customers

A full-stack mobile marketplace app built with React Native (Expo), FastAPI, and MongoDB Atlas.

---

## 📁 Folder Structure

```
KriishiMitra/
├── frontend/               # React Native (Expo) app
│   ├── App.js
│   ├── app.json
│   ├── package.json
│   ├── babel.config.js
│   └── src/
│       ├── screens/
│       │   ├── SplashScreen.js
│       │   ├── RoleSelectionScreen.js
│       │   ├── AuthScreen.js
│       │   ├── FarmerDashboard.js
│       │   └── CustomerDashboard.js
│       ├── navigation/
│       │   └── AppNavigator.js
│       ├── utils/
│       │   ├── api.js
│       │   └── AuthContext.js
│       └── constants/
│           └── index.js
│
├── backend/                # FastAPI (Python) server
│   ├── main.py
│   ├── requirements.txt
│   └── .env.example
│
└── database/               # MongoDB Atlas setup
    └── MONGODB_SETUP.md
```

---

## ⚙️ Setup Instructions

### Step 1: MongoDB Atlas (Database)

Follow the guide in `database/MONGODB_SETUP.md`:
1. Create a free MongoDB Atlas account at https://cloud.mongodb.com
2. Create a free M0 cluster
3. Create a database user and whitelist your IP
4. Copy your connection string

---

### Step 2: Backend (FastAPI)

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate       # Mac/Linux
# OR: venv\Scripts\activate    # Windows

# Install dependencies
pip install -r requirements.txt

# Configure MongoDB
cp .env.example .env
# Edit .env and paste your MongoDB Atlas connection string

# Start the server
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

API will be available at: **http://localhost:8000**
Interactive docs at: **http://localhost:8000/docs**

---

### Step 3: Frontend (React Native / Expo)

```bash
cd frontend

# Install dependencies
npm install

# Update API URL (IMPORTANT!)
# Open src/constants/index.js and update API_BASE_URL:
#   - Android Emulator: http://10.0.2.2:8000
#   - iOS Simulator:    http://localhost:8000
#   - Real Device:      http://<your-computer-local-ip>:8000

# Start Expo
npx expo start
```

Then:
- Press `a` for Android emulator
- Press `i` for iOS simulator  
- Scan QR code with Expo Go app on real device

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Register a new user |
| POST | `/login` | Login |
| POST | `/add-product` | Farmer lists a crop |
| GET | `/products` | Browse products (with search) |
| POST | `/buy` | Customer places order |
| GET | `/orders` | Get orders (by farmer or customer) |
| PATCH | `/orders/{id}/status` | Update order status |
| GET | `/crop-suggestion?crop=tomato` | AI crop price suggestion |
| GET | `/farmer-stats/{farmer_id}` | Dashboard stats |

---

## 📱 Screens

| Screen | Description |
|--------|-------------|
| Splash | Animated logo with green gradient |
| Role Selection | Farmer / Customer card selection |
| Login/Register | Tab-based auth with role badge |
| Farmer Dashboard | Stats, product list, add product, manage orders |
| Customer Dashboard | Browse products grid, search, buy, order history |

---

## 🤖 Smart Crop Suggestion (AI Feature)

When a farmer types a crop name, the system provides:
- **Market demand** (High / Medium / Stable)
- **Price range** in ₹/kg
- **Selling tip**

Supported crops: Tomato, Potato, Onion, Wheat, Rice, Maize, Carrot, Spinach, Brinjal, Cauliflower, Mango, Banana, Grapes, Turmeric, Chilli, Garlic, and more.

---

## 🎨 Design System

- **Theme**: Premium green agriculture
- **Style**: Glassmorphism + Gradients + Shadows
- **Border Radius**: 12–28px
- **Animations**: Spring + fade entrance, press scales
- **Colors**: Forest green `#1B6B3A`, Emerald `#22C55E`, Gold `#F5A623`

---

## 🛠️ Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React Native + Expo SDK 50 |
| Navigation | React Navigation 6 |
| Backend | FastAPI (Python 3.10+) |
| Database | MongoDB Atlas (Motor async driver) |
| State | React Context + AsyncStorage |
| Animations | React Native Animated API |
| Gradients | expo-linear-gradient |

---

## 🚀 Quick Commands

```bash
# Backend
uvicorn main:app --reload

# Frontend
npx expo start

# Test API
curl http://localhost:8000/
```

---

## 📝 Notes

- Data persists in MongoDB Atlas across sessions
- No data resets on app restart
- Works on Android, iOS, and Web
- Supports real device testing via Expo Go

---

Built with ❤️ for farmers | KriishiMitra © 2024
