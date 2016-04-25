# Hey all, let's call this Fudi Alpha v0.1 :)
***


## Guidelines

**First, if you haven't already enable live java docs (when you hover over code and it shows you info) in Android Studio!**

Mac: AndroidStudio -> Preferences -> Editor -> General -> Code Completion
Check "Autopopup documentation" and if it isn't, do so for "Parameter Info"->"Autopop in (ms)"
***
Windows: [http://stackoverflow.com/a/27396952](http://stackoverflow.com/a/27396952)
***

**WARNING**
If you have an Android phone, use it, don't use an emulator, unless you know how to get the camera to work, then.... use an emulator if you want. Make sure it has enough memory. If you are using an emulator **use API 19**, this is what my phone is. We are supporting apis 18-23 but testing those is secondary (demo is on phone)

### Database
To set up the database, you will need to call the DatabaseInteractor class for most methods. The DatabaseInteractorSoloWrapper class only causes the task of DatabaseInteractor to be non-Asynchronous. I'm not sure when this would be necessary, but if it is, it's there.

**Primary Keys**
`

    FudDetail | Primary Key: fudID
    
    CommentSection | Primary Key: csId | Foreign key: userId | Needs an array of lookups for it's comments

    User | Primary Key: userID
`

**I do not know anything about firebase, so if it makes things easier than... SQL, disregard the below**

All data that these objects store needs to be retrievable via the database. Storing most is straight forward.
Some notes:
1. Representations of a User and CommentSection are their ids in the database, as they have their own separate tables.

2. CommentSections store their comments as incremental lookup ids to a seperate comment table that stores the comments. By incremental I just mean "csID + commentNumber" is the ID of the comment. I do not think I wrote a generateID() method for Comments, nor do they have IDs, feel free to add that if you want.

3. A ReviewComment and GeneralComment need to be distinguished, but in the same table, so a GeneralComment would just have null field and some int/boolean in the table representing it is not a review.

4. The Vote object would be stored as 3 ints (upvote, downvote, netvote). I'm kind of fuzzy on how this should be stored. 
It could have it's own table, or it could just be 3 columns at the end of FudDetail and the individual comment tables...

***

###Image Database and Website
We have a website!
[http://fudi.us/](http://fudi.us/)
The image database is located here under the directory /dish/
All images are stored in that directory for retrieval.
FTP details are in the project.

###Work Distribution
Backend Core might be lacking a little, so feel free to join Backend Database implement things (just avoid code conflicts).

###Other stuff
Just ask me, I'll fill out more as it needs to be filled out.