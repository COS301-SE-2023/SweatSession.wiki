# SweatSession
***

## Introduction

The purpose of SweatSession is to develop a social, location-based mobile app that will enable users to schedule workout sessions with their friends, track their progress, view their friends' personal bests, and earn rewards for achieving their fitness goals. The app aims to provide a platform that will make it easy for users to connect with workout partners, track their progress, and earn rewards. By incorporating social and gamification elements such as leader boards amongst friends, the app hopes to encourage users to adopt a healthy and active lifestyle. The app will have many subsystems that will be integrated to provide its functionality. A non-exhaustive list of such subsystems will be the location-based element so that users can schedule workouts together, the social element to add friends as well as view their workout plans, personal bests, etc., a leader board element amongst friends based on workout times and more. The project presents many design elements that will have to be catered for such as a robust and scalable backend to accommodate multiple users, designing an intuitive and aesthetic design to ensure that users continue to use the app, location-based services and more.

This wiki will include cover multiple areas of documentation such as the functional requirements and use case diagrams.
***

## Functional Requirements

The functional requirements of SweatSession are listed as follows:

> ### Social features:
* Users should be able to add friends
* Friends should be able to schedule workouts together
* Friends should be able to view each other's schedules

> ### Location features:
* Users should be able to select which gym they plan to workout at
* Users should be able to see when are where their friends are planning to workout

> ### Workout Tracking features:
* Users should be able to track their progress
* Users should be able to set goals
* Users should be able to view personal bests

> ### Reward system features:
* Users should be awarded badges/points for milestones like achieving a personal best, completing a workout schedule, number of workout sessions, etc.

> ### Leaderboard features:
* There should be a leaderboard that contains user's points from the reward system allowing users to compete and see each other's progress

> ### Profile features:
* Users should be able to set information on their profile such as their bio.
* Users' profiles should contain their workout plan, schedule and personal information.

> ### Chatbot features:
* A chatbot should be integrated so that users can ask about topics such as meal plans, workouts, nutrition, etc.
* The chatbot should make use of an API such as OpenAI.

> ### Notifications features:
* Users should be notified if a friend is joining them at the gym
* Users should be notified of their gym progress
* Users should be notified of any significant or relevant updates.

***

> ### Use Case Diagrams
Below are some use case diagrams of the features we are implementing right now.

* Authentication Subsystem
  * <img width="207" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/648d95d8-2a70-42eb-8bc3-1a642cdfac45">


* Profile Subsystem
  * <img width="223" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/ea3f0387-8a74-483c-a2b0-5852e91bf165">


* Friends Subsystem
  * <img width="227" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/1240cc9a-84ea-4caa-bc4a-295774b2f3d6">


* Scheduling Subsystem
  * <img width="186" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/5913092e-7949-493a-8802-202a417e7034">

> ### Class Diagram

![Capture](https://github.com/COS301-SE-2023/SweatSession/assets/95973048/f485a6fa-52c5-45b5-a690-0656e3d47656)

> ### Technology Choices
## Databases
| **Component** | **Technology 1** | **Technology 2** | **Technology 3** |
| ------------- | ---------------- | ---------------- | ---------------- |
| Database      | MySQL            | Firestore        | MongoDB          |
| Overview      | Relational database management system (RDBMS) widely used for its ease of use and scalability. | Flexible and scalable NoSQL document database provided by Google Cloud Platform. | NoSQL document-oriented database designed for scalability, flexibility, and high performance. |
| Pros          | - Mature and widely adopted<br>- ACID compliance<br>- Strong community support | - Fully managed and serverless<br>- Real-time updates with Firebase<br>- Automatic scaling and sharding | - Flexible schema design<br>- Horizontal scalability<br>- High-performance queries<br>- Replication and sharding |
| Cons          | - Limited support for unstructured data<br>- Vertical scalability challenges | - Vendor lock-in to Google Cloud Platform<br>- Limited query capabilities compared to MongoDB | - Lack of transaction support<br>- Eventual consistency model<br>- Not suitable for complex relationships |
| Alignment     | - Fits well with the selected architecture's emphasis on scalability and ease of use<br>- Can be integrated with object-relational mapping (ORM) frameworks | - Supports serverless architecture and real-time updates<br>- Fits well with microservices architecture<br>- Suitable for cloud-based deployments | - Supports the architecture's flexibility and schema evolution<br>- Suitable for handling large volumes of unstructured data<br>- Integrates well with microservices architecture |

### Final Choice ; Firestore 
After taking all our other options into consideration , our final choice was Firestore as it fits our needs of having a scalable and flexible database which provides real-time updates and cloud functions. 

## Testing Suite
| **Component** | **Technology 1** | **Technology 2** | **Technology 3** |
| ------------- | ---------------- | ---------------- | ---------------- |
| Testing Suite | Mocha            | Jest             | Jasmine          |
| Overview      | Mocha provides developers with a flexible base test framework and options for assertion, mocking, and spy libraries. It is highly extensible and widely used in Node.js for various types of tests.  | Jest offers a comprehensive set of features, including a test runner, assertion library, and mocking capabilities. It is known for its fast performance and minimal configuration requirements. | Jasmine is a clean and simple JavaScript testing framework for end-to-end testing with Node.js or in the browser. It does not depend on any other JavaScript frameworks but integrates well with them. |
| Pros          | Highly flexible and extensible framework. Mocha can run tests in both Node.js and browser environments, making it suitable for testing both server-side and client-side code. | Fast-performing framework with minimal configuration requirements. Jest provides built-in support for snapshot testing, which allows you to capture the output of a component or function and compare it against a previously saved snapshot. This makes it easy to detect unexpected changes in code behavior. | Clean and simple API for end-to-end JavaScript testing. Jasmine has an active community that provides support, resources, and plugins to enhance its functionality. |
| Cons          | Requires additional configuration and setup for features such as test runners. Mocha itself does not come with built-in features like snapshot testing or code coverage reporting. You will need to rely on additional libraries or plugins to add these features to your testing setup. | May not be ideal for large projects that require integration with external libraries. You may need to spend more time configuring Jest to work with specific libraries. | May not have as many advanced features as Jest or Mocha. Jasmine may not integrate as seamlessly with other frameworks or libraries. |

###  Final Choice ; Jest Testing Suite
We chose the Jest Testing Suite as our final choice as it appealed to our needs of having a testing framework that is easy to use and configure , while at the same time offering a comprehensive set of testing features and fast performance .

## Frontend
| **Component** | **Technology 1** | **Technology 2** | **Technology 3** |
| ------------- | ---------------- | ---------------- | ---------------- |
| Frontend       | Ionic            | React Native        | Flutter          |
| Overview      | Open-source framework for creating user interfaces that work on any operating system| Open-source framework for building native mobile apps using JavaScript and React | Open-source framework for building native mobile apps using Dart |
| Pros          | Well-integrated framework with a simple and responsive UI. Popular and widely used, with many support options| Allows for building native apps using JavaScript. Supports platform-specific APIs and plugins| High performance and fast development. Hot Reload feature for faster development|
| Cons          | May have performance issues compared to other frameworks. Limited access to native device features compared to native development |Steeper learning curve compared to other frameworks. Reliance on third-party libraries for certain advanced functionalities. |Reliance on the Dart programming language, which may require developers to learn a new language. Limited access to native features, smaller community |


### Final Choice ; Ionic
After taking all our other options into consideration , our final choice was Ionic as its features are inline with our development needs in terms of providing responsive UI and importantly considering that our application is cross platform and ionic provides an open source mobile toolkit for building high quality, cross-platform native and web app experiences.

## Backend
| **Component** | **Technology 1** | **Technology 2** | **Technology 3** |
| ------------- | ---------------- | ---------------- | ---------------- |
| Backend       | Nodejs            | Nestjs        | Django          |
| Overview      | Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. It uses an event-driven, non-blocking I/O model, making it highly efficient for handling concurrent connections and real-time applications.| Nest.js is a progressive Node.js framework built with TypeScript. It uses modern architectural patterns and provides a structured approach to building scalable and efficient server-side applications. | Django is a high-level Python web framework that follows the model-template-view (MTV) architectural pattern. It provides a complete set of tools and libraries for rapid development and emphasizes reusability and code efficiency. |
| Pros          | Node.js has a large and mature ecosystem of libraries and packages available through npm, allowing developers to quickly leverage existing tools and modules. Node.js excels in building applications that require real-time communication, such as chat applications and gaming servers.| Nest.js promotes the use of SOLID principles and provides a modular structure that allows for better code organization and maintainability.| Django has built-in features for handling user authentication, authorization, and security, making it easier to implement secure applications.|
| Cons          | Node.js provides a basic runtime environment, but developers may need to manually configure additional features like routing, authentication, and database connections. |The modular and structured approach of Nest.js can add overhead and complexity to smaller projects that don't necessarily require such a level of organization. |Due to its nature as a Python framework, Django can be slower in terms of raw performance compared to Node.js, especially for high-traffic or real-time applications. |


### Final Choice ; Nodejs
The reason we chose Nodejs as our option of choice is because Node.js follows an event-driven, non-blocking I/O model, which makes it well-suited for handling real-time applications and APIs , which is a major component in our application, as well as for its single-threaded, event-driven architecture that allows it to handle a large number of concurrent connections efficiently.
                       





