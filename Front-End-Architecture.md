This page will go into detail about my thoughts and planning around what the front-end architecture should look like. This will include design and implementation details about the application and build code for the front-end.

# SPA vs Server-side Rendering
I am planning on using Server-side rendering for this application since it is so small. The page really only consists of 2 page templates: one for the home page and one the detailed resort data. There really isn't enough dynamic functionality in the front-end to warrant a full blown SPA and I believe the performance will be better with server-side rendering since there is a lot of static content. 

# Frameworks and Libraries
Most of the application is going to be static content which won't warrant a lot of JavaScript use. The main 2 pieces of dynamic content will be the navbar on all pages and the graphs on the resort pages. I believe the easiest way to add this functionality will be through small, reusable components that I can embed on the page. After doing some research, I have landed on Lit. It is essentially a small wrapper around Web-Components and I believe it can help achieve the aforementioned goal. I also would like to use TypeScript as the language to write them in to help make things more readable on the JavaScript side, and SCSS for the stylesheets to do the same thing.

## Lit
I plan on using Lit to make a navbar component for all pages to use and graph component that I can reuse on each resort page for individual pieces of data that I would like to visualise. For the navbar, I am thinking it will be a simple wrapper component that will take take in a list of `<ul><a></a></ul>` elements as children and have a toggle state that will control when to render the list based upon the component state. For the graph component, I am thinking it will be a wrapper around an SVG component that will take in data as JavaScript list via a prop on the element. The component will consume the data passed (or fetched if an AJAX call) and then render a graph of the data to the SVG element. 

## ~TypeScript~ JavaScript
~I will be writing all of my Lit components in TypeScript. The added type safety it provides is pretty nice and shouldn't add much overhead. Not sure exactly what the build will look like, but my hope is I can write my components in TypeScript, and the TypeScript library will compile them to ES6 javascript components that I can use.~

I have decided to use plain old ES6 JavaScript instead of TypeScript. The support from Scala and the PlayFramework for an in project front-end build is not very good, and to make it work was taking a lot of effort and some wacky hacky stuff added to the PlayFramework build. Instead I have decided to just write the JavaScript components I want in the public folder of the PlayFramework, and add the Lit Framework to the main page via a CDN. My front-end code was never going to be very big and most of the heavy lifting will be done by the Twirl Templating engine, so I think this is the best solution.


## ~SCSS~ CSS
~Just like TypeScript, I will be writing my CSS using SCSS. It adds a bit of extra functionality that will be useful when writing out some of the more complex designs like the graph. What I am not sure of is how both SCSS and TypeScript will work together inside of a Lit Component. That will have to be some research for the build.~

Just like TypeScript above, I am ditching SCSS for regular CSS due to the complications of a local in project front-end build. It was too much effort and hacky to make it worth it.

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

(Update) So it turns out that their are sbt plugins for both TypeScript and SASS. It also turns out that the version of the play framework  I am using comes with the sbt-web plugin which in turn uses the sbt-js-engine plugin. This can actually run JavaScript out of the box and I may not have to do anything with multiple buildpacks. I believe that using the below plugins will allow me to compile TypeScript and SCSS assets without ever needing to install Node.js.

(Update - 1/18/2023) After looking more into the sbt plugins, I have decided to ditch those. They haven't been maintained in quite some time, which means support for them probably isn't the best. Instead I think I am going to go with a JavaScript approach and use a CDN link for the Lit framework. I won't have as much infrastructure support, but because the dynamic parts of the front-end are pretty minimal, I think it will be just fine without it. I have also decided to make the Graph component a reusable library component and have its artifact in the GitHub NPM registry. Not sure how I will bring it into the project though given I won't have an NPM build for it. Maybe a webjar?
## TypeScript
To use TypeScript, I will be using [this]() sbt plugin to build by JavaScript components from TypeScript.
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
