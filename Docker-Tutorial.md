# How to use docker.

Here is a basic tutorial on how to use docker, specifically within our own project all-in-one.


## Step 1: Install Docker App
 This allows us to see the builds within the app and we can also run the builds from here instead of terminal within your preferred IDE. 

[Mac OS](https://docs.docker.com/desktop/setup/install/mac-install/) 

[Windows](https://docs.docker.com/desktop/setup/install/windows-install/)

## Step 2: Make the docker App image

### Part A: Dockerfile

*This part was annoyingly complicated to figure out and currently works for Mac OS, please let me know if it doesn’t work for Windows and I’ll do my best to fix it.*

We start off by adding a Dockerfile to the project. It needs to be in the root directory.

Within the Dockerfile, please add the following:
    

    FROM --platform=linux/amd64 node:18
    RUN apt-get update && apt-get install -y curl bash wget libstdc++6 ca-certificates gnupg libcurl4 openssl libgssapi-krb5-2

    # Install Meteor
    RUN curl https://install.meteor.com/ | sh

    ENV METEOR_ALLOW_SUPERUSER=true
    ENV ROOT_URL="http://localhost:3000"
    ENV PATH="/root/.meteor:${PATH}"

    COPY . /usr/src/app
    WORKDIR /usr/src/app

    RUN meteor npm install

    EXPOSE 3000
   
    CMD ["meteor", "run", "--allow-superuser"]

This essentially sets up how Docker runs the project without requiring us to have to run it individually each time.

### Part B: docker-compose.yml
Now we want to create a file that sets up both the Meteor app and the MongoDB service. Meteor sometimes fails to manage MongoDB internally when containerised, so this external setup ensures stability. 

    version: '3.8'

    services:
      meteor-app:
        build: .
        ports:
          - "3000:3000"
        environment:
          - METEOR_ALLOW_SUPERUSER=true
          - ROOT_URL=http://localhost:3000
          - MONGO_URL=mongodb://mongo:27017/meteor
        depends_on:
          - mongo
        volumes:
          - .:/usr/src/app
        command: ["meteor", "run", "--allow-superuser"]

      mongo:
        image: mongo:6.0
        restart: always
        ports:
          - "27017:27017"
        volumes:
          - meteor_mongo_data:/data/db

    volumes:
      meteor_mongo_data: 

## Step 3: Build and Run the Container
Make sure you are within the all-in-one folder as otherwise it won’t notice the meteor project.

Run the following, it builds the container:

    docker-compose up --build 

You can also go onto the Docker app and you should see the container show up. When you initially build it it should run straight away. You can cancel this by doing control + c. 
If you want to run it again, you can either do:  


    docker run -it -p 3000:3000 meteor-tutorial 
or you can just go into the Docker app and click start within the container tab.

<img width="1470" alt="image" src="https://github.com/user-attachments/assets/5fc377d3-4792-4c87-aff8-f3577c935de0" />
<img width="1470" alt="Screenshot 2025-05-29 at 12 47 14 pm" src="https://github.com/user-attachments/assets/6b089a2c-bdf0-4f4f-8bff-5ba07433b79d" />
<img width="1470" alt="Screenshot 2025-05-29 at 12 47 54 pm" src="https://github.com/user-attachments/assets/7cb60ec9-848a-4750-82a2-a034a04a05cc" />
<img width="1470" alt="Screenshot 2025-05-29 at 12 48 24 pm" src="https://github.com/user-attachments/assets/3b5b36be-0896-4c99-b4a0-2a3f7f9f7690" />
