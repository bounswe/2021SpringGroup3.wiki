## Mobile
### 1. System requirements 

**Minimum**
| SDK Version/API Level | Release Name | Target |
|---|---|--- | 
| 21  |  Lollipop | Android 5.0 Google Inc |

**Target**
| SDK Version/API Level | Release Name | Target |
|---|---|--- | 
| 30  |  R | Android 11.0 Google Inc |

### 2. Installation instructions with APK
**Creating APK**
1. Clone the project

```cmd
git clone https://github.com/bounswe/2021SpringGroup3.git
```

2. Go to the project directory and run the command:

```cmd
cd 2021SpringGroup3
```

3. Copy the .env file for the API key.
4. Run the following command to create APK.
```cmd
gradle 
```

**Installing APK**  
1. Download the APK file on your android device
2. Click the file and install the application

### 3. Instructions for Emulator
1. Clone the project

```cmd
git clone https://github.com/bounswe/2021SpringGroup3.git
```
2. Go to the project directory and run the command:

```cmd
cd ./mobile/CmpE451_App
```

3. Copy the .env file for the API key.

4. Run the command

```cmd
npm start
```

## Web
## Backend
### 1. System requirements 
You can run our backend almost on any machine, but Ubuntu 16 is recommended. Our Nodejs version is 14.17.6

### 2. MongoDB Installation instructions
1.Create a new MongoDB deployment. If you wish you can also use SaaS solutions like MongoDB Atlas (recommended) . If you want to install community version, you can get it from this link [MongoDB Download](https://www.mongodb.com/try/download/community)

2.Create a user inside the database to access it. User should have read/write access [MongoDB User Creation](https://docs.mongodb.com/manual/tutorial/create-users/)

3.Create a connection uri for Nodejs server, guide can be founded here [Connection Uri Creation](https://docs.mongodb.com/manual/reference/connection-string/)

### 3. NodeJS Installation instructions
1.Create a new virtual machine with any service you like such as AWS, Digital Ocean

2.Go to repository settings and add credentials of this machine, IP adress, username and password required

3.Download git cli to your machine if it doesn’t have it from this link. Recommended Ubuntu have this package preinstalled [Git Download](https://git-scm.com/downloads)

4.Download Nodejs and npm to your machine from this link [NodeJS Download](https://nodejs.org/en/download/)

5.Install yarn package manager and pm2 process controller globally to your machine using npm

```cmd
npm i -g yarn pm2
```

6.Create a new .env file in your root directory (or into your login directory when you ssh), example file: [Example .env file for backend](https://github.com/bounswe/2021SpringGroup3/blob/master/backend/.env.example). The file we used will be sent to you.

7.Go to Actions in the repo, run backend-deploy. Nodejs server will be deployed to your machine.

### 4. Getting MongoDB Dump

1. Install MongoDB Community package to your machine [Guide Link](https://www.mongodb.com/try/download/community). You can use the command below to get dump of the database. --uri parameter can be set to any working connection uri. Dump will be created in dump folder.

```cmd
mongodump --uri="mongodb://backend:6CSn4seaXmabjdYQ@64.225.110.78:1234/prod?authSource=admin&retryWrites=true&w=majority"
```

### 5. Restoring MongoDB Dump

1. You can simply restore the dump file with mongorestore command. MongoDB Community package should be installed on your computer. You can find instructions [Guide Link](https://www.mongodb.com/try/download/community) here.

```cmd
mongorestore --uri="your new connection uri" /dump
```
