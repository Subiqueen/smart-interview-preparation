# Deployment Guide - Placement Preparation Platform

## Prerequisites
- GitHub account
- MongoDB Atlas account (free tier)
- Your code pushed to GitHub

---

## Option 1: Vercel + Render (RECOMMENDED - FREE)

### Step 1: Setup MongoDB Atlas
1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create free cluster
3. Create database user
4. Whitelist all IPs (0.0.0.0/0)
5. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/placement-prep`

### Step 2: Deploy Backend to Render
1. Go to [render.com](https://render.com) and sign up
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name**: placement-prep-backend
   - **Root Directory**: `backend`
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
5. Add Environment Variables:
   ```
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key_here_make_it_long_and_random
   PORT=5000
   NODE_ENV=production
   ```
6. Click "Create Web Service"
7. Copy your backend URL (e.g., `https://placement-prep-backend.onrender.com`)

### Step 3: Update Frontend API URL
1. Open `frontend/src/pages/` files
2. Replace `http://localhost:5000` with your Render backend URL
3. Or create `frontend/.env`:
   ```
   VITE_API_URL=https://your-backend-url.onrender.com
   ```
4. Update axios calls to use `import.meta.env.VITE_API_URL`

### Step 4: Deploy Frontend to Vercel
1. Go to [vercel.com](https://vercel.com) and sign up
2. Click "Add New" → "Project"
3. Import your GitHub repository
4. Configure:
   - **Framework Preset**: Vite
   - **Root Directory**: `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
5. Add Environment Variable:
   ```
   VITE_API_URL=https://your-backend-url.onrender.com
   ```
6. Click "Deploy"
7. Your app will be live at `https://your-app.vercel.app`

---

## Option 2: Railway (EASIEST - ALL IN ONE)

### Step 1: Deploy to Railway
1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub
3. Click "New Project" → "Deploy from GitHub repo"
4. Select your repository
5. Railway will detect both frontend and backend

### Step 2: Add MongoDB
1. In Railway dashboard, click "New"
2. Select "Database" → "Add MongoDB"
3. Copy the connection string

### Step 3: Configure Services
**Backend Service:**
- Add environment variables:
  ```
  MONGODB_URI=your_railway_mongodb_url
  JWT_SECRET=your_secret_key
  PORT=5000
  ```

**Frontend Service:**
- Add environment variable:
  ```
  VITE_API_URL=https://your-backend.railway.app
  ```

### Step 4: Deploy
- Railway automatically deploys on every git push
- Get your URLs from Railway dashboard

---

## Option 3: Netlify + Render

### Backend (Render)
- Same as Option 1, Step 2

### Frontend (Netlify)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your `frontend/dist` folder after running `npm run build`
3. Or connect GitHub for automatic deployments
4. Add environment variables in Netlify dashboard

---

## Option 4: Heroku (Traditional)

### Step 1: Install Heroku CLI
```bash
npm install -g heroku
heroku login
```

### Step 2: Deploy Backend
```bash
cd backend
heroku create placement-prep-backend
heroku config:set MONGODB_URI=your_mongodb_uri
heroku config:set JWT_SECRET=your_secret
git init
git add .
git commit -m "Deploy backend"
git push heroku main
```

### Step 3: Deploy Frontend
```bash
cd frontend
heroku create placement-prep-frontend
heroku config:set VITE_API_URL=https://placement-prep-backend.herokuapp.com
git init
git add .
git commit -m "Deploy frontend"
git push heroku main
```

---

## Important: Update CORS Settings

In `backend/server.js`, update CORS to allow your frontend domain:

```javascript
app.use(cors({
  origin: [
    'http://localhost:5173',
    'https://your-app.vercel.app',
    'https://your-app.netlify.app',
    'https://your-app.railway.app'
  ],
  credentials: true
}));
```

---

## Environment Variables Needed

### Backend (.env)
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/placement-prep
JWT_SECRET=your_very_long_random_secret_key_here
PORT=5000
NODE_ENV=production
OPENAI_API_KEY=your_openai_key (optional)
```

### Frontend (.env)
```
VITE_API_URL=https://your-backend-url.com
```

---

## Testing Your Deployment

1. Visit your frontend URL
2. Register a new account
3. Upload a resume
4. Test all features
5. Check browser console for errors
6. Check backend logs for issues

---

## Troubleshooting

### CORS Errors
- Add your frontend domain to CORS whitelist in backend

### 404 Errors
- Check API URL is correct in frontend
- Verify backend routes are working

### Database Connection Failed
- Check MongoDB Atlas IP whitelist (use 0.0.0.0/0)
- Verify connection string is correct
- Check database user permissions

### Build Failures
- Run `npm install` in both directories
- Check for missing dependencies
- Verify Node version compatibility

---

## Cost Breakdown

### FREE Tier Limits:
- **Vercel**: Unlimited deployments, 100GB bandwidth
- **Render**: 750 hours/month (enough for 1 app)
- **Railway**: $5 free credit/month
- **MongoDB Atlas**: 512MB storage (free forever)
- **Netlify**: 100GB bandwidth, 300 build minutes

### Recommended for Production:
- **Vercel Pro**: $20/month
- **Render Standard**: $7/month
- **MongoDB Atlas M10**: $0.08/hour (~$57/month)

---

## Next Steps After Deployment

1. Set up custom domain (optional)
2. Enable HTTPS (automatic on most platforms)
3. Set up monitoring and error tracking
4. Configure automatic backups for MongoDB
5. Add analytics (Google Analytics, etc.)
6. Set up CI/CD pipeline

---

## Quick Start (Recommended Path)

1. **Push to GitHub** (if not already done)
2. **Deploy Backend to Render** (15 minutes)
3. **Deploy Frontend to Vercel** (10 minutes)
4. **Test Everything** (5 minutes)

Total time: ~30 minutes to go live! 🚀
