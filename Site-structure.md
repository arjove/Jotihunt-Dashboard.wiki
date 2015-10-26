# The sites structure

>
    Base mvc
     |
     |--- Dashboard
     |--- Beamer
     |     |--show
     |     |--config
     |--- Hint
     |     |--submit
     |     |--view
     |--- Hunt
     |     |--submit
     |     |--view
     |--- Nieuws
     |     |--view
     |--- Opdrachten
     |     |--submit
     |     |--view
     |--- Notify
     |--- Maps
           |--update
           |--view
>

The base mvc has everything it needs to function out of the box, which is:
* User Authentication
* Data Routing
* Database Backend
* Request and Redirect system
* User login system


## Explonation of the Pages
### Dashboard
A dashboard is as it says, a dashboard. It will feature a advanced overview of what is currently going on in the game, how many points we have and the ongoing things. 

### Beamer
The beamer set includes a option to remotely configure what page is shown for each Beamer account. they will be independently manageable and have a default refresh period of 5 seconds to stay uptodate from the database (may change to only update on event)
those pages are also only accessible by beamers, other users will be send back home.
The config pages will be only accessible by admins, to avoid users messing up things. 

### Hint, Hunt, Nieuws
Game specific pages, will have what they need to have. (easy overviews and maps.)

### Notify
A set of json pages that will hold anything related to the push service thats included. its all provided by Pusher. [Link to Lib](https://github.com/pusher/pusher-http-php) [Link to Pusher](pusher.com)

### Maps
Will cover a set of google maps maps using its api. all game related. 
