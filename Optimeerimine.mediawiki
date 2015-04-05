Optimaalsuse hindamiseks kasutasime Google PageSpeedi.

Optimeerimise eelne seisund: 87 / 100 Suggestions Summary

6 Passed Rules:
*Avoid landing page redirects
*Enable compression
*Minify CSS
*Minify HTML
*Optimize images
*Reduce server response time

Consider Fixing:
*Eliminate render-blocking JavaScript and CSS in above-the-fold content
*Prioritize visible content
*Leverage browser caching
*Minify JavaScript

Tehtud tegevused ja optimeerimise järgne seisund:

*Eliminate render-blocking JavaScript and CSS in above-the-fold content
Optimeerida soovitati jägnevat 
Remove render-blocking JavaScript:
http://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js
http://projektvol2.cloudapp.net/kood/scripts.js
http://projektvol2.cloudapp.net/kood/js.js
http://projektvol2.cloudapp.net/kood/send_sse.js 

Muutsime seda, et js.js laetakse asünkroonselt. Kahte ülejäänud JavaScripti sisu on mõnel puhul vaja juba enne lehe laadimist.

Optimize CSS Delivery of the following:
http://projektvol2.cloudapp.net/kood/styles.css
Inlining CSS - Seda ei teinud, kuna ei tahtnud html faili stiili kirjutada, lisaks hindas PageSpeed stiilide suurust optimaalseks

*Prioritize visible content
Kuna me pole projektile veel aknasuuruste tuge implementeerinud, siis viga tuli sellest, et osa sisu ei suudeta kliendile kuvada. Hetkeseisuga me seda ei parandanud, kuna sellega hakkame tegelema projekti hilisemas faasis.

*Leverage browser caching
Setting an expiry date or a maximum age in the HTTP headers for static resources instructs the browser to load previously downloaded resources from local disk rather than over the network.
Leverage browser caching for the following cacheable resources:
http://projektvol2.cloudapp.net/kood/js.js (expiration not specified)
http://projektvol2.cloudapp.net/kood/scripts.js (expiration not specified)
http://projektvol2.cloudapp.net/kood/send_sse.js (expiration not specified)
http://projektvol2.cloudapp.net/kood/styles.css (expiration not specified)
http://connect.facebook.net/en_US/sdk.js (20 minutes)
Kuna tegu on Consider Fixing tüüpi veaga, siis esialgu me seda ei teinud, kuna järgmiste etappide ajal on projekti mitmeid uusi failitüüpe tulemas ja tegeleb sellega hiljem, ühe korraga.

*Minify JavaScript - Minify JavaScript for the following resources to reduce their size by 1.1KiB (1% reduction).
Minifying https://fbstatic-a.akamaihd.net/rsrc.php/v2/yP/r/q1zvwXbmwxb.js could save 1.1KiB (1% reduction) after compression.
Kuna minimeerimise tulemusena võidaksime vaid 1% js faili mahust, siis ei pidanud oluliseks selle tegemist.

Pärast optimeerimist: 87 / 100 Suggestions Summary

