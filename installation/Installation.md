[**HOME**](Home) > [**Installation**](Installation)

[[/installation/images/setup.png]]

Setting up MyPass is a 4 step process:

1. [Setup a Accounts](#step1)
2. [Multipath Login Installation](#step2)
3. [MyPass Application Installation](#step3)
4. [Domain Name Resolver](#step4)

This setup guide integrates the Multipath Login Server with the MyPass application.  These two can be run independently in which case a user must simply enter a username and password to login into the MyPass service.  However, our research found that remembering passwords can be very difficult for people experiencing trauma.  Installing the login server will setup an Oauth server that enables multiple login options in an attempt to make authentication more accessible to people who struggle with remembering passwords, while at the same time, not sacrificing security.

<a name="step1" />

## Step 1 Setup Accounts
[[/installation/images/setup1.png]]

In the next several steps we are going to set up accounts with some of the external services required to make MyPass work.  Things like hosted databases, simple storage, email providers, domain registration, and SMS services.  In the development and launch of MyPass, we chose providers such as Amazon, Atlas, and Heroku for many of these services.  It is important to note that The City of Austin does not officially endorse any of these service providers, and we attempted to make the application as modular as possible such that any other provider can be used per the choice of the administrator. 

<a name="step1a" />

## Step1a: Setup AWS account.
Any document storage solution requires a simple storage container.  Although there are several options to choose from including Google Cloud, and Microsoft Azure, we configured our app to use Amazon AWS S3.

1. Login or signup for an AWS account.  If you don't have an account follow these steps to [set one up](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/)  For all parts of the application to work properly you will need to set your Region to East-1.  At the time of this writing, not all features are supported in all regions

2. Once logged in you will need the ACCESS KEY and the SECRET KEY. These can be found [here.](https://console.aws.amazon.com/iam/home?region=us-west-2#/security_credentials)

Under the Access Keys tab, click on "Create New Access Key".  Write these values down or copy them on a notepad as you will need them later

[[/installation/images/awskey.png]]

<a name=“bucketD” />

**Create private S3 Buckets for documents and profile**  
Once registered in AWS you will want to create an S3 storage bucket for documents.  Here are the instructions for [creating an S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/create-bucket.html)  You will want to use default options and permissions (Block All Public Access).  You can name the bucket anything you want, we suggest having the word “document” somewhere in the name will help you manage this in the future. Remember the name bucket name you selected as you will need this in a later step.

<a name=“bucketP” />

**Create a public S3 Bucket for notarization records.**
Follow those same steps from above to create another s3 bucket for profile images.  You can name the bucket anything you want, we suggest having the word “notarization” somewhere in the name will help you manage this in the future. Remember the name bucket name you selected as you will need this in a later step.

Just as before, you will want to use default options but this time unselect (Block All Public Access).  The data in this bucket will be publicly readable, so you will have to confirm this on the next screen.

<a name=“SMS” />

**SMS service setup.**
To support two-factor authentication, there is time that the application will need to send out an SMS message to a user's phone number.  There are several options for these services including Twilio and others, but in this guide, we are going to show you how to set this up on AWS.  First, go to this page [setup SNS service](https://console.aws.amazon.com/sns) and click on the button that says: "Get Started". That's it! The service is now enabled and the app will access it through the Access Key from before.

*Important to note that this service needs to be set up in region East-1 to work properly*



<a name="step1b" />

## Step 1b: Register Domain Name and Setup Email Server

If you already have a domain and email, then you can skip this step, we will show you where to enter the info later.  If you don’t have these, then you can register your domain name and set up an email host on any service of your choice.  The application often uses email to interact with users, either for two-factor authentication, password resets, or user alerts.  There are lots of services that you can choose including Go-Daddy, NameCheap, Route53, or many others.  For this guide, we are going to show you how to set up one with [google domains](https://domains.google/getting-started/email/) as they make the domain and email integration really easy.  Just click on the link above and follow the instructions to set up a new domain and email.

<a name="step1c" />

## Step 1c: Setup MongoDB Database
As in the steps before there are many options available for hosted MongoDB Database.  For this step we are going to use Atlas, however, any hosted MongoDB service will work:  

- [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

Once you have set up an account you will want to initialize 2 databases.  On atlas you can do this by the following 4 steps:

**Create a Cluster**

[[/installation/images/mongoCluster.png]]

**Whitelist a connection IP Address**
Once a cluster is created, to to the Network Access Tab under security to add an IP address to the whitelist.  For this step you will want to choose open access, we will be changing this later, once the application is setup. 
[[/installation/images/mongoIP.png]]

**Create a Database User**
Create a user and a password.  Be sure to write down this password as you will need it later.
[[/installation/images/mongoUser.png]]

**Add a connection**
[Select connect, and choose "Connect your Application"]( https://user-images.githubusercontent.com/72824122/99006955-4491a700-2511-11eb-9fd9-cf49b9ba2166.png)
Copy the connection string and store it somewhere you will need to edit this with your password and database name in later steps

[[/installation/images/mongoURL.png]]

  mongodb+srv://youruser:youpassword@yoururl.mongodb.net/{OauthName}
   
<a name="step2" />

## Step 2: Multipath Login Installation

[[/installation/images/setup2.png]]

This step is optional but recommended.  If you skip this step you will still be able to use the app normally.  To log in, a user must simply enter a username and password.  However, our research found that remembering passwords can be very difficult for people experiencing the trauma of homelessness.  The next several steps will setup an Oauth server that enables multiple login options in an attempt to make authentication more accessible to people who struggle with remembering passwords, while at the same time, not sacrificing security.

Once the accounts are set up it's time to deploy the application in the cloud.  There are many different cloud options for this step, but for simplicity, we set up a one-click deploy to Heroku button.  That way Heroku does all the heavy lifting of setting up the servers, databases, and SSL.   

### 2a. Deploy on Heroku
Start by [creating an account](https://signup.heroku.com/) if you don't have one already. 

Once logged in, click this button to deploy in Heroku

[![Image of Heroku One-Click Deploy](https://www.herokucdn.com/deploy/button.svg)](https://www.heroku.com/deploy/?template=https://github.com/cityofaustin/Trauma-Accessible-Login/tree/main)

This will open up a custom deployment screen in Heroku.

1. Add your App Name to your choosing. 
    *If you are using a Heroku URL insert the party after https:// and before the .herokuapp.com* 
    *Example: (https://mypass-oauth-33.herokuapp.com/  -> mypass-oauth-33)*
2. Click the “Deploy App” button

[[/installation/images/herokuMM1.png]]


After a few minutes, the initial app deployment will be complete and you will see the deploy app screen.

1. Click on the “Manage App” button

[[/installation/images/herokuMM2.png]]


1. Click on the **“Settings”** tab at the top.
2. Scroll down and click on **“Reveal Config Vars”**

[[/installation/images/herokuMM3.png]]


<a name="step2b" />

### 2b. Configure Variables
In the Key:Value table enter the following Keys and Values

<a name="authsecret" />

1. Copy the AUTH_SECRET you will need this later for the backend setup so both apps can verify authenticity.

<a name="appname" />

2. Add key REDIRECT_URI and set the value of the full backend URL of your application.  For this step you will need to come up with an app name for your application (not Oauth) then format this name in the URL with the format below:

https:// {application app name} .herokuapp.com/index.html

    example: (https://mypass-backend-33.herokuapp.com/index.html) 
Make sure to write this **app name** down as you will need it in later steps.

3. Add key MONGODB_URI for the value you will need to edit the string from before to create a connection for this database.  To create this string you will need the following information:

- The database **username**
- The user **password**
- The database name or **dbname**: for this, you can choose any name you want.

Fill in the information from above into the string DB connection string from [Step 1c]](#step1c) 

When filled out, the table will look like the example below.  *NOTE the keys need to be exactly as bellow but you will need to populate the VALUE side with your own values.*

[[/installation/images/herokuMM4.png]]

*Important note: the keys need to be added in the order shown or the application won't deploy properly.*

Congratulations the Oauth server is setup!  Next move on to the MyPass application deployment.

<a name="step3" />

## Step 3: MyPass Application Installation

[[/installation/images/setup3.png]]

Once the Multipath Login server is set up it's time to deploy the application in the cloud.  

<a name="step3a" />

### 3a. Deploy on Heroku

1. Click on “deploy O-Auth server in Heroku.”  

[![Image of Heroku One-Click Deploy](https://www.herokucdn.com/deploy/button.svg)](https://www.heroku.com/deploy/?template=https://github.com/cityofaustin/mypass/tree/main)

This will open up a custom deployment screen in Heroku.

1. Add your App Name to your choosing. 
    This is the app name that you created in step 2b above [step 2b above](#appname)

2. Click the “Deploy App” button

[[/installation/images/herokuAP1.png]]


After a few minutes, the app will have successfully deployed

1. Click the Manage App button to start configuring the app 

[[/installation/images/herokuAP2.png]]


<a name="step3b" />

###3b. Configure Variables

1. Click on the *“Settings”* tab at the top.
2. Scroll down and click on *“Reveal Config Vars”*

[[/installation/images/herokuAP3.png]]

In the Key:Value table enter the following Keys and Values

1. Edit the AUTH_SECRET key to be the SAME as the O-Auth backend AUTH_SECRET key that you wrote down earlier from the [Oauth config setup](#authsecret) 
2. Add key ADMIN_EMAIL and for the value, choose the email of the primary administrator for the app
3. Add key ADMIN_PASSWORD and for the value, choose a **very secure master password.** This password will be used to set up and access the whole system.
4. Add key AWS_ACCESS_KEY_ID and set the value with the Key from AWS [Step 1a](#step1a)
5. Add key AWS_SECRET_KEY and set the value with the Key from AWS [Step 1a](#step1a)
6. Add key AWS_DOCUMENTS_BUCKET_NAME and set the value to the bucket name you chose for the storage of [documents](#bucketD)
7. Add key AWS_PROFILE_IMAGES_BUCKET_NAME and set the value of the bucket name you chose for the storage of the user's profile
8. Add Key AWS_NOTARIZED_VPJWT_BUCKET_NAME and set the value to the bucket name for [notarizations](#bucketP)
9. Add key MONGODB_URI and set the value as the Application DB connection string from [Step 1c](#mongouri) 
10. Add key OAUTH_URL and set the values as the full URL for your O-Auth server this uses the format: https:// {Oauth app name} .herokuapp.com
11. Add key MYPASS_GMAIL_PASSWORD and set the value to the key that you set up in Step 1d

##### Optional Key value pairs
These next set of variables are required if your app plans to support decentralized notarizations.  To do this the app must write the record of any notarization to a blockchain in order to create an immutable timestamp. If you don't plan to support this feature then feel free to skip the next 3 key-value pairs

12. Add key INFURA_URI and set the value to your Infura API which can be created at https://infura.io/
13. Add key ETHER_GAS_STATION_API and set the value to https://ethgasstation.info/api/ethgasAPI.json
14. Add key ETH_FUNDING_PRIVATE_KEY for this value you will need to create any Etherium wallet and input the private key here.  **Important: make sure this key is secured or else someone can empty this account of all funding.**  

See an example vars table filled out below.  *NOTE the keys need to be exactly as bellow but you will need to populate the VALUE side with your own values.*

[[/installation/images/herokuAP4.png]]


<a name="step4" />

## Step 4. Configure domain name resolver
[[/installation/images/setup4.png]]

Once you have a domain name, and an endpoint, you will need to follow these [steps in Heroku to connect the two](https://devcenter.heroku.com/articles/custom-domains)
For MyPass you will need to use the Application endpoint, not the Oauth.  The MyPass application will automatically forward users who are not signed in to the Oauth server.


## The MyPass setup is complete!
[[/installation/images/success.png]]

You now have all Mypass subsystems working!
You can access the application through the following URL paths:
* Document Owner interface: {yourURL}/index.html
* Document Helper interface: {yourURL}/index.html/#helper-login
* Admin interface: {yourURL}/index.html/#admin-login

heads up: the app might take a few minutes to start up the first time, that is normal, its just Heroku applying all of the internal variables that were just setup

The next steps are to open up the Admin page and start setting up the application.  You can find a guide this which explains the admin setup [here](Admin-Setup)



