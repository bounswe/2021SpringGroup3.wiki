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

**Minium**
| Node.JS Version |
|---|
| 16.0.0 or higher |

**Minium**
| Npm Version |
|---|
| 8.3.0 |

### 2. Installation instructions with APK
**Creating APK**
1. Clone the project

```cmd
git clone https://github.com/bounswe/2021SpringGroup3.git
```

2. Go to the project directory and run the command:

```cmd
cd 2021SpringGroup3/mobile/CmpE451_App
```

3. Copy the .env file for the API key.
4. You should install necessary packages from the terminal.
```cmd
npm i 
```
5. You should install last version Android Studio and Android emulator
6. Open an emulator from the android studio
7. Check the emulator to figure out whether it is running or not
```cmd
adb devices // You should see running emulators' port numbers on the terminal. 
```
8. Run the project code
```cmd
npx react-native run-android // If everything is okay
```
9. Open the 'android' directory with android studio as project
10. Click the 'build' button at the top of the studio
11. Click 'Generate Signed Bundle / APK' button listed in the opened menu
12. Select APK and click Next
13. Generate New Key Store Path
14. Select path and fill wanted info from you (Password, First and Last Name, Organization, ....) and then click ok.
15. Enter the 'Key Store Password' and 'Key Password'
16. You can enter 'Key alias' which is optional.
17. Click Next
18. Select release and then click Finish
19. You should see 'Gradle Build Running' label at the right bottom of the studio // It takes a few minutes
20. Click 'Locate' button on the 'finish' pop-up of the studio. Then you should see 'release' directory. APK is under the that directory.

**Installing APK**  
1. Download the APK file on your android device
2. Click the file and install the application // You should configure phone settings

### 3. Running APK on Android emulator
1. Clone the project

```cmd
git clone https://github.com/bounswe/2021SpringGroup3.git
```

2. Go to the project directory and run the command:

```cmd
cd 2021SpringGroup3/mobile/CmpE451_App
```
3. Copy the .env file for the API key.
4. You should install necessary packages from the terminal.
```cmd
npm i 
```
5. You should install last version Android Studio and Android emulator
6. Open an emulator from the android studio in AVD manager
7. Check the emulator to figure out whether it is running or not
```cmd
adb devices // You should see running emulators' port numbers on the terminal. 
```
8. Run the project code
```cmd
npx react-native run-android // You should see the app interface running on the emulator
```

## Web

### 1. System Requirements & Prerequisites

You can run the setup explained below in any operating system, however, Windows 10 is recommended.
After the deployment, for the client-side, you can use most of the browsers, and again Google Chrome is recommended.
You will need those ready to start with your deployment.

1. GitHub Account
2. NodeJS
3. Docker Desktop
4. Azure Account

### 2. Deployment Instructions

1. Clone the project:

```cmd
git clone https://github.com/bounswe/2021SpringGroup3.git
```

2. Go to the web folder inside the project directory and install npm modules:

```cmd
cd web
npm install
```

3. In the "web" directory, create a ".env" file and enter the following line (you need to obtain a Google Maps API Key for this step):

```cmd
REACT_APP_GOOGLE_MAPS_API_KEY={YOUR_API_KEY}
```

4. Add a "Dockerfile.prod":
```cmd
# build environment
FROM node:13.12.0-alpine as build
WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH
COPY package.json ./
COPY package-lock.json ./
RUN npm ci --silent
RUN npm install react-scripts@3.4.1 -g --silent
COPY . ./
RUN npm run build

# production environment
FROM nginx:stable-alpine
COPY --from=build /app/build /usr/share/nginx/html
# new
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

5. Create a new folder named "nginx" and in that folder, create a "nginx.conf":
```cmd
server {

  listen 80;

  location / {
    root   /usr/share/nginx/html;
    index  index.html index.htm;
    try_files $uri $uri/ /index.html;
  }

  error_page   500 502 503 504  /50x.html;

  location = /50x.html {
    root   /usr/share/nginx/html;
  }

}
```

6. Using the production Dockerfile, build and tag the Docker image:
```cmd
docker build -f Dockerfile.prod -t sample:prod .
```

7. Log in to Docker Hub
```cmd
docker login
```

8. Before pushing your image, rename it in the following format:
```cmd
docker tag sample:prod {YOUR_DOCKERHUB_NAME}/{IMAGE_NAME}
```

9. Push your image to the Docker Registry
```cmd
docker push {YOUR_DOCKERHUB_NAME}/{IMAGE_NAME}
```

10. Go back to the "web" directory and enter the following command to log in to Azure:
```cmd
cd ..
docker login azure
```

11. After logging in to Azure, create a new ACI context:
```cmd
docker context create aci myacicontext
```

12. Finally, run your container:
```cmd
docker --context myacicontext run -p 80:80 {YOUR_DOCKERHUB_NAME}/{IMAGE_NAME}
```

13. Now, you can head to Azure Portal, navigate to your subscription, find your resource group and you will be able to see a resource of type "Container Instances". In the overview page of that resource, you can find the public ip address which you can use to access your deployed application.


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
