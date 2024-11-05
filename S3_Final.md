# Sprint 3 deliverable

## Contributions

### Julian Villate's contributions.
* Added favorites page
* Added notifications page
* Added memory strategies
* Added analytics events
* Added cache strategy

### Daniel Acevedo's contributions.
* Updated donation map page to handle internet connectivity checks and integrated carousel controller adjustments.
* Modified the donation view model to load location data and display error notifications in case of network disconnection.
* Modified HomeFrame to handle lack of internet connection specifically in the HomePage, allowing sections like Favorites to load without restrictions when offline.
* Enhanced the login screen functionality to provide detailed error messages on authentication failure, integrated a ‘Discover now’ button redirecting to the authentication screen, and updated user creation logic to reside in the viewmodel for a cleaner architecture.
* Designed an error screen with an icon and red text to indicate the lack of internet connection on the HomePage. The screen includes a "Retry" button that allows the user to recheck the connection.

### Ronald Pardo's contributions.
* Map visualization page
* Map visualization pins added
* Map focus function in map added
* Donation points in maps as a slideshow added, ordered from distance to the user ascending
* Firestore connection to Donation page
* Firestore connection to Home page
* Solved multiple bugs on location permissions and location fetch processes
* Location permission and location data functionalities
* Donate function inside Donation page
* Navbar creation
* Creation of project structure with BaseContentPage class as a factory method implementation
* Coroutines strategy applied to donation places fetch from firestore
* BigQuery data fetch from firestore in hot-stream using both firestore extension and SQL sentences inside bigquery

### Julián Castro's contributions
* Fixed bugs in login and register screens
* Biometric authentication visuals added in the Login functionality
* Biometric permissions added in AndroidManifest
* Creation of Firebase database for authentication and data storage
* Implemented eventual connectivity strategy for the Donations page
* Created a function to check Internet connection and apply it as part of ECn strategy


### Alejandro Gómez's contributions
* Added cache strategy
* Added memory strategies
* Updated Home Screen
* Updated the detail display of a Clothing item
* Added firebase database attributes to models

## Features

Including features added in the last Sprint. These are the current features of the app:

* Login: The app allows you to sign in or sign up protecting your information.
* Marketplace: A marketplace where you can look for clothes, filtering and buying them. This includes multiple screens or pages (market, detail and checkout). 
* Donation page: A page where you can look around for campaigns and donate.
* Donation Map: A page where you can see where are local clothe donation places.
* Favorites: A screen where you can now see your favorite items from the marketplace.
* Notifications: Now your activity is tracked and you can check it thorough the notifications page.


## Business Questions implemented for this sprint


* Which product categories are the most sold? Type 4

* Which are the most selected filters? Type 2, 3

* Which is the most popular donation place? Type 4

* Which is the most visited page in the app? Type 3



## Eventual connectivity strategies.

For eventual connectivity scenarios we decided to give priority to clothes and donations' information. Users now can view their favorite items in the new favorites page offline. Also, if the user has already log in in the past, they can use the app freely in their account offline. Also, users can watch their notifications history.

* When without internet connection users can log in in the app using their fingerprint. 

* When internet connection state switches in the app, most functionalities that require internet connection are blocked with a screen that displays information about the need of internet access and has a button "retry" that let's the app recover it's normal state.

* The Favorites and Notifications functionalities keep working without internet access.

* The Donations page in Kotlin, in absence of an Internet connection, displays a message that communicates the need of it. When reconnected, it automatically reloads the content.

## Local memory strategies.

For local memory we decided to save the user information locally, this information is acceded when the app starts. Also, the notifications and favorites list are saved locally in order to be accessed without the need of internet connection. Because there is not a real necessity of loading in a database the clothes that a user marks as favorites, and due to the fact that they don't really take up much space in users' phones, we decided to keep these features in local storage.

## Multi-threading/Coroutines strategies

Given that some resources like images are really heavy it is important to isolate the processes that load information. That's why out strategy is to use a dedicated background processing system for heavy tasks using concurrency mainly. This using methods from each platform like await, async, isolate or stream that allows to run multiple tasks without blocking the main thread while loading data for each screen.

For instance, in the Kotlin app implementation we have used viewModelScope to encapsulate a suspended function that fetches the data from a Firestore instance. Coroutines provide a way to handle concurrency without necessarily creating new threads. When a coroutine is launched using viewModelScope.launch, it runs concurrently with the main thread, allowing asynchronous tasks to be performed without blocking the main UI thread. This is a concurrency strategy because it allows multiple tasks (like network calls) to proceed independently, in this case, while the main thread remains responsive. Firebase's .await() implicitly switches to a background thread to fetch data, so while coroutines are concurrency-first, multithreading can be involved in the background, depending on the dispatcher and operations in use for Firestore.

![image](https://github.com/user-attachments/assets/86f8c64d-a28f-4518-bbe4-00f52c8bb727)

## Cache strategies.

Given the importance of images in our app, we decided to use cache to save clothes' cards images in the marketplace so these images weren't downloaded again every time they appear on screen. This helps reduce unnecesary efforts on storage and memory, which improves overall efficiency in the app. This is also good for users with unstable networks, because it will let them see the clothes' images without the need of a fast Internet connection.
 
# Ethics Video
## Link: https://uniandes-my.sharepoint.com/:v:/g/personal/df_acevedo_uniandes_edu_co/Eby0u2DzQKtDtqufPictrNEBZGn3rTKGvcrnRImO5UpswA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=pVwP9M

