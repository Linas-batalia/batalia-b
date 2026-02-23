# Batalia Multiplayer Server - Deployment Guide

## Option 1: Railway (Recommended - Easiest)

### Steps:
1. Go to https://railway.app and sign up (use GitHub)
2. Click "New Project" → "Deploy from GitHub repo"
3. If you don't have this in GitHub yet:
   - Create a new GitHub repository
   - Push the `server` folder contents to it
4. Select your repository
5. Railway will auto-detect Node.js and deploy
6. Go to Settings → Networking → Generate Domain
7. Copy your URL (e.g., `https://batalia-server-production.up.railway.app`)

### Or Deploy via CLI:
```bash
npm install -g @railway/cli
railway login
railway init
railway up
railway domain
```

## Option 2: Render

### Steps:
1. Go to https://render.com and sign up
2. Click "New" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - Build Command: `npm install`
   - Start Command: `npm start`
5. Click "Create Web Service"
6. Copy your URL (e.g., `https://batalia-server.onrender.com`)

## Option 3: Fly.io

### Steps:
```bash
# Install flyctl
curl -L https://fly.io/install.sh | sh

# Login and deploy
fly auth login
fly launch
fly deploy
```

## Using the Server

Once deployed, copy your server URL and paste it in the game's "Server URL" field when creating or joining a room.

Example: `https://your-app-name.up.railway.app`

## Local Testing

```bash
cd server
npm install
npm start
# Server runs at http://localhost:3000
```

## Costs

- **Railway**: Free tier includes 500 hours/month (enough for hobby use)
- **Render**: Free tier sleeps after 15 min inactivity (wakes on request)
- **Fly.io**: Free tier includes 3 shared VMs
