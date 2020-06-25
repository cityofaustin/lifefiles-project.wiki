[**HOME**](Home) > [**MYPASS SETUP GUIDE**](Setting-up-Snowplow)

![https:github.com/cityofaustin/mypass/github-wiki/images/setup.png]

Setting up Snowplow is a 5 step process:

1. [Setup a Accounts](#step1)
2. [Deploy on Heroku](#step2) 
3. [Intialize MyPass](#step3)
4. [Domain Name Resolver](#step4)
5. [Setup Multipath Login](#step5)

<a name="step1" />

## Step 1 Setup Accounts
![https:github.com/cityofaustin/mypass/github-wiki/images/setup1.png]

## Step1a: Setup AWS account. 
Any document storage solution requires a simple storage container.  Although there are several options to choose from including Google Cloud, and Microsoft Azure, we configured our app to use Amazon S3.

1. Login or signup for an AWS account.  If you don't have an account follow these steps to [set one up](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/)  
2. Create S3 Bucket for documents.  Here are the instructions for [creating an S3 bucket](https://docs.aws.amazon.com/AmazonS3/latest/user-guide/create-bucket.html)  You can name the bucket anything you want, we suggest having the word “document” somewhere in the name will help you manage this in the future. Remember the name bucket name you selected as you will need this in a later step.
3. Create S3 Bucket for profile. Follow those same steps from above to create another s3 bucket for profile images.  You can name the bucket anything you want, we suggest having the word “profile” somewhere in the name will help you manage this in the future. Remember the name bucket name you selected as you will need this in a later step.
4. SMS service setup.  In order to support two factor authentication, there are time that the application will need to send out an SMS message to a users phone number.  There are several options for these services including twilio and others, but this guide we are going to show you how to set this up on AWS.  Follow these instructions [setup SNS service](https://docs.aws.amazon.com/sns/latest/dg/sns-setting-up.html)
5. Register domain name.  On any service of your choice you can register your domain name.  Services include go-daddy, namecheap or many others.  For this guide we are going to show you how to setup one with [route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/getting-started.html)



<a name="step1b" />

## Step 1b: Setup gmail account
The application often uses email to interact with users, either for two factor authentication, password resets, or user alerts.  Once a top level domain is registered and established this step will not be needed, until then this step is required to ensure that emails sent out by the site don’t immediately get flagged as spam.

1. Setup gmail
2. Less secure apps security / Setup API key


<a name="step2a" />

## Step 1c: (optional) Setup ether wallet
One of the features of this app is to provide a tool for a registered notary to create and issue digitally notarized documents.  Notarization tools require a decentralized ledger to record an immutable timestamp.  For this we use the Ethereum blockchain.  If you don’t plan on using notarizations then feel free to skip this step

1. Setup ether wallet
2. Fund wallet


<a name="step2b" />

## Step 1d: (optional) Setup ENS
MyPass allows individuals to link their attestation of identity to any ethereum name service they choose.  If you would like to provide an ENS for people to start from, you can set one up using the following steps.  This step is optional as ENS is only one option of many for linking public keys to a name. 

Instructions: (optional) setup ens

<a name="step2" />

##Step 2. Deploy to Heroku. 
![https:github.com/cityofaustin/mypass/github-wiki/images/setup2.png]

Once the accounts are set up its time to deploy the application in the cloud.  There are many different ways to do this step, but for simplicity we set up a one click deploy to heroku button.  That way heroku does all the heavy lifting of setting up the servers, databases, and SSL.   

1. Deploy on heroku 
Button
2. Follow the guided steps to configure the application with all the account information
	* Setup heroku account / login
	* The setup will automatically generate an Application secret key (auth key) make sure to write this key down as you will need it later
	* Input required: Site name.  This can be your domain name, but its doesnt have to be.
3. Once you click ok, heroku will deploy the application and give you a custom URL. 



<a name="step3" />

## Step 3: Initialize MyPass.
![https:github.com/cityofaustin/mypass/github-wiki/images/setup3.png]

Copy the endpoint URL from step 2 and paste it in a browser.  This will open up the one time configuration page for MyPass. Go through the inputs and fill out the account information from the previous steps

1. AWS creds
2. Admin Username / password
3. Aws document bucket name
4. Aws profile images bucket name
5. (optional) permanent api key
6. (optional) ether funding private key
7. (optional) ether ens domain private key
8. email address / password
9. SMS credentials


<a name="step4" />

## Step 4. Configure domain name resolver
![https:github.com/cityofaustin/mypass/github-wiki/images/setup4.png]

Once you have a domain name, and an endpoint, you will need to follow the next few steps to connect the two.  https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-getting-started.html  


<a name="step5" />

## Step 5: Multipath Login
![https:github.com/cityofaustin/mypass/github-wiki/images/setup5.png]

This step is optional but recommended.  If you end the setup process here, you can open the app and use it as is.  To log in, a user must enter a username and password.  However, our research found that remembering passwords can be very difficult for people experiencing the trauma of homelessness.  The next several steps will setup an Oauth server that enables multiple login options in an attempt to make authentication more accessible to people who struggle with remembering passwords, while at the same time, not sacrificing security.

<a name="step5a" />
##Step 5a: Deploy Oauth server on heroku.  
1. Click on “deploy oauth server in heroku.”  Just as before this will start a server, database and SSL for the oauth application.  
[Button]
2. Follow the on screen prompts and fill out the inputs that heroku needs and click next to get an endpoint URL for your Oauth server.
Input required: Site name
3. Once you click ok, heroku will deploy the application and give you a custom URL.

<a name="step5b" />
##Step 5b: Initialize Oauth.
Copy the endpoint URL from step 5a and paste it in a browser.  This will open up the one time configuration page for Multi Path Login. Go through the inputs and fill out the information about the main application to connect this login feature to MyPass

1. Input auth secret from step 2
2. Input endpoint URL for mypass from step 2
3. Once you click Click next, the multimodal page will be setup and will mypass will automatically redirect users here when they click login

<a name="step5c" />
##Step 5c. Log into mypass admin
Open mypass in your browser.  For this set you will use the domain from step 4 and add ”/admin” to the URL for example: http://{domain.com}/admin  Log into the page with the admin username and password that you created in step 3. Once here there is one last piece of initialization required: Enter the endpoint URL for the Oauth server, so that the two applications can be fully linked.  This is the URL that you created in step 5a.

1. Input URL for Oauth server
2. Click DONE

## The MyPass setup is complete!
![https:github.com/cityofaustin/mypass/github-wiki/images/setup.png]
![architecture][conceptual-architecture]

You now have all Mypass subsystems working!

[conceptual-architecture]: https://d3i6fms1cm1j0i.cloudfront.net/github-wiki/images/snowplow-architecture.png
[webhooks-defn]: http://en.wikipedia.org/wiki/Webhook
