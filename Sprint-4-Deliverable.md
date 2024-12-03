# Sprint 4 deliverable

## Contributions

### Julian Villate's contributions.
* Added profile page.

* Added purchase history feature.

* Added Sales model and repository.

* Added user sales data access through used viewmodel.

### Daniel Acevedo's contributions.
* Login Fix: Replaced hardcoded credentials with Firestore validation for user login.

* Donation Stats: Added real-time donation statistics (items and amount) using DonationsRepository and updated DonationStatisticsCard to display these dynamically.

* Offline Support for ProfilePage: Implemented a connectivity check. If offline, the app uses cached user data, and if no cache is available, a friendly "no internet" message is displayed.

* Code Refactoring: Used Provider for dependency injection, improved error handling, and ensured widgets react dynamically to ViewModel updates.

### David Valderrama's contributions.
* Added marketplace search page.

* Added marketplace search result page.

* CategoryTab now reflects state through rendering color despite page change.

* Filtering on Featured section fix.

### Ronald Pardo's contributions.
* Created header and set up its navigation to start its implementation
* Create profile page
* Updated clothing detail screen with more useful information and better UI/UX
* Created a better UI/UX for home page
* Created implementation of supabase storage system for users images and backgrounds
* View model of new table users
* Implemented local storage strategy on login with biometrics with encrypted shared preferences
* Implemented coroutine strategy with fetch of new user table
* Fixed bugs of filters in homepage

### Julián Castro's contributions



### Alejandro Gómez's contributions

* Profiling before optimizations



## Features

Including features added in the last Sprint. These are the current features of the app:

* Login: The app allows you to sign in or sign up protecting your information.
* Marketplace: A marketplace where you can look for clothes, filtering and buying them. This includes multiple screens or pages (market, detail and checkout). 
* Donation page: A page where you can look around for campaigns and donate.
* Donation Map: A page where you can see where are local clothe donation places.
* Favorites: A screen where you can now see your favorite items from the marketplace.
* Notifications: Now your activity is tracked and you can check it thorough the notifications page.
* (New) Profile page: A page where you can see the user basic information.
* (New) Purchase history: A list where you can see your last purchases.
* (New) Searchbar: A search bar where you can search for clothes.
* (New) Notifications: page that shows user notifications such as buy of an item they sell


## Business Questions implemented for this sprint

* How much time in average does the users spend in the profile page?
* How much time in average does the users spend in the marketplace view?
* What percentage of users use the search bar?


## Eventual connectivity strategies.

For eventual connectivity scenarios we decided to give priority to clothes and donations' information. Users now can view their favorite items in the new favorites page offline. Also, if the user has already log in in the past, they can use the app freely in their account offline. Also, users can watch their notifications history.

* When without internet connection users can log in in the app using their fingerprint. 

* When internet connection state switches in the app, most functionalities that require internet connection are blocked with a screen that displays information about the need of internet access and has a button "retry" that let's the app recover it's normal state.

* The Favorites and Notifications functionalities keep working without internet access.

* The Donations page in Kotlin, in absence of an Internet connection, displays a message that communicates the need of it. When reconnected, it automatically reloads the content.

* (New) In the profile view if the internet connection is not available the app tries to retrieve information from cache, if this fails, the app displays a no connection message.

## Local memory strategies.

For local memory we decided to save the user information locally, this information is acceded when the app starts. Also, the notifications and favorites list are saved locally in order to be accessed without the need of internet connection. Because there is not a real necessity of loading in a database the clothes that a user marks as favorites, and due to the fact that they don't really take up much space in users' phones, we decided to keep these features in local storage.
Additionally, with the introduction of the marketplace search feature, the provided MarketplaceSearchPage implementation, SharedPreferences is utilized as a local storage mechanism to persist the user's recent search history. When the app is launched, the _loadRecentSearches method retrieves the list of recent searches from SharedPreferences using the getStringList method and assigns it to the recentSearches variable. This ensures that users see their search history even after closing and reopening the app. If no previous search history exists, a fallback to an empty list is provided. The list is displayed in the app's UI, allowing users to revisit their previous searches conveniently.

Additionally, SharedPreferences is used to update and manage the search history dynamically. When a user performs a new search, the addSearch method adds the query to the top of the recentSearches list, ensuring uniqueness by checking for duplicates. The updated list is then saved back to SharedPreferences using the setStringList method, keeping the local storage in sync. Furthermore, the clearSearchHistory method allows users to delete their search history, removing both the local state and the stored data in SharedPreferences. This integration ensures a seamless and persistent user experience by maintaining recent searches across app sessions while providing flexibility to manage the search history.

For the login page we have made use of the feature encrypted shared preferences to store the encrypted values of user and password, with this we only give access to the user email to the rest of the views, as this is the only neeeded value to extract the user data for the other views.

This is how the feature looks like:
![WhatsApp Image 2024-12-02 at 23 41 24_da2dddee](https://github.com/user-attachments/assets/fc942a00-128a-4857-8c19-7116b6572593)

## Multi-threading/Coroutines strategies

Given that some resources like images are really heavy it is important to isolate the processes that load information. That's why out strategy is to use a dedicated background processing system for heavy tasks using concurrency mainly. This using methods from each platform like await, async, isolate or stream that allows to run multiple tasks without blocking the main thread while loading data for each screen.

For instance, in the Kotlin app implementation we have used viewModelScope to encapsulate a suspended function that fetches the data from a Firestore instance. Coroutines provide a way to handle concurrency without necessarily creating new threads. When a coroutine is launched using viewModelScope.launch, it runs concurrently with the main thread, allowing asynchronous tasks to be performed without blocking the main UI thread. This is a concurrency strategy because it allows multiple tasks (like network calls) to proceed independently, in this case, while the main thread remains responsive. Firebase's .await() implicitly switches to a background thread to fetch data, so while coroutines are concurrency-first, multithreading can be involved in the background, depending on the dispatcher and operations in use for Firestore.

With the implementation of the new table on Users in the code, now we implement a coroutine to fetch the data from it, through the viewModelScope function that has inside the DB fetch call. (Koltin)

![image](https://github.com/user-attachments/assets/86f8c64d-a28f-4518-bbe4-00f52c8bb727)

## Cache strategies.

Given the importance of images in our app, we decided to use cache to save clothes' cards images in the marketplace so these images weren't downloaded again every time they appear on screen. This helps reduce unnecesary efforts on storage and memory, which improves overall efficiency in the app. This is also good for users with unstable networks, because it will let them see the clothes' images without the need of a fast Internet connection.
(New) Cached images for purchase history view.

## Micro-optimization Strategies
### Flutter App
#### Targeted Feature
The targeted feature is the filtering done on the main page. This consists of conditional rendering of ClotheCards based on the selected categories at the top of the page.
#### Prior Profiling
![image](https://github.com/user-attachments/assets/8b4f3f47-7723-4a1a-8d95-60a9eab4f083)
jank without problems
![image](https://github.com/user-attachments/assets/271ff826-fa2e-4e4e-9bb3-cc1cac33d9e0)
Bottom Up filtered by self time CPU Profiling
![image](https://github.com/user-attachments/assets/4f5f9c83-7a7a-4ecb-b0fc-822a83aa633b)
Bottom Up filtered by total time CPU
![image](https://github.com/user-attachments/assets/3e0f9779-8c12-413a-807e-52746fe73c12)
MethodTable
![image](https://github.com/user-attachments/assets/573cb1f4-4d25-4fad-b28d-960fad828d35)
CPU Flame Chart
![image](https://github.com/user-attachments/assets/9e9b2444-a0f7-442a-bdec-42ec3e33b3ed)
Memory analysis - Snapshot 1
![image](https://github.com/user-attachments/assets/2dca42e4-ddd2-4a5a-9bcd-d3ec3b9295ac)
Memory analysis - Snapshot 2

Overdrawing
![Imagen de WhatsApp 2024-12-02 a las 23 21 01_515fbc7c](https://github.com/user-attachments/assets/9feaf3df-7888-45d6-93e8-2acbb7539285)
![Imagen de WhatsApp 2024-12-02 a las 23 21 01_e0715f3a](https://github.com/user-attachments/assets/6b75025a-8bf7-43d3-8743-394a42b119d1)
![Imagen de WhatsApp 2024-12-02 a las 23 21 01_fd5c7045](https://github.com/user-attachments/assets/cd4a0013-7ea9-4aad-a99e-e4054672d33a)
![Imagen de WhatsApp 2024-12-02 a las 23 21 02_9f233c50](https://github.com/user-attachments/assets/2ad2161b-89e2-44f9-a32d-b4d0e2e74632)
![Imagen de WhatsApp 2024-12-02 a las 23 21 02_78a95655](https://github.com/user-attachments/assets/9c3cf362-1ca6-4e3a-9c4e-68f70ce634fb)
![Imagen de WhatsApp 2024-12-02 a las 23 21 02_e97dac6e](https://github.com/user-attachments/assets/ad08e1e8-4914-4e7f-b37a-8361d3ee5521)
![Imagen de WhatsApp 2024-12-02 a las 23 21 03_9b0f7879](https://github.com/user-attachments/assets/d557d943-e2c1-4561-be4c-07d3ec3f9642)
![Imagen de WhatsApp 2024-12-02 a las 23 21 03_96a4e5ee](https://github.com/user-attachments/assets/bbc32228-c192-4a86-bdb8-6070fc4764c0)


The light blue background and the design elements, such as cards, images, and navigation components, are well-implemented to prevent overdraw issues. The app is performing efficiently, with no significant rendering problems.
#### Changes

![image](https://github.com/user-attachments/assets/c53ff09a-9c68-49ec-9b25-052e0d87b9a0)


Changing from a StatefulWidget to a StatelessWidget in Flutter can be considered an effective micro-optimization because it reduces the complexity of the widget lifecycle and decreases overhead during widget rebuilds. A StatefulWidget introduces a State object that Flutter must manage separately, tracking lifecycle events such as initState, dispose, and setState. These operations involve additional memory usage and processing, which can accumulate in scenarios with frequent rebuilds or a large number of widgets. By switching to a StatelessWidget, you eliminate this overhead, as the widget has no associated state to manage, leading to faster rendering and a smaller memory footprint.

Moreover, StatelessWidget is optimized for scenarios where the UI does not depend on dynamic changes or local state. Without the need for state-related computations, the widget tree becomes leaner and rebuilds are more efficient, especially in complex UIs. This optimization can significantly improve performance in apps with high frame rate requirements or when targeting lower-end devices. While the difference may not always be dramatic, in high-performance applications or resource-constrained environments, every small optimization contributes to a smoother user experience.
#### Later Profiling

Overdrawing: This contemplates a full analysis for the UI of the release for Sprint 4
![Imagen de WhatsApp 2024-12-02 a las 23 21 01_515fbc7c](https://github.com/user-attachments/assets/9feaf3df-7888-45d6-93e8-2acbb7539285)
![Imagen de WhatsApp 2024-12-02 a las 23 21 01_e0715f3a](https://github.com/user-attachments/assets/6b75025a-8bf7-43d3-8743-394a42b119d1)
![Imagen de WhatsApp 2024-12-02 a las 23 21 01_fd5c7045](https://github.com/user-attachments/assets/cd4a0013-7ea9-4aad-a99e-e4054672d33a)
![Imagen de WhatsApp 2024-12-02 a las 23 21 02_9f233c50](https://github.com/user-attachments/assets/2ad2161b-89e2-44f9-a32d-b4d0e2e74632)
![Imagen de WhatsApp 2024-12-02 a las 23 21 02_78a95655](https://github.com/user-attachments/assets/9c3cf362-1ca6-4e3a-9c4e-68f70ce634fb)
![Imagen de WhatsApp 2024-12-02 a las 23 21 02_e97dac6e](https://github.com/user-attachments/assets/ad08e1e8-4914-4e7f-b37a-8361d3ee5521)
![Imagen de WhatsApp 2024-12-02 a las 23 21 03_9b0f7879](https://github.com/user-attachments/assets/d557d943-e2c1-4561-be4c-07d3ec3f9642)
![Imagen de WhatsApp 2024-12-02 a las 23 21 03_96a4e5ee](https://github.com/user-attachments/assets/bbc32228-c192-4a86-bdb8-6070fc4764c0)


The light blue background and the design elements, such as cards, images, and navigation components, are well-implemented to prevent overdraw issues. The app is performing efficiently, with no significant rendering problems.
 
# Ethics Video
## Link: https://uniandes-my.sharepoint.com/:v:/g/personal/df_acevedo_uniandes_edu_co/EfyDQJP-531LkFmRwGmxAtgBABUwcZlifF4i5VyOZyVqhA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=HFn2OL

