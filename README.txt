TARDIGRADE TOYS WEBSITE (Landing page B: field guide)
=====================================================

WHAT'S IN THIS FOLDER
  index.html        the whole website (one page)
  images/           tardigrade logo, wordmark, seal, browser icon
Keep index.html and the images folder side by side, exactly as they are.


1) SIGNUP FORMS (already done)
  The signup form at the bottom of the page sends to the "Tardigrade Toys Sign-Up Form" Google Form; answers
  land in that form's Responses tab / linked Sheet. First name, ZIP, kids' ages and
  prototype testing appear in the form's "Optional Comment or Feedback" column.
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
