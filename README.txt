PIXEL WORLD WAR - INSTALL GUIDE

FILES
README.txt : this guide
pixel-world-war-blogger-theme.xml : the whole game as a Blogger theme
pixel-world-war.html : the same game as one file for any web hosting
firebase-rules.json : sample rules in the Realtime Database format (read STEP 6 before using it)

STEP 1 - CHOOSE HOW TO PUBLISH
Use a Blogger blog (steps 2 to 5), or upload the single file pixel-world-war.html to any web hosting (steps 7 and 8).

STEP 2 - OPEN YOUR BLOG
In Blogger, open the blog you want to use, then go to Theme. Click Backup first, so you can get the old theme back if needed.

STEP 3 - INSTALL THE THEME
Open pixel-world-war-blogger-theme.xml in a plain text editor, select all the text and copy it. In Blogger, go to Theme, click Edit HTML, delete the old code, paste the copied text and click Save.

STEP 4 - SET UP THE AD BOXES (LAYOUT)
The theme has three empty ad boxes: pb-ad-320x50 (banner 320x50), pb-ad-468x60 (banner 468x60) and pb-ad-300x250 (box 300x250). An empty box stays hidden. To show an ad, go to Layout, add an HTML/JavaScript gadget to the box with the matching name and paste your ad code there.

STEP 5 - FIREBASE SETTINGS (GLOBAL LEADERBOARD)
The game reads the Firebase web settings from one block called window.CONFIG, near the end of the script. Search for "window.CONFIG" in the theme file or in pixel-world-war.html. In the Firebase console, open Project settings, then Your apps, and copy the values into apiKey, authDomain, projectId, storageBucket, messagingSenderId and appId. Keep the quote marks around each value. If you leave them empty, the game still works and the global leaderboard stays off.

STEP 6 - FIREBASE RULES (READ BEFORE PUBLISHING)
The game saves each player's best score to Cloud Firestore, in a collection named leaderboard with one document per player. The file firebase-rules.json is written for the Realtime Database, so do not paste it as the leaderboard rules. For the leaderboard, use the Firestore rules from the game's source project (the firestore.rules file), in the Rules tab of Cloud Firestore.

STEP 7 - THE SINGLE HTML FILE
Upload pixel-world-war.html to your web hosting and open it in a browser. It uses the same CONFIG block as step 5.

STEP 8 - AD SPOTS
The three ad spots in pixel-world-war.html are placeholders: template elements named ad320x50, ad468x60 and ad300x250. Each one holds text that starts with PASTE. Replace that whole text with your ad code. A spot shows nothing while its text still starts with PASTE.

CUSTOMIZE
- Background colour: the top of the style block, value #081b33.
- Every change to the game must be made in both copies, the theme file and the single HTML file, so they stay the same.
- Keep the Firebase values and the ad code out of any public copy you share with other people.
