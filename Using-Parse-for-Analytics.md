##Application analytics using Parse  


###Simple Analytics provided standard by Parse  
  
Out of the box Parse provides some very useful metrics regarding your application. This includes things such as user retention, API related events and even the performance of specific queries on your application.  

In order to access these go to your applications:  
https://parse.com/apps  

Select your desired application:  
![Parse Application Selection Screen](http://i.imgur.com/RCknSSa.png)  

Navigate to the Analytics tab, and then play around with the metrics provided for your application:  
![Active Users](http://i.imgur.com/soNC1TN.png)  

Navigate to the explorer sub-tab and then you can add 'Queries' or different bits of data to display.  

![Request Tracking](http://i.imgur.com/WX8m4HW.png)  

Here is a view of many of the possible analytics provided by Parse:  


![Multiple Analytics](http://i.imgur.com/DtKWMFi.png)


###Customized Analytics  
Custom analytics that are relevant to your specific application requirements can be implemented in a platform specific way. This guide will feature implementing analytics for a web application, for other platforms please reference the parse API guides:  

[Android API Reference](https://parse.com/docs/android/guide#analytics-app-open-amp-push-analytics)  
[Javascript API Reference (for web)](https://parse.com/docs/js/api/classes/Parse.Analytics.html)  
[iOS API Reference](https://parse.com/docs/ios/api/Classes/PFAnalytics.html)  

script.js currently tracks several analytics. It tracks the number of times the print button has been pressed, the number of times the app has been opened, and the number of logins and signups. 

There are three formats to view these analytics: Chart, Table, and JSON. 
![Explorer](http://i.imgur.com/M5r12Qx.png)

View the API events as a Time Series by running a query similar to the one shown below.  Make sure to adjust the time range as desired and group by event type.

Right click on the image and open in new tab to view it larger.
![API Events](http://i.imgur.com/6sz6ZgJ.png)

View the Custom events as a Time Series by running a query similar to the one shown below.
![Custom Events](http://i.imgur.com/JeXd6VD.png)