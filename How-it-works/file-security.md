#File Security

## MyPass Encryption

MyPass has implemented an end to end document encryption and sharing mechanism, without having a user’s private key stored on their device permanently. 

Once a user is logged in and properly authenticated we allow them to call an api called get-encryption-key. This returns their private key that has been stored in an encrypted file store called vault. A user can also opt out of the provided api call and use their private key locally if they choose to do so. This allows for fully trustless zero knowledge of a user's documents and allows them to be truly in control of their documents. We can’t open the files even if we were demanded to. 

Once the mypass frontend has the encryption keys it then does a lot of heavy lifting on the front end client side to ensure documents are encrypted and compressed correctly. Encryption is also done for users to share files to another user using another user’s public key. This way, the only person who can open your document is the person you shared it with.


Learn more about [[How It Works]] and [[How To Use]].