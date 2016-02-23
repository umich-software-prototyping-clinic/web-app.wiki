# We will sign up for Parse
You need your own parse account to use the template app. Accounts are free, but Parse starts charging after a certain level of activity. For an MVP, you will not reach that threshold.

1. Go to <a href="http://parse.com/" target="_blank">parse.com</a> and click the 'start now for free' button
**IMPORTANT: Right now there is currently no way to create accounts so you should use these login credentials. username: pvsingh94@gmail.com, pw: eecs498w16**
2. Signup and enter an app name. You can change the app name later if you need to.
3. Add a user
**In the Core tab, add a User class.**
![](http://i.imgur.com/zi3u66y.png)
![](http://i.imgur.com/n0hLMDn.png)
![](http://i.imgur.com/y1ZtNEp.png)
**Add a firstname column** - The name should be 'firstname' 
![](http://i.imgur.com/EOi16GO.png)
![](http://i.imgur.com/KMQaVwT.png)
**Add a lastname column** - The name should be 'lastname'
![](http://i.imgur.com/fQGcXhA.png)
3. Get your keys
**Go to the settings tab. Then go to the keys page.**
![](http://i.imgur.com/1zypkvT.png)
**Copy down the Application ID and JavaScript Key. Don't publish these because they identify your program to Parse.**
You can simply paste the keys into a word document or some other temporary place. The copy button may not work, but selecting the text, right-clicking and selecting copy should work if this is an issue.
![](http://i.imgur.com/iERl043.png)

# Add keys to the app
### You should have the two keys from the [parse guide](https://github.com/umich-software-prototyping-clinic/web-app/wiki/Parse-Setup). If you don't have these, complete that guide and come back here.
1. Open the project in SublimeText
Open **SublimeText**, and use **File > Open**. Select the **web-app-master** folder and click the open button. This will open the whole folder for easier navigation.
2. Open the file **key_example.js**. This is an example key file. You will need to paste your keys in the file.
![](http://i.imgur.com/PcA05nU.png)
3. Use **File > Save As**. Save the file as '**keys.js**'
![](http://i.imgur.com/dALxRVp.png)

## Now your app can talk to Parse!
You can now go to step 5 in the [setup guide](https://github.com/umich-software-prototyping-clinic/web-app/wiki)