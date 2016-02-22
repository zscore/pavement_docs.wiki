The Rails App is located at http://project-pavement.herokuapp.com/. It listens to the iOS (and in the future, Android) apps and stores the readings  in a PostGres database. 

It also displays pavement information on a Leaflet map. The Leaflet map hooks up to the OSRM server using http://www.liedman.net/leaflet-routing-machine/.

The app currently updates its cache nightly for the pavement display and will soon also create a csv dump of the database and put this up for download.

The app is hosted on Heroku and funded by Smart Chicago. Current admins are Zane Blanton, Michael Hassin, and Joshua Shin.