This page will teach you how to add a button that prints "Hello World" when clicked. 

Before adding this button, please familiarize yourself with the concepts in the [Introduction](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Introduction-to-Web-App-Development).

When you clone the repository and open index.html in your browser, the "Print Text" tab is empty. 
![](http://i.imgur.com/RdFLiUT.png)

After we add the Print text button to the tab, it should look like this.
![](http://i.imgur.com/PxUPqnS.png)

And when you press the Print text button, it should output "Hello World"
![](http://i.imgur.com/M11vpP2.png)

To add the button and the text, we want to change the index.html file. 
Find these lines in index.html.
```
<div id="print" class="tab-pane fade" ng-controller="print">
//Code goes here
</div>
```
The above sets up a tab and links it to the print controller in the script.

Then to add the button and the text, replace the line that says 'code goes here' with this code.
```
<p>
   {{printedText}}
</p>
<button type="button" class="btn btn-primary btn-lg " ng-click="print()">Print</button>
```
The double curly brackets {{}} signify that printedText is an expression. We can change this value in the script file when the button is pressed. 
Adding ng-click="print()" means that when the button is clicked, it will call the print function which is in also in our script file.

In our script.js file, insert this code outside of any controller. Don't worry too much about what this code means, but if you are curious, a brief explanation is below.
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
Explanation of code:
By default our show_content bool is false and printedText is set to an empty string. When the "Print" button is clicked it will call the print function and toggle the value of show_content. If show_content is toggled to true, then it will change the value of printedText to "Hello World", else it is set to an empty string again. The $scope glues expressions between the controller and the view, so this printedText expression is updated in our html will show up accordingly.

Once you have saved these two files, try opening index.html in your browser! Open the "Print text" tab and test the Print button by clicking on it. "Hello World" should appear. Clicking on it again should remove the "Hello World".


