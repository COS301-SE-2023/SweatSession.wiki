# Quality Requirements
***

## Modularity

Our app follows a layered architeture which seperates all the code into their relative components, services, styling files, etc. Since we use Ionic in Angular, it is easy to create and maintain modular code structures to promote loose coupling.

***

## Performance

Our app makes use of many approaches to improve performance. Asynchronous functions are used to execute simultaneously to speed up the app, we use Firestore which allows for real time updates and more. We also make use of lazy loading in some aspects of our code.

***

## Scalability

Our app is accustomed to be scalable. Firestore uses a NO-SQL database which is accustomed for large volumes of data. This allows for significant growth in users without a bad hit to performance .	

***

## Security

We use Firestore for our backend which has in-built security features and encryption to protect users' data. We also do checks in Ionic when creating an account that passwords are suitable enough to be protected against brute force attacks.

***

## Maintainability

Our system's architecture makes use of the layered-architecture approach. This approach naturally separates concerns of operations, which promotes low-coupling which in turn improves maintainability as functions are independent of one another.

***