MIZIKOTOP hardened static website

Upload the CONTENTS of this folder to your GitHub Pages publishing root.
1. Add your existing logo as assets/images/LOGO-Mizikotop-Transparent.png.
2. Add videos as assets/videos/stage-life-1.mp4 through stage-life-4.mp4 and bts-1.mp4 through bts-4.mp4; add matching JPG posters under assets/images/. Hide gallery until ready if desired.
3. Existing Formspree endpoint xgayqrvd handles both bookings and RSVP updates. Verify the endpoint is active and receiving messages, and configure spam protection. RSVP requests are NOT ticket reservations.
4. The Behold Instagram widget now loads automatically. Test it in production. Its remote content requirements may change; CSP might need adjustments based on browser console errors.
5. Review privacy.html for accuracy and legal requirements; Instagram and fonts now load automatically.
6. Original external Google Fonts (Anton and Inter) and Font Awesome CDN have been restored. These services receive browser requests.
7. The CSP is a meta policy, not an HTTP response header. GitHub Pages does not expose arbitrary response header configuration.
8. Test both forms, mobile navigation, media, Instagram, and console errors after deployment.
