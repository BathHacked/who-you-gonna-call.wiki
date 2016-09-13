This page has a high-level specification for how the application could work.

"As a user I want to know who maintains this piece of land (or road, or tree) so I can report a problem directly to them"

## User Stories

Wendy walks home along a local pathway. It's getting towards the end of summer and she wants to report that the hedges and borders are overgrown and need cutting back. At her computer she opens the "Who You Going To Call" (WYGTC) application. It displays a map of the city. She uses the map to find the pathway, panning and zooming until she finds the right spot.

Once she's selected the right area on the map, she clicks a button and the map updates to show coloured coded areas that represent blocks of land, trees, hedges, etc. 

Hovering over a item gives her a brief overview. When she clicks on "report problem" button, the page updates to show her more information including all of the contact details of the organisation. She sees that there is a way to contact them via email. 

She clicks on the email address and writes an email report of the problem, including a link provided for her by the application that will take the person reading the email to the relevant point on the map.

***

Bob sees a tree that urgently needs attention. He pulls out his mobile phone and opens the WYGTC web application. The application prompts him to request permission to look up his current location. Agreeing to this, the application zooms the map to the right location.

After adjusting the map and clicking the "report problem" button he sees a number of layers presented on the map. He switches off all except the tree layer. Finding the right tree he clicks on it and sees that he can report a problem via social media. He clicks to send a tweet to the organisation, which is pre-filled with a link to the relevant spot on the map.

## Requirements

User:

* Support web and mobile users
* Allow users to find their current spot by geolocation, or by panning/zooming the map
* Display a colour coded list of areas as a collection of overlays
* Allow users to toggle specific layers, e.g. to show only green spaces, or pathways, or trees
* Show user the name and any description (e.g. type of tree) related to the area
* Allow user to select a problem area and then see range of contact options
* Support multiple contact options for each organisation, including email, social media and phone
* Allow user to copy a link to their current map view for adding into an email, tweet, etc
* Indicate to user if we have inferred whether an organisation is the owner, or whether we have it confirmed
* Support use by council and Curo staff with restricted hardware requirements

Data:

* Allow data to be provided by multiple organisations, e.g. B&NES and Curo
* Allow for configuration of contact points for each uniquely identified organisation
* Raw data should be published as openly licensed layers
* Process raw data to create customised layers for this application
* Tag each polygon in a layer with the name and unique identifier of the owner organisation and a sensible "description" attribute for each item
* Ensure we have a repeatable workflow for regenerating the layers for the UI, to allow for data corrections, additions, etc.
* If necessary, support merging layers together, e.g creating a single green space layer with polygons from B&NES and Curo

General:

* Include Google Analytics so we can track level of usage of page and also click throughs on contact links, etc
