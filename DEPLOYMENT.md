# Watchtower API - Render Deployment Guide

This guide walks you through deploying the Watchtower API to Render.com using Docker.

## Prerequisites

1. **GitHub Repository**: Your code should be in a GitHub repository
2. **Render Account**: Sign up at [render.com](https://render.com)
3. **Environment Variables Ready**:
   - `SUPABASE_URL` - Your Supabase project URL
   - `SUPABASE_KEY` - Your Supabase service role key (keep secret!)
   - `GOOGLE_PAGESPEED_API_KEY` - Your Google PageSpeed Insights API key (keep secret!)

## Deployment Methods

### Method 1: Using render.yaml (Recommended)

1. **Push to GitHub**:
   ```bash
   git add Dockerfile .dockerignore render.yaml
   git commit -m "Add Render deployment configuration"
   git push origin main
   ```

2. **Connect to Render**:
   - Go to [render.com/dashboard](https://dashboard.render.com/)
   - Click **"New +"** → **"Blueprint"**
   - Connect your GitHub repository
   - Select the repository containing your code
   - Render will automatically detect `render.yaml`

3. **Configure Environment Variables**:
   - In the Render dashboard, go to your service
   - Navigate to **"Environment"** tab
   - Add the following secret environment variables:
     - `SUPABASE_URL` = `your-supabase-project-url`
     - `SUPABASE_KEY` = `your-service-role-key`
     - `GOOGLE_PAGESPEED_API_KEY` = `your-api-key`

4. **Deploy**:
   - Click **"Apply"** or **"Create Resources"**
   - Render will build and deploy your Docker container
   - Wait for the build to complete (~3-5 minutes)

### Method 2: Manual Deployment

1. **Create New Web Service**:
   - Go to [render.com/dashboard](https://dashboard.render.com/)
   - Click **"New +"** → **"Web Service"**
   - Connect your GitHub repository

2. **Configure Service**:
   - **Name**: `watchtower-api`
   - **Environment**: `Docker`
   - **Region**: Choose closest to your users (e.g., Oregon)
   - **Branch**: `main`
   - **Dockerfile Path**: `./Dockerfile`
   - **Docker Context**: `.`

3. **Choose Plan**:
   - **Free**: $0/month (spins down after inactivity)
   - **Starter**: $7/month (always on, better performance)
   - **Standard**: $25/month (production workloads)

4. **Environment Variables** (same as Method 1):
   - Add `SUPABASE_URL`
   - Add `SUPABASE_KEY` (mark as secret)
   - Add `GOOGLE_PAGESPEED_API_KEY` (mark as secret)
   - Optional: `API_V1_STR=/api/v1`
   - Optional: `MAX_CONCURRENT_SCANS=1`

5. **Deploy**:
   - Click **"Create Web Service"**
   - Render will build and deploy

## Post-Deployment

### 1. Verify Deployment

Once deployed, test your API:

```bash
# Replace with your Render URL
curl https://watchtower-api.onrender.com/health

# Should return:
# {"status":"healthy","version":"1.0.0"}
```

### 2. Test API Endpoints

```bash
# Get statistics
curl https://watchtower-api.onrender.com/api/v1/stats/summary

# Get leaderboard
curl https://watchtower-api.onrender.com/api/v1/leaderboard/
```

### 3. View API Documentation

Visit: `https://your-service-name.onrender.com/docs`

### 4. Configure Custom Domain (Optional)

1. In Render dashboard, go to your service
2. Navigate to **"Settings"** → **"Custom Domains"**
3. Add your domain (e.g., `api.watchtower.gov.pk`)
4. Update DNS records as instructed

## Monitoring

### View Logs

In Render dashboard:
- Go to your service
- Click **"Logs"** tab
- View real-time application logs

### Health Checks

Render automatically monitors `/health` endpoint:
- **Healthy**: Service is responding correctly
- **Unhealthy**: Render will restart the container

### Metrics

View in Render dashboard:
- CPU usage
- Memory usage
- Request counts
- Response times

## Scheduled Scans

The scheduler runs automatically in the deployed container:
- Weekly scans: Every Sunday at 2:00 AM UTC
- No additional configuration needed
- Monitor via logs

## Environment Variables Reference

| Variable | Required | Description |
|----------|----------|-------------|
| `SUPABASE_URL` | ✅ | Supabase project URL |
| `SUPABASE_KEY` | ✅ | Supabase service role key (secret) |
| `GOOGLE_PAGESPEED_API_KEY` | ✅ | Google PageSpeed API key (secret) |
| `API_V1_STR` | ⚠️ | API prefix (default: `/api/v1`) |
| `MAX_CONCURRENT_SCANS` | ⚠️ | Max concurrent scans (default: `1`) |
| `PORT` | ⚠️ | Port to run on (Render sets automatically) |

## Troubleshooting

### Build Fails

**Error**: `Poetry installation failed`
- Check Poetry version in Dockerfile matches `poetry.lock`
- Ensure `pyproject.toml` and `poetry.lock` are committed

**Error**: `Module not found`
- Verify all dependencies are in `pyproject.toml`
- Run `poetry lock` locally and commit changes

### Runtime Errors

**Error**: `Connection refused to Supabase`
- Verify `SUPABASE_URL` is correct
- Check `SUPABASE_KEY` has proper permissions
- Ensure Supabase project is active

**Error**: `PageSpeed API quota exceeded`
- Check API key is valid
- Monitor quota at [Google Cloud Console](https://console.cloud.google.com)
- Consider rate limiting or caching

### Service Unhealthy

1. Check logs for errors
2. Verify `/health` endpoint responds
3. Restart service manually
4. Check resource usage (upgrade plan if needed)

## Scaling

### Free Tier Limitations

- Spins down after 15 minutes of inactivity
- First request after spin-down takes ~30 seconds
- 750 hours/month free

### Upgrading

To handle more traffic:
1. Upgrade to **Starter** ($7/month) for always-on
2. Use **Standard** ($25/month) for production
3. Enable **autoscaling** for high traffic

## Security

### Environment Variables

- Always mark secrets as **"secret"** in Render
- Never commit `.env` files with real credentials
- Rotate API keys periodically

### HTTPS

- Render provides free SSL certificates
- All traffic is automatically HTTPS
- Custom domains also get free SSL

### Database Security

- Use Supabase RLS (Row Level Security)
- Service role key should only be in backend
- Never expose service role key to frontend

## CI/CD

### Auto-Deploy on Push

Render automatically deploys when you push to main:

```bash
git add .
git commit -m "Update API"
git push origin main
# Render will automatically deploy
```

### Manual Deploy

In Render dashboard:
- Go to your service
- Click **"Manual Deploy"** → **"Deploy latest commit"**

### Rollback

If deployment fails:
- Go to **"Events"** tab
- Find previous successful deployment
- Click **"Rollback to this version"**

## Cost Estimates

### Free Tier
- **Cost**: $0/month
- **Best for**: Testing, development
- **Limitations**: Spins down after inactivity

### Starter Plan
- **Cost**: $7/month
- **Best for**: Small production apps
- **Features**: Always on, 512 MB RAM, 0.5 CPU

### Standard Plan
- **Cost**: $25/month
- **Best for**: Production with traffic
- **Features**: 2 GB RAM, 1 CPU, better performance

## Support

- **Render Docs**: [render.com/docs](https://render.com/docs)
- **Community**: [community.render.com](https://community.render.com)
- **GitHub Issues**: Report bugs in your repository

## Next Steps

1. ✅ Deploy to Render
2. ✅ Test all endpoints
3. ✅ Configure custom domain (optional)
4. ✅ Set up monitoring/alerts
5. ✅ Deploy frontend (separate service)
6. ✅ Update frontend API URL to point to Render
