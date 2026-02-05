# 📊 Data Analytics Portfolio

A modern, responsive portfolio website showcasing data analytics projects, skills, and certifications.

## 🚀 Quick Start

### Option 1: Open Locally
1. Open `index.html` in your web browser
2. That's it! No server needed for local viewing

### Option 2: Deploy to GitHub Pages (Free Hosting)

#### Step 1: Create GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click "New Repository"
3. Name it: `yourusername.github.io` (replace with your actual username)
4. Make it **Public**
5. Click "Create Repository"

#### Step 2: Upload Your Files
**Via GitHub Web:**
1. Click "Upload files"
2. Drag all your portfolio files
3. Commit changes

**Via Git Command Line:**
```bash
cd c:\Users\hp\OneDrive\Desktop\poartfolio
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

#### Step 3: Enable GitHub Pages
1. Go to repository **Settings**
2. Click **Pages** in sidebar
3. Under "Source", select **main** branch
4. Click **Save**
5. Wait 2-5 minutes

#### Step 4: Access Your Site
Your site will be live at: `https://yourusername.github.io`

## 📁 Folder Structure

```
portfolio/
│
├── index.html              # Main HTML file
├── css/
│   ├── style.css          # Main stylesheet
│   └── responsive.css     # Mobile responsiveness
├── js/
│   └── script.js          # Interactive features
├── assets/
│   ├── images/            # Profile & project images
│   │   ├── profile.jpg    # Your professional photo
│   │   ├── about.jpg      # About section image
│   │   ├── project1.jpg   # Project screenshots
│   │   ├── project2.jpg
│   │   └── ...
│   └── resume/
│       └── resume.pdf     # Your resume PDF
└── README.md              # This file
```

## 🎨 Customization Guide

### 1. Add Your Information

Open `index.html` and replace:

- **Line 8**: Update the page title
- **Line 28**: Replace "YourName" with your name
- **Line 45-50**: Update name and tagline
- **Line 52-55**: Write your description
- **Line 60-70**: Update social media links
- **Section: About Me**: Add your background
- **Section: Skills**: Update your skill levels
- **Section: Projects**: Add your actual projects
- **Section: Certifications**: List your certificates
- **Section: Contact**: Update contact details

### 2. Add Your Images

#### Profile Photo:
1. Take/use a professional headshot
2. Compress it to <200KB using [TinyPNG](https://tinypng.com)
3. Save as `assets/images/profile.jpg`

#### Project Screenshots:
1. Take screenshots of your dashboards/projects
2. Compress to <300KB each
3. Save as `project1.jpg`, `project2.jpg`, etc. in `assets/images/`

#### Resume:
1. Save your resume as PDF
2. Place in `assets/resume/resume.pdf`

**Quick Image Creation:**
- Use [Unsplash](https://unsplash.com) for placeholder images
- Use [Canva](https://canva.com) to create project mockups
- Use screenshot tools for actual project images

### 3. Update Colors (Optional)

Edit `css/style.css` starting at line 2:

```css
:root {
    --primary-color: #3b82f6;     /* Change to your preferred color */
    --secondary-color: #8b5cf6;   /* Accent color */
    --accent-color: #f59e0b;      /* Highlight color */
}
```

**Color Palette Generators:**
- [Coolors.co](https://coolors.co)
- [Adobe Color](https://color.adobe.com)

### 4. Change Fonts

In `index.html` (lines 13-14), replace the Google Fonts URL with your preferred fonts.

**Recommended Font Combos:**
- **Modern**: Inter + Poppins
- **Professional**: Roboto + Open Sans
- **Tech**: JetBrains Mono + Inter
- **Creative**: Montserrat + Lato

## ✨ Features Included

✅ **Fully Responsive** - Works on desktop, tablet, mobile  
✅ **Dark Mode Toggle** - Switch between light/dark themes  
✅ **Smooth Animations** - Fade-in effects, hover states  
✅ **Typing Animation** - Animated hero section tagline  
✅ **Progress Bars** - Animated skill indicators  
✅ **Interactive Particles** - Animated background effect  
✅ **Project Cards** - Hover effects and overlays  
✅ **Flip Cards** - 3D certification cards  
✅ **Contact Form** - Ready for backend integration  
✅ **SEO Optimized** - Meta tags included  
✅ **Fast Loading** - Optimized performance  

## 🛠️ Optional Enhancements

### Add Contact Form Backend
Replace form action in `index.html` with [FormSpree](https://formspree.io):

```html
<form action="https://formspree.io/f/your-form-id" method="POST">
```

### Add Google Analytics
Add before `</head>` in `index.html`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
```

### Custom Domain
1. Buy domain from Namecheap, GoDaddy, etc.
2. Create `CNAME` file in root with your domain name
3. Configure DNS settings in domain provider
4. Update GitHub Pages settings

## 📱 Testing Checklist

Before deploying:

- [ ] Replace all placeholder text with your information
- [ ] Add your actual images
- [ ] Upload your resume PDF
- [ ] Update social media links
- [ ] Test on mobile (Chrome DevTools)
- [ ] Check all navigation links work
- [ ] Verify all external links open in new tab
- [ ] Test dark mode toggle
- [ ] Compress all images
- [ ] Check spelling and grammar

## 🔧 Troubleshooting

**Images not showing?**
- Check file paths are correct
- Ensure images are in `assets/images/` folder
- Check file extensions match (.jpg, .png, etc.)

**GitHub Pages not working?**
- Wait 5 minutes after initial deployment
- Check repository name is `username.github.io`
- Verify repository is public
- Check Pages settings in repository

**Animations not working?**
- Ensure JavaScript is enabled
- Check browser console for errors (F12)
- Clear browser cache

**Mobile responsiveness issues?**
- Test in Chrome DevTools mobile view
- Check `responsive.css` is linked correctly

## 📚 Resources

**Free Stock Photos:**
- [Unsplash](https://unsplash.com)
- [Pexels](https://pexels.com)

**Icons:**
- [Font Awesome](https://fontawesome.com)
- [Heroicons](https://heroicons.com)

**Image Compression:**
- [TinyPNG](https://tinypng.com)
- [Squoosh](https://squoosh.app)

**Design Inspiration:**
- [Dribbble](https://dribbble.com/search/portfolio)
- [Awwwards](https://awwwards.com)

## 📄 License

Free to use and modify for personal portfolio purposes.

## 🤝 Support

For questions or issues:
1. Check the Troubleshooting section above
2. Google the specific error message
3. Ask on [Stack Overflow](https://stackoverflow.com)

---

**Built with ❤️ using HTML, CSS, and Vanilla JavaScript**

Good luck with your job search! 🚀
