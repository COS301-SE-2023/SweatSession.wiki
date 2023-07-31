# Introduction

* This document serves as a technical installation manual describing all the installation guidelines, prerequisites and deployment of the SweatSession application, in order for the user to be able to run the application locally.
* The SweatSession app was developed as a social, location-based mobile app that will enable users to schedule workout sessions with their friends, track their progress, view their friends' personal bests, and earn rewards for achieving their fitness goals.
* In order for the user to run the SweatSession application, software such as Ionic , Angular and Node.js would have to be installed and configured.

# Configuration Prerequisites

## Recommended Hardware
<table> 
<tr>
<td>Specific Computer Hardeware</td>
<td>Minimum Requirements</td>
</tr>

<tr>
<td>CPU</td>
<td>Intel i5 / AMD Ryzen5</td>
</tr>

<tr>
<td>Memory</td>
<td>8GB (or higher)</td>
</tr>

<tr>
<td>Storage</td>
<td>5GB Free Space</td>
</tr>
</table>

# Backend

## Node.js :version 16+

### Installation Steps For Windows

1. Open your web browser

2. Go to the Node.js website: [Node.js/website](https://nodejs.org/en)

3. Choose the LTS version

4. Download the Windows installer for the 64bit version

5. Run the installer 


### Installation Steps For Linux

1. Open the terminal

2. Run the following command: <b>sudo apt install nodejs </b>



### Installation Steps For Mac

1. Open your web browser

2. Go to the Node.js website: [Node.js/website](https://nodejs.org/en)

3. Choose the LTS version

4. Download the macOS installer for the 64bit version

5. Run the installer 

### Verification

Verify the installation by executing <b>node -v</b>

 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/09ad7eb2-f757-4285-9e1a-e1722c69783a"/>


## Yarn Installation


### Installation Steps For Windows

1. Open terminal

2. Run the command: <b>npm install --global yarn</b>


### Installation Steps For Linux

1. Open the terminal

2. Run the command: <b>sudo apt install --no-install-recommends yarn</b>


### Installation Steps For Mac

1. Open terminal

2. Run the command: <b>brew install yarn</b>

### Verification

Verify the installation by executing <b>yarn --version</b>


 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/e02c511a-a3f4-4a47-ba3d-5b8561fa883c"/>



# Frontend

## Angular :version 16

### Installation Steps For All Operating Systems

1. Open the terminal

2. Run the following command: <b>npm install -g @angular/cli</b>

### Verification

Verify the installation by executing <b>ng version</b>


<img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/226f4975-8af8-4f6b-a301-01996e4bd030"/>
<br>

## Ionic :version 7.1+

### Installation Steps For All Operating Systems

1. Open the terminal

2. Run the following command: <b>npm install -g @ionic/cli</b>

### Verification

Verify the installation by executing <b>ionic -v</b>



<img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/68956d2e-18a6-4ccd-8904-2444de438bf5"/>
<br>

# Firestore Database


1. Add Firebase Project


   * Go to [Firebase Console](https://console.firebase.google.com/), login with your Google Account, then click on Add Project.
  <img style="width: 50%;" src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/727de6e7-86d4-4a10-a8e7-b7bf59d84dd0"/>
  <br><br>

2. Enter Project name, set Project Id and click on Continue.


 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/3277c4a9-9adb-4825-b52a-127e519b4b94"/>
 <br><br>

3. Register App and get Firebase SDK.

  * Now browser turns into following view:

 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/13e589b4-12b6-4e04-adb3-60afba2d3b3e"/>
 <br><br>

4. Click on Web App, screen will display:


 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/ef496e10-6962-4ba4-bcd8-272e10b1fb0b"/>
 <br><br>

5. Set the nickname and choose Register App to proceed to the next step.


 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/292f0fba-4d58-47c4-bc0c-c851859ad01b"/>
 <br><br>


6. Open the terminal and run the following command to install firebase cli: <b>npm install -g firebase-tools</b>
<br><br>

7. Create a <b>.env</b> file and add the details from the firebase config in step 5. It should look like the picture below with the details filled completely: 

 <img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/def493d9-2c68-46fd-af5c-d46c7b60bf6e"/>
<br><br><br>

# Installation

1. A Github account is required as well as the latest version of Git
   * Link :[CreateGithubAccount](https://github.com/)

2. To install our app you will have to clone the SweatSession repository
   * You can use your terminal or git bash using the git clone command: <b>gh repo clone COS301-SE-2023/SweatSession</b>
   * First go to our repository on Github and copy our repository url: [Github/SweatSession](https://github.com/COS301-SE-2023/SweatSession)
   * Then open the terminal or git bash on the folder you want to save the project and run the git command.

## Install Dependencies

1. Run the following command: <b>yarn install</b>



<img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/10121e2b-1324-4e65-a959-34be33f8d500"/>




# Deployment/Running

1. To run the project on Windows:
   * Run the following command: <b>ng serve</b>

2. To run the project on Linux or Mac:
   * Run the following command: <b>yarn start</b>

3. To access the app, open the browser of your choice to <b>[localhost:4200](localhost:4200)</b>

<img src="https://github.com/COS301-SE-2023/SweatSession/assets/104630753/52aca997-847f-4470-b5cf-171bd9c34783"/>
<br><br>

# Hosting

1. The SweatSession app has been deployed using Firebase hosting.

2. Link to deployed app: [SweatSession/App](https://sweatsession.firebaseapp.com/SweatSession/login)

<br><br>

# User Manual

* [SweatSession/UserManual](https://www.canva.com/design/DAFpohzPf0o/yworgL9dgz7yBvimlBK_4w/edit?utm_content=DAFpohzPf0o&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
















