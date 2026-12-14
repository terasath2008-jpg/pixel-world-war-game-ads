PIXEL WORLD WAR - INSTALL GUIDE

FILES
README.txt : this guide
pixel-world-war-blogger-theme.xml : the whole game as a Blogger theme
pixel-world-war.html : the same game as one file for any web hosting
firebase-rules.json : the rules for the global leaderboard (Realtime Database)

STEP 1 - CHOOSE HOW TO PUBLISH
Use a Blogger blog (steps 2 to 5), or upload the single file pixel-world-war.html to any web hosting (steps 8 and 9).

STEP 2 - OPEN YOUR BLOG
In Blogger, open the blog you want to use, then go to Theme. Click Backup first, so you can get the old theme back if needed.

STEP 3 - INSTALL THE THEME
Open pixel-world-war-blogger-theme.xml in a plain text editor, select all the text and copy it. In Blogger, go to Theme, click Edit HTML, delete the old code, paste the copied text and click Save.

STEP 4 - AD BOXES AND THE LEADERBOARD BOX (LAYOUT)
Go to Layout. These boxes are in the theme:
- Banner 320x50 (phone)
- Banner 468x60 (computer)
- Banner 300x250 (business list)
- Direct Link (paste only the link)
- Other ads: Popunder / Social Bar / In-Page Push
- Leaderboard: paste Firebase config
An empty box stays hidden. To show an ad, add an HTML/JavaScript gadget to the matching box and paste your ad code there.

STEP 5 - SET UP THE GLOBAL LEADERBOARD (FIREBASE)
1. Go to the Firebase console and create a project (or open one you already have).
2. Open Authentication, then Sign-in method, choose Anonymous and turn it on. Players then get a private login without any sign-up form.
3. Open Realtime Database, click Create Database and choose Locked mode.
4. In the database, open the Rules tab. Delete what is there, paste the full text of firebase-rules.json and click Publish.
5. Open Project settings, then Your apps. If there is no web app yet, add one. Copy only two values from the settings: apiKey and databaseURL.
6. In the Blogger Layout, add an HTML/JavaScript gadget to the box named "Leaderboard: paste Firebase config" and paste this, with your two values in place of the text in capitals:
   apiKey: "YOUR-API-KEY",
   databaseURL: "YOUR-DATABASE-URL"
7. Save the layout and open the blog. Tap Sign In in the leaderboard window to save your record.
If you skip this step, the game still works and the leaderboard says it is not connected.

STEP 6 - FIREBASE RULES
firebase-rules.json lets anyone read the board. Each player can only write their own row, with a name of up to 14 characters and a best land score from 0 to 100. Nothing else in the database can be written.

STEP 7 - SINGLE HTML FILE: FIREBASE SETTINGS
The single file pixel-world-war.html has the same settings in one block called window.CONFIG, near the start of the script. Put the same two values from step 5 into apiKey and databaseURL, keeping the quote marks. When the game is opened inside the Blogger theme, the theme sends the values to the game, so this block can stay empty on the blog.

STEP 8 - UPLOAD THE SINGLE HTML FILE
Upload pixel-world-war.html to your web hosting and open it in a browser.

STEP 9 - AD SPOTS IN THE SINGLE HTML FILE
The three ad spots are placeholders: template elements named ad320x50, ad468x60 and ad300x250. Each one holds text that starts with PASTE. Replace that whole text with your ad code. A spot shows nothing while its text still starts with PASTE.

CUSTOMIZE
- Background colour: the top of the style block, value #081b33.
- Every change to the game must be made in both copies, the theme file and the single HTML file, so they stay the same.
- Keep the Firebase values and the ad code out of any public copy you share with other people.
