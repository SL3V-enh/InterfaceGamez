PURPLE CROSSHAIR - COMMUNITY LIBRARY SETUP
==========================================

WHAT THIS IS
The "Library" page in the app shows every crosshair image that sits in the
"library" folder of your GitHub repo (SL3V-enh/InterfaceGamez). You are the
moderator: a crosshair only appears in the app after YOU put it in that folder.

ONE-TIME SETUP
1. Extract this zip. You will see a "library" folder and a ".github" folder.
2. Open github.com/SL3V-enh/InterfaceGamez and log in.
3. Click  Add file  ->  Upload files.
4. Drag BOTH folders ("library" and ".github") into the page. Wait for the
   upload bars to finish.
5. Click the green  Commit changes  button (twice if it asks again).
6. Open the "Actions" tab. If GitHub asks, click the green button that says
   it understands and enables workflows.

If the ".github" folder did not upload (some browsers skip it):
   Add file -> Create new file. In the name box type exactly:
       .github/workflows/library.yml
   then paste in the text of library.yml from this zip and commit.
   Do the same for  .github/scripts/build_library.py

ADDING A CROSSHAIR PEOPLE SENT YOU
1. LOOK AT THE IMAGE FIRST. Only add crosshairs that are safe for everyone
   (no inappropriate pictures, no logos or text spam).
2. Check it is a PNG (best), 256x256 pixels or smaller, with a transparent
   background.
3. Rename the file like this:   Crosshair Name__Author Name.png
   (two underscores between the name and the author, for example
    Blue Sniper__Alex.png). The author part is optional.
4. Open the "library" folder on GitHub -> Add file -> Upload files -> drop the
   image in -> Commit changes.
5. Wait about 1 minute (the Actions tab shows a green tick when the list has
   updated), then a few more minutes for GitHub's cache. People then see it in
   the app by clicking Refresh on the Library page. You do NOT need to make a
   new app version.

REMOVING A CROSSHAIR
Open the "library" folder, click the file, click the bin icon (Delete), commit.

RULES THE APP ENFORCES
- Up to 100 crosshairs, each 256x256 or smaller and under 512 KB.
- File names may only use letters, numbers, spaces, - and _.
