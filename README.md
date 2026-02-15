# GitHub CLI Showcase

A comprehensive demonstration of GitHub CLI connector capabilities, featuring repository management, automation, and deployment workflows.

## 🌐 Live Website

**Default URL**: https://miai-74.github.io/github-cli-showcase/  
**Custom Domain**: Configure your own domain using the instructions below

## 🚀 Features

- **Interactive Showcase**: Full-featured landing page demonstrating GitHub CLI capabilities
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Professional gradient design with smooth animations
- **Code Examples**: Ready-to-use commands for common GitHub operations
- **Custom Domain Ready**: Pre-configured for easy custom domain setup

## 📦 Repository Contents

```
├── index.html          # Main website page
├── styles.css          # Responsive CSS styling
├── CNAME              # Custom domain configuration
└── README.md          # This file
```

## 🔧 Custom Domain Setup

### Step 1: Update CNAME File

Edit the `CNAME` file and replace `github-cli-demo.example.com` with your actual domain:

```
yourdomain.com
```

Or for a subdomain:

```
subdomain.yourdomain.com
```

### Step 2: Configure DNS Records

Add one of the following DNS records at your domain registrar:

#### Option A: Apex Domain (yourdomain.com)

Add **A records** pointing to GitHub Pages IPs:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

#### Option B: Subdomain (www.yourdomain.com or subdomain.yourdomain.com)

Add a **CNAME record**:

```
Type: CNAME
Name: www (or your subdomain)
Value: miai-74.github.io
```

### Step 3: Enable HTTPS

1. Go to repository Settings → Pages
2. Check "Enforce HTTPS" (available after DNS propagation)
3. Wait for SSL certificate provisioning (automatic, takes a few minutes)

### Step 4: Verify Deployment

- DNS changes can take 24-48 hours to propagate
- Check status: `dig yourdomain.com` or `nslookup yourdomain.com`
- Verify HTTPS: Visit `https://yourdomain.com`

## 🛠️ Local Development

To run locally:

```bash
# Clone the repository
gh repo clone MiAI-74/github-cli-showcase

# Navigate to directory
cd github-cli-showcase

# Open in browser
open index.html
# or
python3 -m http.server 8000
```

## 📝 GitHub CLI Commands Used

### Create Repository
```bash
gh repo create github-cli-showcase --public --description "GitHub CLI Connector - Capabilities Showcase & Demo" --clone
```

### View Repository
```bash
gh repo view MiAI-74/github-cli-showcase
```

### Deploy to GitHub Pages
```bash
# Create gh-pages branch
git checkout -b gh-pages

# Push to GitHub
git push -u origin gh-pages
```

## 🌟 GitHub CLI Capabilities Demonstrated

1. **Repository Management**
   - Create, clone, and manage repositories
   - View repository details and statistics

2. **Branch Operations**
   - Create and switch branches
   - Push to remote branches

3. **GitHub Pages Deployment**
   - Automated static site hosting
   - Custom domain configuration

4. **API Access**
   - Direct GitHub API queries
   - JSON data extraction

## 📚 Resources

- [GitHub CLI Documentation](https://cli.github.com/)
- [GitHub Pages Documentation](https://docs.github.com/pages)
- [Custom Domain Setup Guide](https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site)

## 🤝 Contributing

This is a demonstration repository. Feel free to fork and customize for your own use.

## 📄 License

MIT License - Feel free to use this code for your own projects.

## 👤 Author

Created with GitHub CLI Connector  
Repository: [MiAI-74/github-cli-showcase](https://github.com/MiAI-74/github-cli-showcase)

---

**Note**: Replace `github-cli-demo.example.com` in the CNAME file with your actual domain before deployment.
