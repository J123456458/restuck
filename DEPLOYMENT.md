# EAT Dashboard - Netlify Deployment Guide

## Step-by-Step Deployment Instructions

### Prerequisites
- Git installed on your local machine
- Netlify account (free tier is sufficient)
- GitHub account (recommended for automatic deployments)

### Step 1: Push Your Code to GitHub

1. **Initialize Git Repository** (if not already done):
   ```bash
   git init
   ```

2. **Add all files to Git**:
   ```bash
   git add .
   ```

3. **Commit your changes**:
   ```bash
   git commit -m "Initial commit - EAT Dashboard"
   ```

4. **Create a new repository on GitHub**:
   - Go to [GitHub](https://github.com)
   - Click "New repository"
   - Give it a name (e.g., "eat-dashboard")
   - Keep it public or private as you prefer
   - Don't initialize with README (you already have one)

5. **Link your local repository to GitHub**:
   ```bash
   git remote add origin https://github.com/your-username/eat-dashboard.git
   git branch -M main
   git push -u origin main
   ```

### Step 2: Deploy to Netlify

#### Method 1: Connect GitHub Repository (Recommended)

1. **Sign in to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Sign up or log in

2. **Create a new site**:
   - Click "Add new site" → "Import an existing project"
   - Select "GitHub" as the provider
   - Authorize Netlify to access your GitHub account
   - Search for and select your "eat-dashboard" repository

3. **Configure build settings**:
   - **Build command**: `npm run build:netlify`
   - **Publish directory**: `.next`
   - **Node version**: `20` (or latest LTS)

4. **Environment Variables** (if needed):
   - Click "Advanced build settings"
   - Add any required environment variables

5. **Deploy the site**:
   - Click "Deploy site"
   - Netlify will automatically build and deploy your application

#### Method 2: Drag and Drop

1. **Build your project locally**:
   ```bash
   npm run build:netlify
   ```

2. **Compress the build output**:
   ```bash
   zip -r eat-dashboard.zip .next
   ```

3. **Upload to Netlify**:
   - Go to [Netlify](https://app.netlify.com/drop)
   - Drag and drop the `eat-dashboard.zip` file
   - Netlify will deploy it automatically

### Step 3: Configure Custom Domain (Optional)

1. **In Netlify dashboard**:
   - Go to "Site settings" → "Domain management"
   - Click "Add custom domain"
   - Enter your domain name

2. **Update DNS settings**:
   - Netlify will provide you with DNS records
   - Add these records to your domain registrar's DNS settings

### Step 4: Enable Automatic Deploys

1. **Configure Git hooks**:
   - In Netlify dashboard, go to "Build & deploy" → "Continuous Deployment"
   - Ensure "Build on commits" is enabled
   - You can set up branch-specific deployments if needed

2. **Test automatic deployment**:
   - Make a small change to your code
   - Commit and push to GitHub
   - Netlify should automatically rebuild and deploy

### Important Notes

#### Database Considerations
- Your current setup uses SQLite with Prisma
- For production deployment, consider:
  - Using a cloud database (PostgreSQL, MySQL)
  - Updating your `DATABASE_URL` environment variable in Netlify
  - Running `prisma migrate deploy` during build

#### Socket.IO Limitations
- Netlify doesn't support WebSocket connections in their standard plan
- Your Socket.IO functionality won't work on Netlify
- For real-time features, consider:
  - Using Netlify Functions with serverless WebSockets
  - Migrating to a different hosting provider that supports WebSockets
  - Using a third-party WebSocket service

#### Environment Variables
- Add any sensitive configuration as environment variables in Netlify:
  - Go to "Site settings" → "Environment variables"
  - Add variables like `DATABASE_URL`, `NEXTAUTH_SECRET`, etc.

#### Performance Optimization
- Enable Gzip compression in Netlify settings
- Set up caching headers for static assets
- Consider using Netlify's CDN for better performance

### Troubleshooting

#### Common Issues

1. **Build fails**:
   - Check the build logs in Netlify dashboard
   - Ensure all dependencies are properly installed
   - Verify the build command is correct

2. **Database connection issues**:
   - Ensure `DATABASE_URL` is set correctly
   - Check if Prisma client is generated during build

3. **Static files not found**:
   - Verify the publish directory is set to `.next`
   - Check if all static assets are properly referenced

4. **Socket.IO not working**:
   - This is expected on Netlify's standard plan
   - Consider alternative real-time solutions

### Alternative Deployment Options

If you need Socket.IO functionality, consider these alternatives:

1. **Vercel**: Better Next.js support with serverless functions
2. **Railway**: Full-stack deployment with database support
3. **DigitalOcean App Platform**: Comprehensive hosting solution
4. **AWS Amplify**: Scalable deployment with real-time features

### Support

If you encounter any issues:
- Check Netlify's documentation
- Review the build logs
- Ensure your local build works before deploying
- Consider reaching out to Netlify support for platform-specific issues