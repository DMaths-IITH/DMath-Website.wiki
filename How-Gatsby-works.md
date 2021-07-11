# How does Gatsby work?
Gatsby is a static site generator that generates static HTML pages, JS bundles and CSS assets for each route during the build. In order to do this, Gatsby requires the project to be structured in a certain way. All the source code must lie inside the 'src' folder. Within the 'src' folder, there must be a 'pages' directory. For every file in the 'pages' directory, Gatsby builds a HTML page and other corresponding files while mainting the file structure hierarchy among these files.
For example, consider the following file structure for the 'src' directory.
```
src
| pages
| | index.tsx
| | academics
| | | btech.tsx
```
After the build, the output directory (called 'public') looks like,
```
public
| index.html
| academics
| | btech.html
```

Gatsby also allows us to generate pages in another manner, one that doesn't need us to hard code files into the pages directory. For this, we use gatsby-node.ts. The gatsby-node.ts file is usually empty and is run during the build process. So we can modify the gatsby-node.ts file and configure to generate pages as we ask it to. More detail on this is present in gatsby-node.

All the static assets that we intend to use in our project have to be stored in a folder called 'static' inside the 'src' folder. All these files will be copied to the 'public' folder during the build.

Gatsby framework also has plugins that integrate seamlessly with gatsby projects and provide usefull functionality like, serviceworker caching, layouting etc. In this project, we have used the following plugins:
- gatsby-plugin-image
- gatsby-plugin-react-helmet
- gatsby-plugin-manifest
- gatsby-plugin-no-sourcemaps
- gatsby-plugin-offline
- gatsby-plugin-layout
- gatsby-plugin-sharp
- gatsby-transformer-sharp

All config related to these plugins are stored in the gatsby-config.js file.

For more information on how gatsby works, please refer to the [documentation](https://www.gatsbyjs.com/docs).  
For more information on various gatsby plugins, please refer to the [plugins section](https://www.gatsbyjs.com/plugins/).