This page will teach you how to add a button that prints "Hello World" when clicked. 

Before adding this button, please familiarize yourself with the concepts in the [Introduction](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Introduction-to-Web-App-Development).

When you clone the repository and open index.html in your browser, the "Print Text" tab is empty. 
![](http://i.imgur.com/RdFLiUT.png)

After changing index.html, it should look like this.
![](http://i.imgur.com/5TJgfVz.png)

After changing script.js, it should output "Hello World" when you press the button.
![](http://i.imgur.com/F5ng5k6.png)

# Changing index.html

First, to add the button and the text, we need to change the index.html file. 
Find these lines in index.html.
```
<div id="print" class="tab-pane fade" ng-controller="print">
<!--code goes here-->
</div>
```
This sets up a tab and links it to the print controller in the script.

Then to add the button and the text, replace the line that says 'code goes here' with this code.
```
<p>
   {{printedText}}
</p>
<button type="button" class="btn btn-primary btn-lg " ng-click="print()">Press to Print</button>
```
The double curly brackets {{}} signify that printedText is an expression. We can change this value in the script file when the button is pressed. 
Adding ng-click="print()" means that when the button is clicked, it will call the print function which is in also in our script file.

We have our button added now, so try saving index.html and opening it in a browser. Go to the "Print Text" tab. It should look like this:

![](http://i.imgur.com/5TJgfVz.png)

# Changing script.js

Clicking on the button right now doesn't do anything, so we have to change the script.js file and add a controller.
In our script.js file, insert this code where a comment says "code to print text". 
```
.controller('print', ['$scope', function($scope){
  $scope.show_content = false; //this boolean tells us whether we should be displaying text
  $scope.printedText = ""; //by default the printedText is empty so nothing will be shown

  $scope.print = function() {
    $scope.show_content = !$scope.show_content; //invert the value of show_content
    if($scope.show_content) 
      $scope.printedText = "Hello World";
    else
      $scope.printedText = "";
  }
}])
```

Don't worry too much about what this code means right now, but if you are curious, a brief explanation is below.

**Optional explanation of code:**
By default our show_content bool is false and printedText is set to an empty string. When the "Print" button is clicked it will call the print function and toggle the value of show_content. If show_content is toggled to true, then it will change the value of printedText to "Hello World", else it is set to an empty string again. The $scope glues expressions between the controller and the view, so this printedText expression is updated in our html will show up accordingly.

Once you have saved these two files, try opening index.html in your browser! Open the "Print text" tab and test the Print button by clicking on it. "Hello World" should appear. Clicking on it again should remove the "Hello World".

![](http://i.imgur.com/F5ng5k6.png)

# Try it yourself
### index.html
Now we can try changing the button type and size in the index.html file.

Find this line that we pasted in
```
<button type="button" class="btn btn-primary btn-lg " ng-click="print()">Press to Print</button>
```

We can change the color/type of button by replacing "btn-primary" with any of the following Bootstrap custom buttons:

1. btn-secondary

2. btn-success

3. btn-info

4. btn-warning

5. btn-danger

Each of these is a different color button. 

Furthermore, we can make the button small by replacing "btn-lg" with "btn-sm"

### script.js
We can change the text that is outputted by the print button to anything we want by changing script.js.

Find this line that we pasted in
```
$scope.printedText = "Hello World";
```

Now replace what is between the quotes with any message that you'd like! Make sure you keep the quotes around your message though!

For example, we can try
```
$scope.printedText = "Goodbye Cruel World";
```

**Change the title.** You can change the name of the page with a [title tag in the head section](http://www.w3schools.com/tags/tag_title.asp).
12. **Change the icon.** The pictures on tabs are called favicons. You can add one by following [these instructions](http://stackoverflow.com/questions/3103490/html-title-image).

