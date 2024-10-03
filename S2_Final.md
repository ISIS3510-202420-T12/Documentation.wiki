# Business Questions (BQs)

For this sprint, we will implement the following Business Questions (BQs) related to the authentication, homepage (marketplace), and donation page functionalities:


**Type 2 Questions**

BQ 2.1

What clothing tags are most frequently sold?

The app items being sold will have tags to make it easier to search—like "oversized"—and this question allows us to get information that can be used to improve the user experience by optimizing category layouts and search functions. (Homepage)

BQ 2.2

How often do users revisit the app after making their first donation?

This can help track the effectiveness of the authentication system by identifying repeat user logins post-donation, showing user engagement. (login/singup)

BQ 2.3

Which donation centers are most frequently selected by users?

Identifying popular donation centers. (Donation page)


# Analytics Pipeline (AP)

We are going to use firebase google-analytics integration to keep track of everything that happens in our application. This tools allows to create logs wherever and whenever we want in our application.

![Analytics drawio (3)](https://github.com/user-attachments/assets/b888731f-0abe-422e-9b2f-7a41849e6482)

This is a code example of a log is created using the tool

![image](https://github.com/user-attachments/assets/5fb04369-835c-466d-9b86-89475282589c)


# Architectural Design (AD)

In both apps we decided to use an MVVM style for our applications since it's both recommended for Android and Flutter development. The MVVM pattern clearly separates business logic (Model), user interface (View), and presentation logic (ViewModel). This separation makes the application easier to maintain and scale. With business logic and presentation logic separated from the user interface, it’s easier to write unit tests for the Model and ViewModel, improving code quality. 

Our solution will be build upon a serverless pattern since we are going to use firebase services directly through our apps. The reason behind why we choosed firebase is simple, Firebase is a highly effective tool for building serverless mobile applications due to the comprehensive range of services to minimize backend complexity. One of the key strengths of Firebase is that it functions as a complete Backend as a Service (BaaS), providing essential features like authentication, cloud storage, and databases without the need to manage servers manually. This allows us focus on the core functionality and user experience of the mobile app without worrying about infrastructure management.

In this deply diagram we can see how is firebase going to be the main component outside our application.
## Deploy diagram

![diagrama de despliegue wearabotus](https://github.com/user-attachments/assets/172be220-7462-464b-b62f-81105b7742e4)

In this diagram we can see how most of the external components are contained inside firebase emphasizing the importance of this tool in our project. Also, we used the google maps API for our location-related functionalities(like the donation map).

## Component Diagram
Now, getting into detail, our app fill be composed of these components(may vary on the platform). 
![diagrama de componentes](https://github.com/user-attachments/assets/94257796-9f59-4d08-ad42-2e848ee9f5ce)

The class services manages all the info that is extracted from firebase using the repositories designed for each object(model). Changenotifier is an observer that detects whenever the data disposed in this repo changes and notifies everyone. In this case the viewmodel will have direct connection to the needed data but is also notified when this data changes. The purpose of the viewmodel is to manage how the data is managed in the view.

The view interacts with the viewmodel using the producer consumir pattern where the producer(viewmodel) manage and gives the data the view (consumer) need. Also, the changeNotifier class will detect any changes in the repositories is an application of the observer pattern.

Since our core functionality involves a marketplace we have decided also to implement the Saga Pattern. This pattern helps manage long-running transactions, particularly in distributed systems where actions may need to be compensated or rolled back if a part of the process fails. In the marketplace, this would apply when handling purchases or reservations. If a transaction fails (e.g., due to payment issues), the Saga ensures that the related actions (such as updating product availability) are compensated appropriately.

The tactis are also based on the services firebase provides us:
Scalability (Backend as a Service):
Firebase offers built-in scalability, allowing the backend to grow with the application’s user base and usage without requiring any architectural changes. This reduces the complexity of scaling a server-side infrastructure.

Real-time Updates (Event-driven Architecture):
Firebase supports real-time data synchronization, an event-driven architecture tactic. In this case, when data in Firestore or the Realtime Database changes, the application receives instant updates, which are then processed by the ViewModel and reflected in the UI.

Availability and Fault Tolerance (Cloud-based Infrastructure):
Firebase operates on Google Cloud infrastructure, which ensures high availability and fault tolerance. This tactic minimizes downtime and improves the resilience of the application without the need for complex server management.

Security (Authentication and Access Control):
Firebase Authentication and Firebase Security Rules provide built-in mechanisms for securing user data. These tactics enforce access control and ensure that only authorized users can perform certain operations, without requiring the manual development of security protocols.

## Data

This will be database schema we will use to store our data

![diagrama de clases wearbaouts](https://github.com/user-attachments/assets/41090a75-e8cc-4369-aceb-36559ab451dc)

This diagram contains all the main classes that will be used in the database and translated to the app through the firebase sdk. It is important to value how each class has its importance in the system and how reddundancy is applied. We decided to apply redundancy to avoid using too much entities in a single query improving the query readability and performance.

We will store this data in firestore, where we can build an access Nosql databases easily and also allows us to store no conventional data like photos that we will need for our apps.




# Implemented Features (IF)

- __Marketplace feature:__ Displays various items of clothing available for purchase, enabling users to scroll through products seamlessly.

![Imagen de WhatsApp 2024-10-02 a las 23 47 09_1266ddfb](https://github.com/user-attachments/assets/5af16b78-2cb7-409b-9fc9-c719e07e7b2e)


- __See donations feature__: Usxer can access a visual map on which they can find places to go and donate clothings.

![Imagen de WhatsApp 2024-10-02 a las 23 49 55_a8dc4694](https://github.com/user-attachments/assets/3d229a80-71e3-464c-bfc1-c0b72245453a)

- __Login feature__: Allows users to create accounts and log in securely to access the app.

![Imagen de WhatsApp 2024-10-02 a las 23 46 22_4d539171](https://github.com/user-attachments/assets/a575033f-2914-4a67-bd86-013088274465)


# Ethics Video
[Video file](https://uniandes-my.sharepoint.com/:v:/g/personal/l_ariasf_uniandes_edu_co/EWAVHcELxulKplloipU-Hc0BMO4wf6SIcvuyV8-jliJdmA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=QNPFjL)