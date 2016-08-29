# Getting started
Making a custom song is easy! 
You will need these things : 
* A text editor, notepad works fine
* A song
* A picture for the stats/song select screen (Try to make it 16:9 aspect ratio)

And that's it! 
# Step 1 : Importing the files
To get started on a custom song you should copy an existing song, or else it could be harder.
A good song to copy is Nitro Fun - New Game, as it has very few notes. 
Go ahead and copy it, its located in `djhero\songs\Nitro Fun`, copy it, and paste it into the songs folder (`djhero\songs`) change the name to whatever you want, preferably the song name, go into it, replace the files with your own.
Now move onto step 2.
# Step 2 : Changing the settings
Now, if you try and play your song in-game, you'll notice that it's not showing up. To fix this, go back into your songs folder, find your song, and go into the `expert.track` file. Go to the bottom where it says `return {bpm = ` etc. change everything here, here's what each setting does : 
    
    * bpm = Changes how fast the song goes by, don't set this past 200, or below 100, if you don't know what bpm your song is, look it up, there should be some website that'll tell you (For example if you're using a song from monstercat, they have a website, go on there and look up your song, it'll show you the songs bpm)
    * difficulty = What difficulty the song is. Try to set it to Normal, Expert, Hard or Impossible.
    * length = No need to change this, the game knows how long the song is.
    * image = Put what your image is called and its file extension. (has to be in the song folder)
    * title = Song name
    * audio = Song file (has to be in the song folder)
    * wip = true/false, if true it'll say the song is Not finished.
    * author = Song author
 
Save the file and launch the game, congratulations! You have made a song!
# Step 3 : Creating the song
Go to the editor page on the wiki, it'll tell you how to use the editor