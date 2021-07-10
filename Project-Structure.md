# Project Structure:
The project structure is as follows:
```
root
| .github
| | workflows
| src
| | components
| | models
| | utils
| static
| | images
| | pdfs
| gatsby-config.js
| gatsby-node.ts
| gatsby-node.js
```

The roles of each of these files/folders are:
- **.github/workflows**: This folder contains the Github actions defined for this project. This includes the script for automated build and deployment to our server.
- **src/components**: This folder contains all the react components that used throughout the project.
- **src/models**: This folder contains various data models used in this project.
- **src/utils**: This folder contains various common utilities used by various components throughout the project.
- **static**: This folder contains the various static assets used through out the project and the contents of this folder are copied as it it to the output folder during the build. This folder is further subdivided into images and pdfs which respectively contains images and pdfs. 
- **gatsby-config.js**: A config file that is used to configure the gatsby framework for this project. 
- **gatsby-node.ts**: This file contains the logic run during the build process. This includes fetching the data from firestore and generating corresponding static pages.
- **gatsby-node.js**: A placeholder file that runs the code written in its typescript counterpart.

Note: Not all files and folders in the project have been mentioned here. Only those relevant to the current discussion have been mentioned.

