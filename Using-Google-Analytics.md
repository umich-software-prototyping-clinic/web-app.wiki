# Website analytics using Google Analytics

To use Google Analytics, you first need to host your website. A free way to do this is through Github.

## 1. Host a site on Github Pages
Create a Github account download the Github desktop app if you haven't already. Follow these instructions to host your own site! 
https://pages.github.com/

You can move our example app code into your repository and sync. Your website URL should be username.github.io

Check that your website is working!

## 2. Set up Google Analytics
Google Analytics is a powerful tool for tracking information about your website's users and traffic. 

To get started, go to https://www.google.com/analytics/, click sign in and choose "Google Analytics". Sign up for Analytics with your Gmail account. 

Next, get your tracking ID, and paste the tracking code in to your website's html file.  

![tracking](http://i.imgur.com/ipQ6G5f.png)

Now, traffic information on your website should be sent to your Google Analytics Dashboard.  

NOTE: If you have certain adblockers or filters enabled, analytics  of your site may not be sent to Google!  

![ga](http://i.imgur.com/esRylUS.png)

Check that your analytics code is working by going to the Real Time tab in the Analytics dashboard. It should have at least one active user if you are active on your website.

You now have Analytics for your site!

## 3. Learn the Features of Google Analytics 

Google provides many tutorials and documentation on the analytics dashboard itself.

**-The Real Time tab on the left sidebar provides real time data on your users. This is the tab you should use for testing your analytics!**

![rt](http://i.imgur.com/ID3Vque.png)  



**-The Audience tab describes the user demographics.**

![a](http://i.imgur.com/I7SYN9E.png)  



**-The Behavior tab describes how users behave on your site. Custom events such as button presses can be sent via your app as described in [this](https://developers.google.com/analytics/devguides/collection/analyticsjs/events#overview) page.**

![b](http://i.imgur.com/mAwTZQW.png)

##4. Set user id tracking
Google analytics can track a user by a unique user id. Parse provides unique ids to each user account, so use that as the analytics id. This allows you to track individual actions by a user, so use it with caution. Google requires that you inform users and allow them to opt out in order to use this feature, so take that into consideration when adding it to you site.

The guide is on [this page](https://support.google.com/analytics/answer/3123666). You can get the parse user id with `Parse.User.current().id`

You can switch to the userid view with this menu, accessed by clicking on your account name.

![](http://i.imgur.com/hsTnYMs.png)
