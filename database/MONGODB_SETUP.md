# MongoDB Atlas Setup Guide for KriishiMitra

## Step 1: Create Atlas Account
1. Go to https://cloud.mongodb.com
2. Sign up for a free account
3. Create a new project called "KriishiMitra"

## Step 2: Create Free Cluster
1. Click "Build a Database"
2. Choose "FREE" tier (M0)
3. Select provider (AWS/GCP) and region closest to you
4. Name your cluster: "Cluster0"
5. Click "Create Cluster"

## Step 3: Setup Database Access
1. Go to "Database Access" → "Add New Database User"
2. Username: `kriishimitra_admin`
3. Password: (generate a secure password)
4. Role: "Atlas Admin"
5. Click "Add User"

## Step 4: Setup Network Access
1. Go to "Network Access" → "Add IP Address"
2. Click "Allow Access from Anywhere" (0.0.0.0/0) for development
3. Click "Confirm"

## Step 5: Get Connection String
1. Go to "Database" → click "Connect" on your cluster
2. Choose "Connect your application"
3. Driver: Python, Version: 3.12+
4. Copy the connection string

## Step 6: Configure Backend
1. Copy `backend/.env.example` to `backend/.env`
2. Replace the MONGO_URL with your actual connection string:
   ```
   MONGO_URL=mongodb+srv://kriishimitra_admin:<password>@cluster0.xxxxx.mongodb.net/kriishimitra?retryWrites=true&w=majority
   ```
3. Replace `<password>` with your actual password

## Collections Created Automatically
- `users` — farmer and customer accounts
- `products` — crop listings by farmers
- `orders` — purchase orders

## Indexes (Optional but Recommended)
Run these in MongoDB Atlas "Collections" → "Indexes":
```json
// users collection
{ "phone": 1 }  // unique

// products collection  
{ "farmer_id": 1 }
{ "crop_name": "text" }
{ "status": 1 }

// orders collection
{ "farmer_id": 1 }
{ "customer_id": 1 }
{ "created_at": -1 }
```
