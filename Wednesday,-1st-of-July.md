**Team Minsi/Ola:**

Dove into the study of authentication and the differences between Rails and Sinatra.


**Team Chris/Nadine:**

Started working on showing the time a post was created. This was implemented in using the timestamp (created_at) of the database and then formatting it in the view with _'post.created_at.strftime("%d %b %y")'_
Then the feature of deleting a post was introduced.
The next step was implementing the edit-feature. The biggest challenge was to have a 10 minute time limit on the edit function, so that posts from before can't be edited. This was managed with the use of Time.now and an if statement. 
Afterwards the focus wandered to Bootstrap and its adaption in HTML and ERB for a more pleasant experience for the eye and to make further styling easier.


We ended this day with a short retro. Pull requests will be discussed tomorrow, aswell as pairings.