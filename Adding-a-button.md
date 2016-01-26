We want to add a button that prints "Hello World" when clicked. This button goes inside the "Print text" tab.
To add the button and the text, we want to change the index.html file. 
Find these lines.
```
<div id="print" class="tab-pane fade" ng-controller="print">
//Code goes here
</div>
```

Then to add the button and the text we want to display insert this code in place of the comment.
```
<p>
   {{printedText}}
</p>
<button type="button" class="btn btn-primary btn-lg " ng-click="print()">Print text</button>
```
```
 .controller('print', ['$scope', function($scope){
   $scope.show_content = false;
   $scope.printedText = "";

   $scope.print = function() {
     $scope.show_content = !$scope.show_content;
     if($scope.show_content)
       $scope.printedText = "Hello World";
     else
       $scope.printedText = "";
   }
 }])
```