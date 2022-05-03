This page will go into detail about my thoughts and planning around what the front-end architecture should look like. This will include design and implementation details about the application and build code for the front-end.

# SPA vs Server-side Rendering
I am planning on using Server-side rendering for this application since it is so small. The page really only consists of 2 page templates: one for the home page and one the detailed resort data. There really isn't enough dynamic functionality in the front-end to warrant a full blown SPA and I believe the performance will be better with server-side rendering since there is a lot of static content. 

# Frameworks and Libraries
Most of the application is going to be static content which won't warrant a lot of JavaScript use. The main 2 pieces of dynamic content will be the navbar on all pages and the graphs on the resort pages. I believe the easiest way to add this functionality will be through small, reusable components that I can embed on the page. After doing some research, I have landed on Lit. It is essentially a small wrapper around Web-Components and I believe it can help achieve the aforementioned goal. I also would like to use TypeScript as the language to write them in to help make things more readable on the JavaScript side, and SCSS for the stylesheets to do the same thing.

## Lit
I plan on using Lit to make a navbar component for all pages to use and graph component that I can reuse on each resort page for individual pieces of data that I would like to visualise. For the navbar, I am thinking it will be a simple wrapper component that will take take in a list of `<ul><a></a></ul>` elements as children and have a toggle state that will control when to render the list based upon the component state. For the graph component, I am thinking it will be a wrapper around an SVG component that will take in data as JavaScript list via a prop on the element. The component will consume the data passed (or fetched if an AJAX call) and then render a graph of the data to the SVG element. 

## TypeScript

## SCSS

# Page Design and Implementation 

## Home Page

## Resort Pages

### Graph Component
Alternatives to this approach would be to not have a prop on the element, and instead fetch the data using an AJAX call to the API. I am thinking that I may want to constrain what data I am presenting on the page based on periods of time e.g. Year, Month, etc. In order to do that, I will either have to add a query parameter to the resort page route that passes the time period for the data, or do the same with an AJAX call (could add it as part of the body of the call if it is a POST or a PUT). Advantage to first option is the API will have one less endpoint (less complication/added code). Disadvantage of the first option is that the page will have to be refreshed every-time the time period has changed. 
 
# Build Design and Implementation