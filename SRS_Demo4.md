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

## User Stories

### Friends

   As a user,
   I want to be able to add friends on the app,
   So that I can connect with them and see their activities.

### Notifications

   As a user,
   I want to receive notifications for relevant events such as friend requests,
   So that I can stay updated with important activities on the app.

### Workout Tracking

   As a user,
   I want to create a workout and log my weights on the workout-tracking page,
   So that I can keep track of my progress.

### Schedules 

*   As a user,
   I want to create, delete, and manage workout schedules with relevant data,
   So that I can plan my workouts effectively and know which exercises correlate to which data.

*   As a user,
   I want my schedules to calculate the time remaining until the scheduled workout,
   So that I can stay aware of upcoming workouts and prepare accordingly.


### Points 

   As a user,
   I want to earn points by completing fitness challenges,
   So that I can stay motivated and track my achievements.


### Badges

   As a user,
   I want to earn badges by completing activities such as adding friends and completing workouts,
   So that I can showcase my accomplishments and stay motivated.

### Fitness

   As a user,
   I want to set fitness goals for myself,
   So that I can have a clear target to work towards.

### Calorie Calculator
  
   As a user,
   I want to calculate the calories and nutritional values of the food I consume,
   So that I can control my food intake and achieve my fitness goals.

### Exercise Explorer

   As a user,
   I want to discover new stretching techniques and exercises,
   So that I can improve my fitness and overall wellbeing.

***
## Wow Factors

To increase the user experience and impress users, we developed 2 wow factors related to our app to elevate the experience.

> ### Exercise explorer:
The exercise explorer is a system that has a 3D Model that the user can interact with. This model is is segmented into different muscle groups, and the user can click on the muscle groups. Depending on which muscle the user clicks, the app will navigate to a page with exercises and instructional information to perform these exercises for the respective muscle groups.

* Model

<img width="157" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/be7a1e2c-a9af-405a-b9da-429c1ad5314d">

* Exercises

<img width="155" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/f4a76d00-9d33-449d-bb30-36086ee68646">


> ### Diet Calculator:
The diet calculator is our second wow factor that has three modes. The first mode, target, makes use of equations to calculate the users target calories per day based on their health information stored in the health data. The second mode, intake, makes use of an API. It uses an NLP to digest a user's prompt of what they ate into its individual parts, and compare these parts to the database and give the total caloric and macronutrient information. The final mode is called workout and it calculates how many calories a user burns based on the exercises they do using MET equations. These exercises can either be manually added, or imported from a pre-existing schedule for quality of life purposes.

* Target

<img width="157" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/d593e417-0c53-4b0d-81bc-65e7374b3b6d">

* Diet

<img width="156" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/31fc85db-e13c-453e-ad5d-e50a3307fa90">

* Workout

<img width="156" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/3ca5cd56-49cc-4dba-929a-6ef42c0d3a34">

***

> ### Use Case Diagrams
Below are some use case diagrams of the features we have implemented.

* Workout Tracking
  * <img width="367" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/51c836c8-62a5-4a41-9954-bd8c372e657f">

* Badges 
  * <img width="478" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/ce270878-8320-4754-8b6c-71935dde68fe">

* Points
  * <img width="360" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/506df1a7-8f7d-4bae-bc8e-fa1400b75c1f">

* Goals
  * <img width="224" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/24ea1271-a363-4cfc-94ad-b62b5357b923">

* Schedule Subsystem
  * <img width="416" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/ed5e62ab-a369-47de-98b3-2923d954e1ed">

* Authentication Subsystem
  * <img width="207" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/648d95d8-2a70-42eb-8bc3-1a642cdfac45">


* Profile Subsystem
  * <img width="223" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/ea3f0387-8a74-483c-a2b0-5852e91bf165">


* Friends Subsystem
  * <img width="227" alt="image" src="https://github.com/COS301-SE-2023/SweatSession/assets/114673615/1240cc9a-84ea-4caa-bc4a-295774b2f3d6">





> ### Class Diagram

![Capture](https://github.com/COS301-SE-2023/SweatSession/assets/95973048/f485a6fa-52c5-45b5-a690-0656e3d47656)

> ### Deployment Diagram

![image](https://github.com/COS301-SE-2023/SweatSession/assets/95973048/b0511e4a-38f0-490c-b7bb-fe1db8f90915)


