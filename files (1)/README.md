# 🎊 2026 with AYMEN - New Year Proposal Website

A beautiful, modern, and interactive website featuring a personalized new year proposal system with certificate generation.

## ✨ Features

### Page 1: Login Page
- ✅ Modern glassmorphism design with animated gradient background
- ✅ Smooth form validation with error messages
- ✅ Responsive design for all devices
- ✅ Floating particle animations
- ✅ Accessibility features (ARIA labels, keyboard navigation)

### Page 2: Proposal Page
- ✅ Personalized greeting using user's name
- ✅ Engaging 2026 proposal with AYMEN
- ✅ Beautiful animations and decorative elements
- ✅ Two action buttons (Accept/Decline)
- ✅ Festive theme with hearts and stars

### Page 3: Certificate Page
- ✅ Professional, printable certificate design
- ✅ Personalized with user's full name
- ✅ Official-looking with decorative borders
- ✅ Download certificate as PNG image
- ✅ Share functionality with Web Share API fallback
- ✅ Confetti celebration animation
- ✅ Restart option

## 🚀 Quick Start

### Option 1: Direct Open (Simplest)
1. Download the `index.html` file
2. Double-click to open in your browser
3. That's it! No server required.

### Option 2: Deploy to GitHub Pages (Recommended)

#### Step 1: Create GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon → "New repository"
3. Name it: `2026-with-aymen` (or any name you prefer)
4. Make it Public
5. Click "Create repository"

#### Step 2: Upload Your File
1. On your repository page, click "Add file" → "Upload files"
2. Drag and drop `index.html` or click to browse
3. Commit the changes

#### Step 3: Enable GitHub Pages
1. Go to repository "Settings"
2. Scroll to "Pages" in the left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Wait 1-2 minutes for deployment

#### Step 4: Access Your Website
Your site will be live at: `https://YOUR-USERNAME.github.io/2026-with-aymen/`

### Option 3: Deploy to Netlify

#### Drag & Drop Method:
1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag and drop your `index.html` file
3. Get instant live URL!

#### Full Deployment:
1. Create account on [Netlify](https://netlify.com)
2. Click "Add new site" → "Deploy manually"
3. Drag your file or folder
4. Get custom domain (free)

### Option 4: Deploy to Vercel
1. Sign up at [Vercel](https://vercel.com)
2. Click "New Project"
3. Import your GitHub repository OR upload files
4. Click "Deploy"
5. Get instant live URL!

## 📱 Browser Compatibility

Tested and working on:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Customization Guide

### Change Colors
Edit the CSS variables in the `<style>` section:

```css
:root {
    --primary: #FF6B9D;        /* Main pink color */
    --secondary: #FFC371;       /* Orange/gold accent */
    --accent: #C96DD8;          /* Purple accent */
    --bg-start: #FFF5F7;        /* Background gradient start */
    --bg-end: #FFE6F0;          /* Background gradient end */
}
```

### Change Fonts
Replace the Google Fonts link in the `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=YOUR-FONT&display=swap" rel="stylesheet">
```

Then update CSS variables:
```css
--font-display: 'YourDisplayFont', serif;
--font-body: 'YourBodyFont', sans-serif;
```

### Modify Text Content
Search and replace in the HTML:
- "AYMEN" → Your name
- "2026" → Any year
- Proposal text in the proposal section
- Certificate text in the certificate section

### Adjust Animations
Modify animation durations and timing functions:

```css
/* Find these @keyframes rules and adjust */
@keyframes float { /* Particle floating speed */ }
@keyframes rise { /* Particle rise speed */ }
@keyframes pulse { /* Text pulsing */ }
```

## 🛠️ Technical Details

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Modern features (Grid, Flexbox, Custom Properties, Animations)
- **Vanilla JavaScript**: No dependencies for core functionality
- **Local Storage API**: Persist user data
- **Web Share API**: Native sharing capability
- **html2canvas**: Certificate download (loaded dynamically)

### File Structure
```
2026-with-aymen/
├── index.html          # Complete website (all-in-one file)
└── README.md          # This file
```

### Performance Features
- ✅ Single HTML file - fast loading
- ✅ Embedded CSS/JS - no external requests (except fonts)
- ✅ Optimized animations - GPU accelerated
- ✅ Lazy loading - html2canvas loads only when needed
- ✅ Local storage - instant data persistence

### Accessibility Features
- ✅ Semantic HTML5 elements
- ✅ ARIA labels and roles
- ✅ Keyboard navigation support
- ✅ Focus indicators
- ✅ Screen reader friendly
- ✅ Reduced motion support

## 📖 User Guide

### For Users:

1. **Enter Your Name**
   - Fill in your first and last name
   - Click "Continue to Your Invitation"

2. **Read the Proposal**
   - See your personalized greeting
   - Decide: Accept or Decline

3. **Get Your Certificate**
   - If you accept, see your official certificate
   - Download it as an image
   - Share it on social media
   - Print it for physical copy

### For Developers:

#### Extend Functionality
```javascript
// Add custom validation
formValidator.addRule('email', (value) => {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
});

// Add new page
const newPage = document.createElement('section');
newPage.id = 'customPage';
newPage.className = 'page hidden';
document.querySelector('.app-container').appendChild(newPage);

// Navigate to new page
pageManager.pages.custom = newPage;
pageManager.show('custom');
```

#### Customize Certificate
Edit the `#certificateContent` section in HTML to modify:
- Border styles
- Badge icon
- Text content
- Footer information
- Decorative elements

## 🐛 Troubleshooting

### Certificate Download Not Working
**Issue**: "Failed to generate certificate" error

**Solutions**:
1. Check browser console for errors
2. Ensure html2canvas CDN is accessible
3. Try a different browser
4. Check if popup blocker is interfering

### Form Validation Issues
**Issue**: Can't submit form even with valid data

**Solutions**:
1. Clear browser cache
2. Clear local storage: `localStorage.clear()`
3. Check browser console for JavaScript errors

### Animations Not Smooth
**Issue**: Laggy or choppy animations

**Solutions**:
1. Close other browser tabs
2. Disable browser extensions
3. Update graphics drivers
4. Try a different browser

### Mobile Display Issues
**Issue**: Layout broken on mobile

**Solutions**:
1. Ensure viewport meta tag is present
2. Test in actual mobile browser (not just responsive mode)
3. Clear mobile browser cache

## 🔒 Privacy & Data

- ✅ All data stored locally in browser
- ✅ No server communication
- ✅ No tracking or analytics
- ✅ No cookies required
- ✅ Data cleared when user clicks "Start Over"

## 📄 License

This project is free to use for personal purposes. Feel free to customize and share!

## 🎉 Credits

**Design & Development**: Custom created for AYMEN's 2026 proposal

**Fonts**: 
- [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) by Claus Eggers Sørensen
- [Poppins](https://fonts.google.com/specimen/Poppins) by Indian Type Foundry

**Libraries**:
- [html2canvas](https://html2canvas.hertzen.com/) by Niklas von Hertzen (MIT License)

## 💡 Tips for Best Experience

1. **Use Modern Browser**: Chrome, Firefox, or Safari recommended
2. **Good Internet**: For fonts and html2canvas library
3. **Allow Popups**: For certificate download
4. **Enable JavaScript**: Required for functionality
5. **Desktop View**: Best for certificate generation

## 🚀 Future Enhancements (Ideas)

- [ ] Add email certificate delivery
- [ ] Multiple language support
- [ ] Social media integration (auto-post)
- [ ] Animated certificate preview
- [ ] Video message recording
- [ ] Custom certificate templates
- [ ] QR code on certificate
- [ ] Countdown timer to 2026
- [ ] Guestbook for messages
- [ ] Photo upload feature

## 📞 Support

If you encounter issues:
1. Check browser console (F12) for errors
2. Verify all files are uploaded correctly
3. Test in incognito/private mode
4. Try a different browser
5. Clear cache and local storage

## 🎊 Make It Your Own!

This website is designed to be easily customizable. Change the:
- Names and dates
- Colors and fonts
- Text and messaging
- Images and icons
- Certificate design
- Animations and effects

**Have fun and make 2026 amazing!** ✨

---

**Built with ❤️ for celebrating new beginnings**

**Version**: 1.0.0  
**Last Updated**: December 2025  
**Status**: Production Ready ✅
