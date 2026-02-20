# Quick Deploy Guide - 3 Steps to Go Live! 🚀

## Step 1: Push to GitHub (5 minutes)

```bash
# Initialize git if not already done
git init
git add .
git commit -m "Ready for deployment"

# Create new repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

## Step 2: Deploy Backend to Render (10 minutes)

1. **Go to [render.com](https://render.com)** → Sign up with GitHub
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub repository
4. **Settings:**
   - Name: `placement-prep-backend`
   - Root Directory: `backend`
   - Build Command: `npm install`
   - Start Command: `node server.js`
5. **Environment Variables** (click "Add Environment Variable"):
   ```
   MONGODB_URI = mongodb+srv://username:password@cluster.mongodb.net/placement-prep
   JWT_SECRET = make_this_a_very_long_random_string_12345
   PORT = 5000
   NODE_ENV = production
   ```
6. Click **"Create Web Service"**
7. **Copy your backend URL** (e.g., `https://placement-prep-backend.onrender.com`)

### Get MongoDB URI:
- Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
- Create free cluster → Create user → Get connection string

## Step 3: Deploy Frontend to Vercel (10 minutes)

1. **Go to [vercel.com](https://vercel.com)** → Sign up with GitHub
2. Click **"Add New"** → **"Project"**
3. Import your GitHub repository
4. **Settings:**
   - Framework Preset: `Vite`
   - Root Directory: `frontend`
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. **Environment Variables:**
   ```
   VITE_API_URL = https://your-backend-url.onrender.com
   ```
   (Use the URL from Step 2)
6. Click **"Deploy"**
7. Wait 2-3 minutes → **Your app is LIVE!** 🎉

## Step 4: Update Backend CORS (Important!)

After deployment, update `backend/server.js`:

```javascript
app.use(cors({
  origin: [
    'http://localhost:5173',
    'https://your-app.vercel.app'  // Add your Vercel URL here
  ],
  credentials: true
}));
```

Then commit and push:
```bash
git add .
git commit -m "Update CORS for production"
git push
```

Render will auto-deploy the update!

---

## ✅ You're Done!

Visit your Vercel URL and test your app!

### Troubleshooting:
- **CORS Error?** → Update CORS in backend/server.js
- **API not working?** → Check VITE_API_URL in Vercel
- **Database error?** → Verify MongoDB connection string

### Free Tier Limits:
- ✅ Render: 750 hours/month (enough for 1 app 24/7)
- ✅ Vercel: Unlimited deployments
- ✅ MongoDB Atlas: 512MB storage

---

## Alternative: Railway (Even Easier!)

1. Go to [railway.app](https://railway.app)
2. Click "Deploy from GitHub"
3. Select your repo
4. Railway auto-detects everything
5. Add MongoDB from Railway
6. Done! 🎉

Railway gives you $5 free credit/month.
