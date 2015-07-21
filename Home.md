# Welcome to the GGEZ wiki!

## About
 The GGEZ application allows the user to view up to date information from the popular game _League of Legends_!
* Champion data!
* Summoner data and recent games!
* Search anyone in the NA region!

## Loading Screen
The app takes in the most recent champion data from the Riot API to keep everything relevant!
![Loading](http://i.imgur.com/s4kVxiG.png)

## Main Menu(Collection & Table)
The app takes the info from the API pull and puts all of the data into a Collection Cell View and a Table View behind it, accessible by the segment control above it.
![Main Menu Collection](http://i.imgur.com/vfbt9v1.png)
![Main Menu Table](http://i.imgur.com/c6DPCN6.png)

## Champion Detail
Clicking on either one of the champions from the collection view or table view will bring you to the champion detail page. This collects all of the data of the champion including base stats and abilities.
![Ashe Detail](http://i.imgur.com/F3TeMuv.png)

## Summoner Tab
The summoner tab is the main function of this app. It allows the user to, if logged in, view all of their info and recent matches(10). If they aren't logged in pressing the Setting button will allow them to.
![Logged In](http://i.imgur.com/iwxZ7UY.png)
![Not Logged In](http://i.imgur.com/0EnpwDl.png)

## Searching
Instead of logging out to search someone there is a tab specifically for that, this searches free and will not be saved to Core Data.
![Search](http://i.imgur.com/VtI090T.png)