This page will go into detail about my thoughts and planning around what the front-end architecture should look like. This will include design and implementation details about the application and build code for the front-end.

# SPA vs Server-side Rendering
I am planning on using Server-side rendering for this application since it is so small. The page really only consists of 2 page templates: one for the home page and one the detailed resort data. There really isn't enough dynamic functionality in the front-end to warrant a full blown SPA and I believe the performance will be better with server-side rendering since there is a lot of static content. 

# Frameworks and Libraries
Most of the application is going to be static content which won't warrant a lot of JavaScript use. The main 2 pieces of dynamic content will be the navbar on all pages and the graphs on the resort pages. I believe the easiest way to add this functionality will be through small, reusable components that I can embed on the page. After doing some research, I have landed on Lit. It is essentially a small wrapper around Web-Components and I believe it can help achieve the aforementioned goal. I also would like to use TypeScript as the language to write them in to help make things more readable on the JavaScript side, and SCSS for the stylesheets to do the same thing.

## Lit
I plan on using Lit to make a navbar component for all pages to use and graph component that I can reuse on each resort page for individual pieces of data that I would like to visualise. For the navbar, I am thinking it will be a simple wrapper component that will take take in a list of `<ul><a></a></ul>` elements as children and have a toggle state that will control when to render the list based upon the component state. For the graph component, I am thinking it will be a wrapper around an SVG component that will take in data as JavaScript list via a prop on the element. The component will consume the data passed (or fetched if an AJAX call) and then render a graph of the data to the SVG element. 

## TypeScript
I will be writing all of my Lit components in TypeScript. The added type safety it provides is pretty nice and shouldn't add much overhead. Not sure exactly what the build will look like, but my hope is I can write my components in TypeScript, and the TypeScript library will compile them to ES6 javascript components that I can use.

## SCSS
Just like TypeScript, I will be writing my CSS using SCSS. It adds a bit of extra functionality that will be useful when writing out some of the more complex designs like the graph. What I am not sure of is how both SCSS and TypeScript will work together inside of a Lit Component. That will have to be some research for the build.

# Page Design and Implementation 

## Home Page
Main components that need to be implemented on the home page:
* Navbar - Lit Component
* Title and Description - Server-Side HTML
* Resort Cards - Server-Side HTML

Example HTML:
```
<body>
  <nav-bar>
   <a href="/Arapahoe-Basin">Arapahoe Basin</a>
   <a href="/Breckenridge">Breckenridge</a>
   <a href="/Beaver-Creek">Beaver Creek</a>
   ...
  </nav-bar>
  <div #id="container">
    <h1>Ski Resort Dashboard</h1>
    <p>Description Text Here</P>
    <ul>
      <li class="resort-card">
        <img src="http://arapahoeBasinLogo.com"/>
        <p>24 Hour Snowfall: 2 inches</p>
        <p>Base Depth: 23 inches</p>
        <p>Temperature: 34 degrees</p>
        <p>Wind Speed: 10 mph</p>
        <p>Wind Direction: North</p>
      </li>
      <li class="resort-card>
        <img src="http://arapahoeBasinLogo.com"/>
        <p>24 Hour Snowfall: 2 inches</p>
        <p>Base Depth: 23 inches</p>
        <p>Temperature: 34 degrees</p>
        <p>Wind Speed: 10 mph</p>
        <p>Wind Direction: North</p>
      </li>
      ...
  </div>
</body>
```

## Resort Pages

### Graph Component
Alternatives to this approach would be to not have a prop on the element, and instead fetch the data using an AJAX call to the API. I am thinking that I may want to constrain what data I am presenting on the page based on periods of time e.g. Year, Month, etc. In order to do that, I will either have to add a query parameter to the resort page route that passes the time period for the data, or do the same with an AJAX call (could add it as part of the body of the call if it is a POST or a PUT). Advantage to first option is the API will have one less endpoint (less complication/added code). Disadvantage of the first option is that the page will have to be refreshed every-time the time period has changed. 
 
# Build Design and Implementation
In order to get Lit and SCSS to compile and be useable in my project, I am first going to need have those installed on my machine and have SBT run their commands to compile files correctly. This means Node.js and npm will both have to be installed as well. For my local use, I will probably just install nvm to manage my npm versions (I'm guessing I already have that from previous projects). In order to get Node.js and nvm on my heroku env is a different story.

## Node.js and nvm
Did a little snooping around using `heroku run` commands to execute some basic linux commands on the heroku environment. Unfortunately the enviornment does not come with Node.js install already like curl was. Going to need to figure out how to install that in the environment so I can pull in TypeScript and SCSS npm packages and run them with a deploy. Not sure if the npm packages will be installed on every deploy (I am assuming so because they will need to update on version changes in `package.json`.

After a little refresher about buildpacks, which is the set of instructions that heroku uses to build a particular application based on the language the application is being built in, I found [this](https://devcenter.heroku.com/articles/using-multiple-buildpacks-for-an-app)reference page. It refers how to set up multiple buildpacks for a single application, which is exactly what I am looking for. I need one buildpack to run the Scala build for the main application, and another to run the Node.js commands to compile the static assets for the frontend.

(Update) So it turns out that their are sbt plugins for both TypeScript and SASS. It also turns out that the version of the play framework  I am using comes with the sbt-web plugin which in turn uses the sbt-js-engine plugin. This can actually run JavaScript out of the box and I may not have to do anything with multiple buildpacks. I believe that using the below plugins will allow me to compile TypeScript and SCSS assets without ever needing to install Node.js
## TypeScript
To use TypeScript, I will have to use the TypeScript npm package in my project. I'll add TypeScript as a dependency to my `package.json`
## SCSS
To use SCSS, I will be using [this](https://github.com/irundaia/sbt-sassify) sbt plugin to build my stylesheets. It looks like it is configurable directly in the `build.sbt` file, which means I won't have to do anything with a `package.json'. For a file structure for the assets, i was thinking it would look something like:
```
root
└ assets
  └ stylesheets
    └ main.scss
    └ utils
      └ _reset.scss
      └ _layout.scss
```

In my `plugins.sbt` file, I would add the following line:
```
addSbtPlugin("io.github.irundaia" % "sbt-sassify" % "1.5.2")
```
and in my `build.sbt` file, I would add:
```
import org.irundaia.sbt.sass._

SassKeys.generateSourceMaps := false

SassKeys.syntaxDetection := ForceScss

SassKeys.assetRootURL := "/front-end"
```
## Heroku
