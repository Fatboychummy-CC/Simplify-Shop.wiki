[[return to Setting-up-your-shop|Setting-up-your-shop]]
***
This is a simple file, all it needs to do is:

* return your kristWallet PrivateKey
* return your krist public krist address

like so (and in this order):

`return "string_privateKey","string_public_krist_address"`

## Why do I need to put in my private key?
Refunds with simplify-shop are non-negotiable.  Refunds will be enabled, or you will not use the shop.  The shop requires your privatekey in order to issue refunds from your kristwallet.

## Why do I need to put in the public krist address? Can't you just use k.makev2address()?
This is in the case of typos.  If you type the wrong privatekey, your public krist address may resolve out to a different address.  Likewise, if you type the wrong public krist address, your private key will resolve to a different address.  The shop makes sure the two addresses resolve out to be the same thing, and will error if one of them does not equal the other.

**(Typos are bad, guys, I'm trying to help you avoid them)**