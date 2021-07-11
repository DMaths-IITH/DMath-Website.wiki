# DMath website documentation!
Hi and welcome! These docs provide a detailed information on the architecture, code and other details of the website. For any queries that are not answered by these docs, please reach out to [AnuragReddy2000](mailto:anuragreddy1000@gmail.com).

## Prerequisites:
The website is built using Gatsby, a static site generator for React applications. So this article assumes that you are familiar with web development (HTML, CSS, JS, NodeJS, React and other concepts like SSG etc).

## Getting started:
Before we go into the details of the design and architecture, It is important to know what were the objectives of this project.
As the website went various iterations and changes, certain points became very prominent:
- There are regular updates required in certain portions of the website.
- People who have the authorization to made content changes need not necessarily know how to code.
- The current IITH servers where the site is hosted are [Apache HTTP](https://httpd.apache.org/) servers, meaning they are simple static file servers.

Considering all these points, the following decisions were made:
- Typescript was chosen over Javascript, because it provides us with type safety.
- Gatsby was chosen to build the website, because it was easy to port the then website, which was built using [Create React App](https://reactjs.org/docs/create-a-new-react-app.html#create-react-app) into gatsby and also because it would enable us to generate static pages for each route hence enabling server side routing, better SEO and perfect integration with our server.
- Firestore was chosen to store the dynamic JSON representation of the pages, because we could conveniently fetch, modify and restrict edit access to the data stored here. 
- Github actions was chosen as the CICD tool because it is provided by github and integrates well with the github repositories.
