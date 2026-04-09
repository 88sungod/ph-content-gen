# PH Ecommerce Content Generator
TikTok scripts + Shopee descriptions + Image hooks

## Deploy Steps (10 min)

### Step 1: Get Anthropic API Key
1. Go to https://console.anthropic.com
2. Click API Keys -> Create Key
3. Copy the key (starts with sk-ant-)

### Step 2: Deploy to Vercel
1. Go to https://vercel.com, login with GitHub
2. Click Add New Project
3. Import ph-content-gen repo
4. Click Deploy

### Step 3: Add API Key
1. Go to project Settings -> Environment Variables
2. Name: ANTHROPIC_API_KEY
3. Value: your sk-ant- key
4. Save, then Redeploy

## Cost
- Vercel: Free tier is enough
- Anthropic API: ~$0.01-0.02 per generation
