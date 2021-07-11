# Overview
Before we look at the working of this website, Lets first separate various entities involved in the process.
- The **framework**: This refers to the Gatsby framework which generates the static pages when the build is triggered.
- The **automation script**: This refers to the 'Build and Deploy' Github action workflow present in this project. This script takes care of setting up a node environment, installing dependencies, generating the static pages and deploying to the server.
- The **datastore**: This refers to the google cloud firestore, where the json representations of the various pages are stored.
- The **runtime**: The code written by us to enable dynamic content updating in our website.

## The Architecture:
The following points are fundamental to our design/architecture.
- Every page is either a PageView or a SelectView.
- Pageview is essentially a list of 'data' components that will be rendered in that order.
- SelectView is basically a collection of PageViews, each associated with a section. Only the view corresponding to the current section is displayed. Sections can be changed using a dropdown that is available at the top of the page.
- Each PageView has the following json structure:
```javascript
{
    "components": [
        {
            "component_id": "component-1-id",
            "type": "component-1-type"
        },
        {
            "component_id": "component-2-id",
            "type": "component-2-type"
        }

    ],
    "component-1-id": {},   //component 1 data
    "component-2-id": {}    //component 2 data
}
``` 
- The value of the key "components" specifies the components in that page, their types and their order. The value corresponding to each of the component ids is the data to be used by the corresponding 'data' component.
- Each SelectView has a slightly different json structure:
```javascript
{
    "options":[
        "section-1-name",
        "section-2-name"
    ],
    "section-1-name": {
        "components": [
            {
                "component_id": "component-1-id",
                "type": "component-1-type"
            }
        ],
    },
    "section-2-name": {
        "components": [
            {
                "component_id": "component-2-id",
                "type": "component-2-type"
            }
        ],
    },
    "component-1-id": {},   //component 1 data
    "component-2-id": {}    //component 2 data
}
``` 
- The value of the key "options" specifies the various sections present in the page and the value corresponding to each of the section names contains the components for that section.
- Whenever a page is edited, it is the corresponding json representation that is modified. After the changes are saved to the datastore, when the deploy button is pressed, then the automation script is triggered which rebuilds the website and deploys it to our server.

## The flow of events:
![Flow-Diagram](https://lh3.googleusercontent.com/LvEUh9U3ZGi6vlRl-R5IHC7Ci60iqom8rOatvnXkVnT7O76dl0MoD4k9KlP0Y10wTmh5A5QZAvK9inFPVs3Hty_OGWjqtdlfO85Vd7fy2d3l7eZn7jsJ2umbq4U6BWe9MUsCPo5i-w=w2400)