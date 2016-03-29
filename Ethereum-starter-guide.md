# Ethereum in 15 minutes

## The Goal
Providing a guide for the initial Ethereum set up to do the fun stuff: deploying contracts, mining, send and receiving ether, and so on. We'll be focusing more on _the actual commands to play with Ethereum_ and less on the high-level explanations of how it works / what it is.

## Why?
I spent many hours figuring Ethereum out which could have been avoided had I found a tutorial that suited my needs. While there is plenty of stuff out there, I found nothing was short and to-the-point enough for my taste.

## Audience
Those starting now. Some computer science knowledge is useful but **this is really supposed to be accessible to a tech-savvy non-coder**.

Note: this tutorial is for Mac users.

## End Goals
By the end of this, you should have:
* Ethereum accounts with ether (we'll also send ether between those accounts);
* Deployed a basic contract;
* Tools to further explore Ethereum on your own


# 1) Downloading Ethereum

To get started we must download Ethereum. That can be done by opening the Terminal (look for it on Spotlight).
In the Terminal, paste the following command:

`bash <(curl -L https://install-geth.ethereum.org)`

# 2) Creating a folder (keeping things organized)

In the Terminal, type

`mkdir testchain`

We are telling the computer to create a folder (a.k.a. **m**a**k**e a **dir**ectory - in computer science terms) called "testchain". 
Now the folder is created, we want to put navigate inside it. To do this, simply type

`cd testchain`

# 3) Creating the genesis.json file

We now want to create the genesis file inside the testchain directory. A genesis.json file is essential as it provides the starting point for our private blockchain. To do this, type

`nano customGenesis.json`

Copy this

    {
	    "nonce": "0x0000000000000042",
	    "timestamp": "0x0",
	    "parentHash":
	    "0x0000000000000000000000000000000000000000000000000000000000000000",
	    "extraData": "0x0",
	    "gasLimit": "0x8000000",
	    "difficulty": "0x100",
	    "mixhash":
	    "0x0000000000000000000000000000000000000000000000000000000000000000",
	    "coinbase": "0x3333333333333333333333333333333333333333",
	    "alloc": {
	    }
    }

and paste it in the Terminal. To save our new file and exit, simply hit Ctrl-X. Then type "Y" and hit Enter.

# 4) Opening geth

There are many Ethereum clients (i.e. ways of interacting with Ethereum). The most popular currently is geth, so that's what we'll use here.
To open geth we can run:

`geth --genesis customGenesis.json --rpc --rpcport "8080" --datadir testchain --nodiscover --networkid 1234  console`

# 5) Creating accounts and exploring Ethereum!

We are now able to play around with Ethereum! 
First, let's **create an account**. To do this, we simply type

`personal.newAccount("harrypotter")`

This command creates a new account, which has as its password "harrypotter" (not an amazing password for security but checks the other boxes).

Now, let's run this command again and create another account (you'll see why in a second).  
Since we just created this account, we shouldn't have any Ether on it. Let's confirm that by typing

`eth.getBalance(eth.accounts[O])`

The response should be 0, like we thought. However, not having money doesn't allow us to do much so let's get some.
For that, let's start **mining**. It is very simple, just type

`miner.start()`

and off we go! It may take a while, that is normal. Also, you'll see many things appearing in the Terminal - that's fine as well.
After a few minutes, let's type

`miner.stop()`

which will predictably, stop the miner. 
Mining is compensated by receiving Ether, so we should now have some balance. Let's confirm that by running once again

`eth.getBalance(eth.accounts[O])`

Do you see your money there? Awesome.

Let's now try to transfer money between accounts. To do that, we must send a transaction. Now is also a good time to simplify or lives a little bit. You might have guessed by now that

`eth.accounts[0]`

returns the first account you created. However, typing this everytime we want to refer to the account is boring: it's like typing someone's phone number over and over without going for the contact name. However, we can fix that. Simply type

`yourname = eth.accounts[0]` 

replacing yourname with your name. 
To see that it is the same as writing eth.accounts[0] type

`eth.getBalance(eth.accounts[0])`

and 

`eth.getBalance(yourname)`

See? It's simpler and more intuitive.

Now, let's name the other account we created before. Let's now do

`anothername = eth.accounts[1]`

Finally, let's try sending some money between these two accounts (100, to be exact)! To do that, let's write

`eth.sendTransaction({from: yourname, to: anothername, value: 100})`

You'll be prompted to unlock your account. If you followed this, the password should be "harrypotter" so just type that (the Terminal does not react as you type but that's normal - simply type and hit enter).

Let's now check the balance of the receiving account to see if the money went through. We do this with

`eth.getBalance(anothername)`

It is still at 0! Why? The reason is that we need to mine this transaction into the blockchain. We already know how to do this.

`miner.start()`

Wait a few seconds... Then run

`miner.stop()`

Let's now check the balance of the other account with

`eth.getBalance(anothername)`

Do we have 100 now? Perfect.

# 6) Tips and tricks

As you can imagine, and have probably wondered by now, knowing all these commands by memory is not feasible (especially considering we've only covered 0.1% of them). The thing is, you don't have to. There's a good cheatsheet built in.
Remember when we created the account with 

`personal.newAccount("harrypotter")`

If we simply type

`personal`

we get the following response

    {
      listAccounts: ["0xd079u5c6cbc9cfb0f750b85afb3b9a1961c51218", "0x7e34369909d6eefee7a3df9fe780f96b2bb730af"],
      getListAccounts: function(),
      newAccount: function(),
      unlockAccount: function()
    }

Look what is there: the newAccount()! Basically, if you forget you only have to type 

`personal`

to see the options personal provides (for the more literate: personal is a JavaScript object, and newAccount is one of its methods). 
Typing

`web3`

or 

`eth`

should show you the options for these, respectively.