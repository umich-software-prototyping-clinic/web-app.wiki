# Host a Parse API with [back4app](https://www.back4app.com/)



1. **Sign up** for an account on [back4app](https://www.back4app.com/)
2. In the apps tab, press **Build new Parse app** and enter an app name. You can change the app name later if you need to.
![newapp](http://i.imgur.com/f8fqjwr.png)
3. Go back to the apps tab and click on your app to view it. Click on **Parse Dashboard**. You can now use the Parse Dashboard normally!
![newapp](http://i.imgur.com/aPVR1dq.png)
3. **Note that there is already a User class, under Browser**   
 In Dashboard, Core tab, left panel note there is a class created for you called "User"
![](http://i.imgur.com/EHDdEaR.png)
![](http://i.imgur.com/JF8Qf1D.png)


 **Note that there is already username column**
![](http://i.imgur.com/f9tyl0U.png)
![](http://i.imgur.com/wWtkZlj.png)


5. **Get your keys:** Go back to your back4apps dashboard. Then go to the core settings and server page.
![](http://i.imgur.com/YBVoL9d.png)
**Copy down the Application ID, JavaScript Key, and REST API keys. Don't publish these because they identify your program to Parse.**
You can simply paste the keys into a word document or some other temporary place. The copy button may not work, but selecting the text, right-clicking and selecting copy should work if this is an issue.


# Add keys to the app
1. Open the project in SublimeText
Open **SublimeText**, and use **File > Open**. Select the **web-app-master** folder and click the open button. This will open the whole folder for easier navigation.
2. Open the file **key_example.js**. This is an example key file. You will need to paste your keys in the file.
![](http://i.imgur.com/J0WrRQr.png)
3. Use **File > Save As**. Save the file as '**keys.js**'
![](http://i.imgur.com/HDV0JRm.png)

## Now your app can talk to Parse!
You can now go to step 5 in the [setup guide](https://github.com/umich-software-prototyping-clinic/web-app/wiki)