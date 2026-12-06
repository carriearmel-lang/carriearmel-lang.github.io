TARDIGRADE TOYS WEBSITE (Landing page B: field guide)
=====================================================

WHAT'S IN THIS FOLDER
  index.html        the whole website (one page)
  images/           tardigrade logo, wordmark, seal, browser icon
Keep index.html and the images folder side by side, exactly as they are.


1) BEFORE YOU UPLOAD: 1 THING TO FILL IN (open index.html in any text editor)
  a. Signup forms: search for YOUR_FORM_ENDPOINT (it appears twice) and replace it
     with the form address from your email tool or form service:
       - Formspree (simplest; free tier): create a form, copy its address,
         e.g. https://formspree.io/f/abcd1234
       - Mailchimp / Kit / MailerLite: use the "embedded form" address they give you.
         These tools may expect their own field names (Mailchimp uses EMAIL and FNAME,
         for example). If signups arrive empty, rename the name="email" and
         name="first_name" fields in index.html to match what the tool expects.
     Until you do this, the Sign up buttons won't work.
  (Contact email info@tardigradetoys.com is already filled in; there is no Instagram link.)
  Optional: replace the two "Photo" placeholder boxes with real product photos.


2) UPLOAD
  Upload index.html AND the images folder to your host's website folder
  (often called public_html, htdocs, www or "site root"). After upload you should have:
     .../public_html/index.html
     .../public_html/images/tardi.png   (and the other images)


3) POINT YOUR DOMAIN (DNS) AT THE HOST
  Your host tells you which records to add. Usually it's one of these:
     - An A record:  Name "@"   Value: the IP address your host gives you
       plus a CNAME:  Name "www" Value: yourdomain.com (or the address your host gives)
     - Or change your domain's nameservers to the ones your host gives you.
  Changes can take minutes to a day to spread.


4) TURN ON HTTPS
  In your host's control panel, enable the free SSL certificate (often "Let's Encrypt"
  or "SSL/TLS"). Without it, browsers show "Not secure" and some forms won't send.


EASIER FREE OPTION (no server needed)
  Netlify, Cloudflare Pages and GitHub Pages can host this folder for free: you drag
  the folder in, then follow their "add custom domain" steps, and they handle HTTPS.


CHECK IT
  Open your domain on a phone and a computer, submit the signup form once with your
  own email, and confirm it arrives in your email tool.
