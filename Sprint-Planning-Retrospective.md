
Sprint 1 planning:
* How do we go about building the app
* Most of the information will come from spotify’s own database
* Found a lot of useful information about creating a music player off of spotify’s own website
* Delegating tasks to group members
* So far no ones been delegated anything since its very early on still
* Homepage design 
* Make an express server
* Converting everything into a phone app
* We thought a phone app since it would keep everything nice and compact
* Users would more likely use it as a phone app
* Determining what language we will be coding in
* Thinking react since it combines a lot of useful coding languages
* Learning about spotify and its api calls
* How we’ll retrieve the songs
* Sort of like tinder but with music
* How the group lead described it 
* How is the app going to do what it needs to?
* Something related to a priority que
* Have a way for the user to delete there genre history in order to start fresh

Sprint 1 retrospective: 137 minutes
* Spotify has more information about web design so might switch the app into a website 
* Spotify has almost everything we need but it's modeled as something different than an app
* Using react since its the most versatile 
* Combines css, html and javascript which is exactly what we need
* The player would use something like a priority que in order to find a new song 
* Load the song, like or dislike it, after a certain amount of dislikes the genre gets kicked out of the que
* Based on the likes however the genre would play more
* Everyone has assigned themselves their own tasks 
* API calls are posing to be somewhat complex to integrate 
* Using spotify’s database in order to gather songs 
* Using api calls to make a player


Sprint 2 planning:
* Changing the app into a website,Based on spotify's website they have more code for website creation
* Easier in the long run
* All the tabs we think we will need
* We were thinking an about us page, a player page, profile page, homepage and then a settings page
* Based on the time we have left some ideas might need to be scrapped 
* Trying to get the player for the songs up and running
* Mo and Micheal are making a lot of headway on the player and api calls so they are going to continue to work on that
* We are no longer planning on giving the user the ability to delete their like or dislike history
* Create a playlist of all the liked songs 
* Finding a way for a random user to access the player is proving difficult 
* So far we have to hard code a client ID into the system 


Sprint 2 retrospective: 83 minutes
* Still learning how to retrieve songs and there genre types through API calls
* Mo created something that can search songs using the spotify database 
* This will help significantly in the long run since it demonstrates how we should go about collecting the song URI’s
* Found a way to grab a users token after they logged into their spotify account 
* We’ve created the nav bar and the web pages
* We have yet to create the priority queue 
* As mo and Micheal continue to work on the Player the rest have just been cleaning up the website 
* Chris has helped a lot with the bug testing, almost every other call ran into some kind of error at one point or another 

Sprint 3 planning:
* This is the final push so we need to focus on getting everything important done
* Most important is the priority que
* Along with the priority queue is the like and dislike buttons 
* The like and dislike buttons won't operate exactly how they were planned to
* It would be to difficult to slowly reduce the amount a genre is played so we’re just going to get rid of it entirely once a genre hits a certain number threshold
* Another important part is creating a playlist of all the liked songs
* Chris wanted to spruce up the profile page by taking the users spotify information
* The rest of us will attempt to clean up the other pages by either adding interesting backgrounds or creating animated buttons/ players

Sprint 3 retrospective: 113 minutes
* We've actually managed to accomplish most of what we set out to do 
* The pages look decent with each having an interesting graphic or background on them
* The player works and actually shows a decreasing or increasing number value after clicking like or dislike
* After a genre reaches 0 the player will skip any song labeled under that genre 
* The playlist creation works, after liking a song its stored under a playlist called jamfynder in spotify 
* Fixed most of the bugs and errors we got whenever we liked or disliked a song 

