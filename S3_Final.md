# Sprint 3 deliverable

## Contributions

### Julian Villate's contributions.
* Added favorites page
* Added notifications page
* Added memory strategies
* Added analytics events
* Added cache strategy


## Features

Including features added in the last Sprint. These are the current features of the app:

* Login: The app allows you to sign in or sign up protecting your information.
* Marketplace: A marketplace where you can look for clothes, filtering and buying them. This includes multiple screens or pages (market, detail and checkout). 
* Donation page: A page where you can look around for campaigns and donate.
* Donation Map: A page where you can see where are local clothe donation places.
* Favorites: A screen where you can now see your favorite items from the marketplace.
* Notifications: Now your activity is tracked and you can check it thorough the notifications page.


## Bussines Questions


* Which product categories are the most sold? Type 4

* Which are the most selected filters? Type 2, 3

* Which is the most popular donation place? Type 4

* Which is the most visited page in the app? Type 3



## Eventual connectivity strategies.

For eventual connectivity scenarios we decided to give priority to clothes information. Users now can view their favorite items in the new favorites page offline. Also, if the user has already log in in the past, they can use the app freely in their account offline. Also, users can watch their notifications history.

* When without internet connection users can log in in the app using their fingerprint. 

* When internet connection state switches in the app, most functionalities(Donation and marketplace) that require internet connection are blocked with a screen that displays information about the need of internet access and has a button "retry" that let's the app recover it's normal state.

* The Favorites and Notifications functionalities keep working without internet access.

## Local memory strategies.

For local memory we decided to save the user information locally, this information is acceded when the app starts. Also, the notifications and favorites list are saved locally in order to be acceded without the need of internet connection.

## Multi-threading strategies

Given that some resources like images are really heavy it is important to isolate the processes that load information. That's why out strategy is to use a dedicated background processing system for heavy tasks. This using methods from each platform like await, async, isolate or stream that allows to run multiple tasks without blocking the main thread while loading data for each screen.


## Cache strategies.

Given the importance of images in our app. We decided to use cache to save the clothe's cards images in the marketplace so this images weren't downloaded again and again every time they appear on screen.
 

