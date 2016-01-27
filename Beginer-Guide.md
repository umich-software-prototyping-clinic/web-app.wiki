# This is a beginner's guide to get you comfortable with high level concepts
## Websites
A website is a collection of files that one computer, the server, sends to another, the client. The client will be getting these files through a web browser, which generates the visual page from the files and runs any JavaScript code that is added for interactivity. The files are made of text instructions that the computer can understand and follow. That's programming. With any text editor (we recommend SublimeText), you can write the code and have your browser run it.

## Front End Files
The front end of a website is the files that are sent to the client machine. Generally, there are three types of files to write for a full front end: HTML, CSS, and JavaScript. HTML describes the elements of the page: text, buttons, links, etc. CSS describes the styling of the page: how those HTML elements actually look, such as color, shape, placement, etc. JavaScript is a programming language that websites use to add interactivity: make a button do something, get more data, etc. 

## Technologies used here
This app uses Bootstrap and AngularJS. Bootstrap is a CSS library that provides many of the CSS styles so that you don't have to write them. AngularJS is a JavaScript framework that makes it easier to connect the functionality of the code to the actual HTML page. Angular is a [Model-View-Controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) framework.

## Getting started with this app
Follow the instructions to [download the project](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Setup). When you open the files, you can see the source code. Try reading through it with the page open in your browser and seeing how each piece works. You can learn more about the different elements with the tutorials. You can also see how to [add a button](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Adding-a-button).

## Server Backend
This app uses [Parse](http://parse.com/) as the backend. Parse acts as a database, so any data that the app needs to keep track of goes into Parse. Currently, the database just has a user table, but parse allows for many more complex tables and relationships between those tables.

## Deploying
Currently the instructions allow you to run the page locally, but we do not have instructions for deploying your app onto the web. Those instructions will be up shortly.
