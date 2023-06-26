# Architectural Patterns
***


### Layered

The Layered Architecture pattern is useful in our application for a multitude of reasons. It increases modularity by separating concerns, which in turn allows for easier maintenance and code reusability. It also aids in scalability by allowing the modification of different layers without effecting the other layers.




### Client-Server

The Client-Server Architecture pattern is another approach that will be beneficial for our app. It aids in scalability by allowing multiple users to connect to one server. It increases security by centralizing data in secure storage in the form of Firestore. It allows for the sharing of resources between clients as well as centralized management, meaning administrators can easily manage and moderate data.




### Service-Oriented

The Service-Oriented Architecture pattern was another approach we decided to integrate into our project. Service-oriented approaches optimize computation and communication, which increases the application's performance. It is easier to maintain when services are split up as opposed to having one monolithic structure. It is also very easy to refactor for quality requirements such as scalability.





# Quality Requirements



### Modularity

Our app follows a layered architecture which separates all the code into their relative components, services, styling files, etc. Since we use Ionic in Angular, it is easy to create and maintain modular code structures to promote loose coupling.




###  Performance

Our app makes use of many approaches to improve performance. Asynchronous functions are used to execute simultaneously to speed up the app, we use Firestore which allows for real time updates and more. We also make use of lazy loading in some aspects of our code.




### Scalability

Our app is accustomed to be scalable. Firestore uses a NO-SQL database which is accustomed for large volumes of data. This allows for significant growth in users without a bad hit to performance .	




### Security

We use Firestore for our backend which has in-built security features and encryption to protect users' data. We also do checks in Ionic when creating an account that passwords are suitable enough to be protected against brute force attacks.




### Maintainability

Our system's architecture makes use of the layered-architecture approach. This approach naturally separates concerns of operations, which promotes low-coupling which in turn improves maintainability as functions are independent of one another.

