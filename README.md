# ChopyChop Studio Website

Free, responsive static website built from the **ChopyChop-Website-Design** Figma layout.

## Setup Notes
1. **Contact Form (Free Formspree):**
   - Sign up at [formspree.io](https://formspree.io) (free tier: 50 submissions/month).
   - Create a form and replace `YOUR_FORMSPREE_ID` in `index.html` inside `<form id="contact-form" action="https://formspree.io/f/YOUR_FORMSPREE_ID">`.
   - Until then, submitting the form safely opens the visitor's email app addressed to `kervs83@gmail.com`.
2. **January 2027 Studio Reel:**
   - Look for the commented `JANUARY 2027 STUDIO REEL SLOT` block in `index.html`.
   - Upload your video to `assets/studio-reel.mp4` and uncomment that section when ready.
3. **Custom Domain (`chopychop.com`):**
   - In GitHub repository **Settings → Pages**, enter `chopychop.com` and point your DNS records to GitHub Pages for free HTTPS.
