# Active Independence Website - Deployment Guide

## 🎯 Pre-Deployment Checklist

Before deploying your website, ensure you have:
- [ ] A domain name (preferably www.activeindependence.com.au)
- [ ] Web hosting account
- [ ] FTP/cPanel access credentials
- [ ] SSL certificate capability (most hosts provide free SSL)
- [ ] Valid ABN for .com.au domain registration

## 🌐 Step 1: Domain Registration

### Recommended: VentraIP Australia
1. **Visit:** https://ventraip.com.au
2. **Search:** "activeindependence.com.au"
3. **Requirements:** Valid Australian Business Number (ABN)
4. **Cost:** $9.95 first year, $19.99 annually thereafter
5. **Features:** Free WHOIS privacy, DNS management

### Alternative Registrars
- **Melbourne IT:** Traditional, higher cost
- **Crazy Domains:** Budget-friendly option
- **Netregistry:** Professional service

## 🏠 Step 2: Web Hosting Setup

### Recommended: Hostinger Premium
1. **Visit:** https://hostinger.com.au
2. **Select:** Premium Shared Hosting
3. **Cost:** $5.99/month (4-year plan)
4. **Features:** LiteSpeed, 100GB SSD, Free SSL
5. **Performance:** 513ms TTFB (fastest for Australia)

### Setup Process
1. **Purchase hosting plan**
2. **Receive login credentials via email**
3. **Access control panel (hPanel)**
4. **Set up domain connection**

## 📂 Step 3: File Upload

### Option A: Using File Manager (Recommended)
1. **Login** to your hosting control panel
2. **Navigate** to File Manager
3. **Enter** public_html directory (web root)
4. **Upload** all files from the complete-website folder:
   - `index.html`
   - `robots.txt`
   - `sitemap.xml`
5. **Ensure** index.html is in the root directory

### Option B: Using FTP Client
1. **Download** FileZilla or similar FTP client
2. **Connect** using host, username, password from hosting provider
3. **Navigate** to public_html directory
4. **Upload** all website files
5. **Set permissions** to 644 for files, 755 for directories

### File Structure After Upload
```
public_html/
├── index.html          # Main website file
├── robots.txt          # Search engine instructions
└── sitemap.xml         # Website structure
```

## 🔗 Step 4: Domain Configuration

### DNS Settings
1. **Login** to domain registrar control panel
2. **Navigate** to DNS management
3. **Set A Records:**
   - Name: @ (root domain)
   - Value: [Your hosting IP address]
   - Name: www
   - Value: [Your hosting IP address]

### Domain Propagation
- **Time:** 24-48 hours maximum
- **Check:** Use tools like whatsmydns.net
- **Test:** Visit your domain in multiple browsers

## 🔒 Step 5: SSL Certificate Setup

### Free SSL (Let's Encrypt) - Recommended
1. **Login** to hosting control panel
2. **Navigate** to SSL/TLS section
3. **Select** "Issue SSL Certificate"
4. **Choose** both www and non-www versions
5. **Wait** for automatic installation (usually 5-10 minutes)

### Verification
- Visit https://www.activeindependence.com.au
- Look for padlock icon in browser
- Check certificate validity dates

## ✅ Step 6: Testing & Verification

### Essential Tests
- [ ] **Homepage Loading:** Visit main URL
- [ ] **Navigation:** Test all menu links (Home, About, Services, FAQ, Contact)
- [ ] **Phone Links:** Click phone numbers (should open phone app)
- [ ] **Email Links:** Click email address (should open email client)
- [ ] **Smooth Scrolling:** Test anchor link navigation
- [ ] **Mobile Responsive:** Test on phone/tablet
- [ ] **FAQ Functionality:** Test expand/collapse questions

### Browser Testing
Test website in:
- [ ] Google Chrome
- [ ] Mozilla Firefox
- [ ] Safari (if Mac available)
- [ ] Microsoft Edge
- [ ] Mobile browsers (iOS Safari, Chrome Mobile)

### Mobile Testing
- [ ] **Hamburger Menu:** Test mobile navigation
- [ ] **Touch Targets:** Ensure buttons are touch-friendly
- [ ] **Text Readability:** Check font sizes on small screens
- [ ] **Image Loading:** Verify images display properly
- [ ] **Contact Buttons:** Test phone/email links on mobile

## 🔍 Step 7: SEO Configuration

### Google Search Console
1. **Visit:** https://search.google.com/search-console
2. **Add Property:** www.activeindependence.com.au
3. **Verify Ownership:** Upload HTML file or use DNS verification
4. **Submit Sitemap:** Add https://www.activeindependence.com.au/sitemap.xml

### Google My Business
1. **Create/Claim** Google My Business listing
2. **Add:** Active Independence business information
3. **Category:** Disability Services
4. **Location:** Canberra, ACT
5. **Website:** Link to www.activeindependence.com.au

## 📊 Step 8: Analytics Setup (Optional)

### Google Analytics 4
1. **Visit:** https://analytics.google.com
2. **Create** new property for activeindependence.com.au
3. **Get tracking code**
4. **Add** before closing `</head>` tag in index.html
5. **Verify** tracking is working

### Example Analytics Code Placement
```html
<!-- Add before </head> -->
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## 🚀 Step 9: Performance Optimization

### Speed Testing
1. **Test with:** Google PageSpeed Insights
2. **Check:** GTmetrix.com
3. **Verify:** Loading speed under 3 seconds
4. **Mobile:** Ensure good mobile performance scores

### Image Optimization
- Images are already optimized (Unsplash sources)
- Consider WebP format for even better performance
- Add lazy loading if needed in future

## 🔧 Step 10: Ongoing Maintenance

### Regular Tasks
- **Monthly:** Check website functionality
- **Quarterly:** Update contact information if needed
- **Bi-annually:** Review and update service descriptions
- **Annually:** Renew domain registration and hosting

### Security Updates
- Keep hosting platform updated
- Monitor for any security notices
- Regular backups (most hosts provide automatic backups)

## 📞 Step 11: Contact Information Verification

### Critical Verification Points
- [ ] **Phone Number:** 0449 871 821 displays correctly
- [ ] **Email Address:** admin@activeindependence.com.au is visible and clickable
- [ ] **Service Area:** "Canberra & ACT Region" is mentioned
- [ ] **Business Name:** "Active Independence" appears consistently

### Contact Form Setup (Future Enhancement)
If you want to add contact forms later:
1. Use services like Formspree, Netlify Forms, or contact hosting provider
2. Add form processing to handle inquiries
3. Ensure NDIS-compliant data handling

## 🌟 Success Metrics

### Week 1 Goals
- [ ] Website loads in under 3 seconds
- [ ] All navigation links work properly
- [ ] Mobile version displays correctly
- [ ] Contact information is accessible
- [ ] SSL certificate is active

### Month 1 Goals
- [ ] Indexed by Google
- [ ] Appearing in local search results
- [ ] Receiving organic traffic
- [ ] Contact inquiries coming through
- [ ] Positive user feedback

## 🆘 Troubleshooting

### Common Issues & Solutions

**Website Not Loading:**
- Check domain propagation status
- Verify DNS settings
- Ensure index.html is in root directory

**Mobile Menu Not Working:**
- Clear browser cache
- Test JavaScript functionality
- Check console for errors

**Images Not Displaying:**
- Verify internet connection
- Check Unsplash image URLs
- Consider hosting images locally

**Contact Links Not Working:**
- Test tel: and mailto: links
- Verify phone number format
- Check email address spelling

**SSL Certificate Errors:**
- Wait for full propagation
- Force HTTPS redirect
- Contact hosting support

## 📧 Post-Deployment Support

### Immediate Actions After Launch
1. **Announce** website launch to existing clients
2. **Share** on social media platforms
3. **Update** Google My Business with new website
4. **Inform** referral partners of new website
5. **Monitor** for any issues in first 48 hours

### Marketing Integration
- **Email Signatures:** Add website URL
- **Business Cards:** Include web address
- **Brochures:** Reference website for more information
- **Social Media:** Share website content
- **NDIS Listings:** Update provider profiles with new website

---

## ✅ Deployment Complete!

Once all steps are completed successfully, your Active Independence website will be:

- ✅ **Fully Functional** with all features working
- ✅ **Search Engine Optimized** for local NDIS searches
- ✅ **Mobile Responsive** for all device types
- ✅ **Professional Presentation** suitable for NDIS participants
- ✅ **Secure** with HTTPS encryption
- ✅ **Fast Loading** for optimal user experience

**Congratulations on your new professional NDIS provider website!** 🎉

---

**Need Help?** If you encounter any issues during deployment, refer to this guide and your hosting provider's support documentation. Most hosting providers offer 24/7 support for technical assistance.