This page will teach you how to add a button that prints "Hello World" when clicked. 

Before adding this button, please familiarize yourself with the concepts in the [Introduction](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Introduction-to-Web-App-Development).

##Open the app

First let's open the web app. From finder or the file explorer, right click on **index.html**, select open, and select your browser (We used Google Chrome). This should open a new tab/window with the page as if you had retrieved it by visiting a website.

As you make changes, you need to hit the **refresh button** in order to load them and see them on the page.

When you open **index.html** in your browser, go to the "Print Text" tab and you'll see that it is empty. 

![](http://i.imgur.com/RdFLiUT.png)

After completing the next few sections it will look like this.
![](http://i.imgur.com/E7Cwzxm.png?1)

It will output the text you typed in when you press the button.
![](http://i.imgur.com/3dBSNO9.png?1)

# Changing index.html

Now let's look at the code. Open the entire project folder to switch files more easily. Then open **index.html** and **script.js** in Sublime Text. Try to see how the code corresponds to the page. 

First, to add the button and the text, you need to change the index.html file. 
Find these lines (63-65) in **index.html**.
```
<div id="print" class="tab-pane fade" ng-controller="print">
<!--code goes here-->
</div>
```
This sets up a tab and links it to the print controller in the script.

Then to add the button and the text, replace the line that says 'code goes here' with this code.
```
   <div class="row">
     <div class="col-md-4">
       <p ng-show="show_content">
         {{printedText}}
       </p>
       <input ng-model="printedText" id="textInput" type="text"></input>
       <button type="button" class="btn btn-primary btn-lg " ng-click="print()">Press to Print</button>
     </div>
   </div>

```
The double curly brackets {{}} signify that printedText is an expression. Adding ng-click="print()" means that when the button is clicked, it will call the print function which is in the script file.

You have your button added now, so try saving index.html and refreshing or opening it in a browser. Go to the "Print Text" tab. It should look like this:

![](http://i.imgur.com/E7Cwzxm.png?1)

# Changing script.js

Clicking on the button right now doesn't do anything, so you have to change the **script.js** file and add a controller.
In the **script.js** file, insert this code where a comment says "code to print text" on line 46. 
```
.controller('print', ['$scope','ParseSvc', function($scope, ParseSvc){
  $scope.show_content = false; //this variable is true or false and tells us whether it should be displaying text
  $scope.printedText = ""; //by default the printedText is empty so nothing will be shown

  $scope.print = function() {
    $scope.show_content = !$scope.show_content; //invert the value of show_content
    ParseSvc.printClicked($scope.printedText);
  }
}])
```

Don't worry too much about what this code means right now, but if you are curious, a brief explanation is below.

**Optional explanation of code:**
show_content can have the value of either true or false. By default show_content is false and printedText is set to an empty string. When the "Print" button is clicked it will call the print function and toggle the value of show_content. If show_content is toggled to true, then it will change the value of printedText to whatever text the user input to the box, else it is set to an empty string again. The $scope glues expressions between the controller and the view, so this printedText expression is updated in the html will show up accordingly.The $ prefix denotes that the scope object belongs to the core of Angular.

Once you have saved these two files, try opening index.html in your browser! Open the "Print text" tab, type something into the text box, and click the button.  

![](http://i.imgur.com/3dBSNO9.png?1)

## Great Job!
This demo shows you the basic steps to add a feature on a page. For each element, you need the **HTML** element to display the element, like the button, and you need the **JavaScript** controller and/or function to make the element interactive.

###Change the title.** 
You can change the name of the page by changing the title tag in the <head> section of **index.html** from "Example Web App".

```
<title>Example Web App</title>
```
# Try it yourself!
Try exploring the <a href="http://getbootstrap.com/css/" target="_blank">Bootstrap component library</a> and see what else you can add. This component library contains many other elements that you can easily tie together to create your web app. We've included some example exercises below with answers in the file [**advanced.txt**](https://github.com/umich-software-prototyping-clinic/web-app/blob/master/advanced.txt) that comes with the app.

###Change the button color
For this you'll need to search through the bootstrap libraries for [button styles](http://getbootstrap.com/css/#buttons-options). You can also change the size and other properties. 

![](https://i.imgur.com/WJ3Z52O.png)

###Change the button text
You'll just need to use html.

![](https://i.imgur.com/Cqxp2Ds.png)

###A selector that changes the styling
This requires two pieces: radio buttons and the style changing. The radio buttons are a [basic HTML input element](http://www.w3schools.com/html/html_form_input_types.asp). We will use angular bindings to code the logic behind changing the style. The [ng-class directive](https://docs.angularjs.org/api/ng/directive/ngClass) will be useful for the second part. The styles used here are classes built into bootstrap. To get toggling working properly, [this stackoverflow answer](http://stackoverflow.com/questions/21945317/how-to-add-checked-class-to-a-radio-button-in-angularjs) should help you get  started.

**Normal**
![](http://i.imgur.com/9rxspV0.png)

**Error**
![](http://i.imgur.com/O1YQGRb.png)



