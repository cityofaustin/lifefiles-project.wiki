
## App Settings
Logo
Upload any logo image for the app.  This image will be used in several locations including in the upper left corner of the app interface. 

## App Title
This will update the app title across the app as well as in the page title on the browser tab.

## Accounts
This is a list of all the user accounts on your app.  You can use this section to make updates for user names, email or account types, or to remove users.

## Document Types
When a user uploads a document they must chose what type of document it is.  This selection will serve as the document title.  Make sure to pick document types that are relevant to your users, and will have easily recognizable titles.  For each doc type you will need to select the following features:
#### Is the document 2-sided

#### Does the document have an Expiration date

#### Is this a Protect document type
There are some documents that require extra sensitivity.  These documents will be made not visible for sharing to any helper.

#### Is the document a Recordable document with the state government
This question has to do with notarizations.  When a notary uses this app to make a digital notarization of a document, it makes a certified copy by default.  However certified copies cannot be made of recordable documents.  So in the event that the document is recordable, the app will make a “copy certification by document custodian.”  Each state has a different list of what documents they deam to be recordable.  This information can be found at the secretary of state’s office for each state.  
The state of texas lists the following documents to be recordable:

- Military records
- Drivers’ licenses
- Official School records and transcripts
- Real Estate documents such as deeds and mortgages
- Probated Wills
- Marriage or Divorce Decrees
- Birth and Death Cerficates


## Account types
The app has two types of user roles: Owners, and Helpers.  Depending on your specific use case you are able to create as many account types as needed within those roles and then set specific permissions for those roles. 

## Owner View Features
This is where you can set what features are viewable to each account type.  If you deselect an item, then the clickable feature will be removed from their view

## Helper View Features
This is where you can set what features are viewable to each account type.  If you deselect an item, then the clickable feature will be removed from their view

## Owner Core Features
This is where you can set what actions are allowable to each account type, such as who can share and who can upload a document.  If you deselect an item, then the clickable feature will be removed from their view

## Helper Core Features
This is where you can set what actions are allowable to each account type.  If you deselect an item, then the clickable feature will be removed from their view

## Wallet
In order for the app to write to a blockchain, fees must be paid each time.  These blockchain fees are paid from a blockchain wallet.  You will need to create a wallet just for this app.  

To attach a wallet to the app.  Input its private key in the Wallet Private Key field.

### Funding
You can check the funding ballance of each type of supported token here.  The app works with two different types of blockchain: the Etherium mainnet, and the RSK mainnet.  If you would like to fund the fee payment for your users can do so by adding Etherium or RSK to your wallet.  If the you would like the users to pay for their notarizations themselves, you can leave the wallet empty.

### Funding order of operation.  
The application first checks to see if there is a balance in the admin wallet.  If there are no funds in the admin wallet or the admin wallet is not setup then the application prompts the user for payment of the fee.

Note: even if no blockchain is enabled users can still create notarizations which will be stored in a public S3 bucket.


