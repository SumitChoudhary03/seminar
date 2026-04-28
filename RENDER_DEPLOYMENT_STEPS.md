# Deploy JobShield AI to Render - Step by Step

## Prerequisites
- GitHub account with your code pushed (✅ Already done)
- Render account (FREE)
- MongoDB URI from MongoDB Atlas (✅ You have this)

---

## STEP 1: Create Render Account

1. Go to https://render.com
2. Click **"Sign Up"**
3. Choose **"Sign up with GitHub"**
4. Authorize Render to access your GitHub
5. Verify your email
6. ✅ Account created!

---

## STEP 2: Deploy Backend API

### 2.1 Create Web Service

1. Go to https://dashboard.render.com
2. Click **"+ New +"** → Select **"Web Service"**
3. Click **"Connect a repository"**

### 2.2 Connect GitHub Repository

1. Search for: **tanishajaiswal7/fakejob**
2. Click **"Connect"**
3. ✅ Repository connected!

### 2.3 Configure Backend Settings

Fill in these values:

| Field | Value |
|-------|-------|
| **Name** | jobshield-ai-backend |
| **Environment** | Node |
| **Region** | Choose closest to you (Singapore/India) |
| **Branch** | main |
| **Build Command** | `cd server && npm install` |
| **Start Command** | `cd server && npm start` |
| **Plan** | Free (or Standard $7/mo for reliability) |

### 2.4 Add Environment Variables

Click **"Add Environment Variable"** and add these:

```
PORT = 5000
MONGODB_URI = mongodb+srv://username:password@cluster.mongodb.net/fake_job_detector
JWT_SECRET = your_random_secret_key_here
NODE_ENV = production
CORS_ORIGIN = https://jobshield-ai.vercel.app
```

**To get MONGODB_URI:**
1. Go to MongoDB Atlas
2. Click "Connect"
3. Copy connection string
4. Replace `<password>` with your database password
5. Paste into Render

### 2.5 Deploy

1. Scroll down
2. Click **"Create Web Service"**
3. ⏳ Wait 3-5 minutes for deployment
4. You'll see **"Live"** when done
5. Copy the URL (e.g., `https://jobshield-ai-backend.onrender.com`)

✅ **Backend is live!**

---

## STEP 3: Deploy AI Service

### 3.1 Create Another Web Service

1. Go back: https://dashboard.render.com
2. Click **"+ New +"** → **"Web Service"**
3. Click **"Connect a repository"**
4. Search: **tanishajaiswal7/fakejob**
5. Click **"Connect"**

### 3.2 Configure AI Service

| Field | Value |
|-------|-------|
| **Name** | jobshield-ai-service |
| **Environment** | Python 3 |
| **Region** | Same as backend |
| **Branch** | main |
| **Build Command** | `cd ai-service && pip install -r requirements.txt` |
| **Start Command** | `cd ai-service && python app.py` |
| **Plan** | Free |

### 3.3 Add Environment Variables

```
FLASK_ENV = production
PORT = 5000
```

### 3.4 Deploy

1. Click **"Create Web Service"**
2. ⏳ Wait 3-5 minutes
3. Copy the URL (e.g., `https://jobshield-ai-service.onrender.com`)

✅ **AI Service is live!**

---

## STEP 4: Deploy Frontend to Vercel

### 4.1 Go to Vercel

1. Open https://vercel.com
2. Click **"Sign Up"** → **"Continue with GitHub"**
3. Authorize Vercel

### 4.2 Import Project

1. Click **"Add New..."** → **"Project"**
2. Click **"Import Git Repository"**
3. Search: **tanishajaiswal7/fakejob**
4. Click **"Import"**

### 4.3 Configure Frontend

1. **Framework Preset**: Select **"Vite"**
2. **Root Directory**: Change to **"client"**
3. **Build Command**: Keep default
4. **Output Directory**: Keep as `dist`

### 4.4 Add Environment Variables

Click **"Environment Variables"** and add:

```
VITE_API_URL = https://jobshield-ai-backend.onrender.com/api
```

(Replace with your actual backend URL from Step 2.5)

### 4.5 Deploy

1. Click **"Deploy"**
2. ⏳ Wait 2-3 minutes
3. You'll see **"Congratulations!"**
4. Copy your frontend URL (e.g., `https://jobshield-ai.vercel.app`)

✅ **Frontend is live!**

---

## STEP 5: Add Custom Domain (Optional - $10/year)

### 5.1 Buy Domain

1. Go to https://namecheap.com or https://godaddy.com
2. Search for: **jobshieldai.com**
3. Buy for 1 year ($10-12)
4. ✅ Domain purchased!

### 5.2 Point to Vercel

1. In Vercel Dashboard
2. Go to **Settings** → **Domains**
3. Click **"Add Domain"**
4. Enter your domain name
5. Follow DNS instructions
6. Update nameservers in your domain provider

✅ **Custom domain active in 24 hours!**

---

## STEP 6: Test Everything

### 6.1 Test Frontend
```
Open: https://jobshield-ai.vercel.app
```

### 6.2 Login
```
Email: tanisha7@gmail.com
Password: Tanisha@7
```

### 6.3 Test Analysis
1. Go to **"Analyze"** page
2. Fill in a test job posting
3. Click **"Analyze Job Offer"**
4. Should show risk score & red flags

### 6.4 Test History
1. Click **"History"**
2. Should see all analyses
3. Data should be persistent

### 6.5 Test API Health

```
Open: https://jobshield-ai-backend.onrender.com/api/health
```

You should see:
```json
{"success":true,"message":"API is healthy"}
```

✅ **Everything working!**

---

## FINAL DEPLOYMENT CHECKLIST

- [ ] Backend deployed on Render
- [ ] AI Service deployed on Render
- [ ] Frontend deployed on Vercel
- [ ] Environment variables set correctly
- [ ] Login works
- [ ] Analysis form works
- [ ] History page shows data
- [ ] API health check passes
- [ ] No errors in browser console (F12)
- [ ] No errors in Render logs

---

## DEPLOYMENT SUMMARY

| Component | Platform | URL | Cost |
|-----------|----------|-----|------|
| **Frontend** | Vercel | https://jobshield-ai.vercel.app | FREE |
| **Backend** | Render | https://jobshield-ai-backend.onrender.com | FREE* |
| **AI Service** | Render | https://jobshield-ai-service.onrender.com | FREE* |
| **Database** | MongoDB Atlas | Cloud | FREE (512MB) |
| **Custom Domain** | Namecheap | jobshieldai.com | $10-12/year |

*Free tier has limitations (sleeps after 15 min inactivity). Upgrade to paid ($7/mo) for always-on.

---

## IMPORTANT NOTES

### If Backend/AI Sleeps (Free Tier)
- Services go to sleep after 15 minutes without requests
- First request takes 30 seconds to wake
- **Solution:** Upgrade to Paid tier ($7/mo each) for always-on

### To Keep Services Awake (FREE)
Use UptimeRobot or similar:
1. Go to https://uptimerobot.com
2. Create account
3. Monitor URLs every 5 minutes
4. Services stay awake

### MongoDB Atlas IP Whitelist
Make sure your IP is whitelisted:
1. MongoDB Dashboard
2. Network Access
3. Add 0.0.0.0/0 (allows all IPs - for production use specific IP)

---

## MONITORING & LOGS

### View Backend Logs
1. Render Dashboard → jobshield-ai-backend
2. Click **"Logs"** tab
3. Watch real-time logs
4. Check for errors

### View AI Service Logs
1. Render Dashboard → jobshield-ai-service
2. Click **"Logs"** tab
3. Check for errors

### View Frontend Deployments
1. Vercel Dashboard → jobshield-ai
2. Click any deployment
3. See build logs and errors

---

## TROUBLESHOOTING

| Problem | Solution |
|---------|----------|
| Backend won't start | Check MongoDB URI in env vars, check logs |
| Frontend shows blank page | Check VITE_API_URL, open browser console (F12) |
| Login fails | Backend not running, check health endpoint |
| Analysis button does nothing | API URL wrong, check network tab (F12) |
| Services go to sleep | Upgrade to paid tier or use UptimeRobot |
| 502 Bad Gateway | Service crashed, check logs, restart |

---

## SHARING WITH TEACHER

Your live URLs are:
```
Frontend: https://jobshield-ai.vercel.app
Backend: https://jobshield-ai-backend.onrender.com
GitHub: https://github.com/tanishajaiswal7/fakejob
```

Your teacher can access the website directly without installing anything!

---

## NEXT STEPS

1. ✅ Deploy backend (Step 2)
2. ✅ Deploy AI service (Step 3)
3. ✅ Deploy frontend (Step 4)
4. ✅ Test everything (Step 6)
5. ✅ Share URLs with teacher

**Estimated time: 15-20 minutes**

---
