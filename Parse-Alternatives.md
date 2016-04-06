##Full Alternative
[back4app](https://www.back4app.com/) provides all Parse services. There is a free tier which will work well for any MVP, however, the paid tiers start at lower use levels than Parse, although for less cost ($14.99 for first tier of back4app vs. $100 for paid tier of Parse)

## Steps to Host a free parse
The ideal situation would be for the clinic to host a full version of parse using the open source software that Parse released on [github](https://github.com/ParsePlatform). The [parse-server-example](https://github.com/ParsePlatform/parse-server-example) project is a quick start package for starting the parse server, however, this does not include the dashboard.

##Progress Thus Far
The [parse-server-example](https://github.com/ParsePlatform/parse-server-example) is easy to start, and requires no command line. However, the automated deployment does not use secure keys, a feature which requires minimal coding. The readme provides instructions for this.

The [dashboard](https://github.com/ParsePlatform/parse-dashboard) can run locally with configurations for an existing parse project or server. Deployment setup requires https, which is not well documented. With some effort, we have an example [dashboard running](http://ec2-52-38-103-81.us-west-2.compute.amazonaws.com/). The username is "user1". The password is "pass". **Please Note** this setup is not secure, and the data may be read by anyone. You will need an https certificate, which require a domain under your name. One solution is to simply run the dashboard locally for yourself when you need to use it.

The two projects are not combined. Combining them requires listing them both as npm dependencies, and modifying the main script (start tag in package.json), so that it starts both programs together. This lets both run on one server on different ports. The main script could also be modified to [generate](https://github.com/klughammer/node-randomstring) and use random strings. 

AWS elastic beanstalk could be used to recreate a "deploy to AWS" button, however, on initial research it is unclear how to set this up. The combined project would need to be packaged in node module, which, along with default server configurations, would need to be made available for others to copy to their own accounts. 

##Issues and Questions
In order to provide a parse in a nice easy to use package for entrepreneurs there are a number of issues and unresolved questions. These are explained below.

###General
The parse dashboard and server need to run over https
* AWS may [handle certificates](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/configuring-https.html), however, these would need to be created
* Real certificates require a domain and money for the certificate
* Self signed certificates generate a warning in browsers

Parse Server and Dashboard require one server per app
* This is a result of the project structure
* It is designed for users to set up for themselves
* At minimum, the dashboard and server could be run on one server on separate ports

Parse Server and Dashboard are separate
* Each project builds and runs as a standalone program
* Some work with the node configuration and startup is required to tie them together

###For one class
Script many deployments
* The projects currently do not have an automated way to set keys and passwords
* This could be scripted

Need to package server and dashboard as one entity
* To use elastic beanstalk, each project needs to be bundled in one app
* Alternatively, could use two instances for server and dashboard

###As general solution
Want to provide easy to use, click to start parse
* Anyone could use it, at anytime
* Would cover their own AWS resources

Need packaging
* Configure projects and deployment to be fully-automated
* Need to automate keys and passwords
* Need automated or easy certificates
