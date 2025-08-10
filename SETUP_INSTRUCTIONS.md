# Setup Instructions for GitHub Privacy Policy

## After creating the repository on GitHub.com, run these commands:

```bash
# Navigate to the privacy policy directory
cd /Users/kmoore/Development/Buddyframe/buddy-privacy-policy

# Add your GitHub repository as remote (replace YOUR_USERNAME with your actual GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/buddy-privacy-policy.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Then Enable GitHub Pages:

1. Go to your repository on GitHub: https://github.com/YOUR_USERNAME/buddy-privacy-policy
2. Click on **Settings** tab
3. Scroll down to **Pages** section
4. Under **Source**, select **"Deploy from a branch"**
5. Choose **"main"** branch and **"/ (root)"** folder
6. Click **Save**

## Your privacy policy will be available at:
`https://YOUR_USERNAME.github.io/buddy-privacy-policy`

## For Google Play Console:
Use this URL in your app listing's privacy policy field.

## Test the URL:
After setup, visit the URL to make sure your privacy policy loads correctly.