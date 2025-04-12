# Group Members:-

### Imran Aziz

### Manav Patel

### Ashray Desai

### Atharva Ambade


# GitHub Wiki Content for Google Cloud Vision App (NodeJS + Express)

## 1. app

Deployed Application Link:

https://pwebsystem.wn.r.appspot.com/

This is the live version of our Node.js + Express web app hosted on Google App Engine. You can use this to upload an image and see detected labels using Google Cloud Vision API.


## 2. demonstration

## ➤ Before Upload

![](https://github.com/Manavpatel1823/11pws/blob/main/Before_image.png)

## ➤ After Upload

![](https://github.com/Manavpatel1823/11pws/blob/main/after_img.png)


## 3. explanation

## Tech Stack:

Node.js + Express: Server framework

Multer: To handle image uploads (via memory storage for GAE)

Google Cloud Vision: For image label detection

Google App Engine: Deployment platform

## How it Works:

User selects and uploads an image from the browser via index.html.

The image is handled by multer.memoryStorage() to avoid writing to disk.

Image buffer is passed to @google-cloud/vision's labelDetection method.

Returned labels are rendered as an HTML list.

## Key Files:

server.js: Handles routes and logic

.env: Contains the path to the service account JSON file (used locally)

app.yaml: Configures GAE deployment, including runtime and env variables

views/index.html: Frontend form to upload the image

## Google Cloud Setup:

Cloud Vision API enabled

Service account key JSON downloaded and placed in project

app.yaml includes.

## 4. state of system

## Application is fully working as of last deployment.

Upload form visible and functional

Google Vision API returns accurate labels

Deployment to GAE successful
