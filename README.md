# MoneroSpendkeyDerive
Hey, body every! Are you SICK and tired of lack of support for brain wallets? Don't you wish Monero would just take a goddamn single private spend key to recover a wallet instead of three bits of information, or a long-ass seed phrase that you're totally gonna lose or get confiscated or something? WELL NOW YOU CAN!!!

A long long time ago, someone made a utility program that would do just that- from a single private spend key, derive verything else needed to recover your monero wallet! 

But as with all kingdoms, like what happens in Dragon Quest Builders for example, projects die. And their ruins languish forever. 

Well now, we've attempted to bring back this project into the modern world! Many things have changed in the monero source code since then... 

the good news is.. it compiles! And it works as far as spend key to seed phrase! Hooray! 

## To Compile:
- First you shall have to edit the include paths in Cmakelist.txt to point to monero source.
- You also need to edit the lib directory to point to the lib files which you only get from building monero, so you basically have to build monero first.
- You will need to install all dependencies that monero relies on.
- You also need libhid-usb, but that SHOULD come as part of your Linux package
- I dont think this supports windows yet.
- Then run
- 'cmake .'
- Lastly, run 'make'
- We include a binary of course. Obviously one should try to limit how much one trusts binaries and always build from source for production, but if you just want to test a throwaway private key, sure. We provide a binary for convenience.

## Usage:

./spendkey -s [YourPrivateKeyHere]

## TODO (UPDATED 5/11/2026): DISREGARD THE BELOW. AFTER MUCH THOUGHT AND CONSIDERATION, A BLOCKCHAIN-AGNOSTIC METHOD FOR BRAIN WALLETS IS BEING DEVELOPED.
- Windows support?
- GUI. Because having to erase your private key from history everytime you run this command really really sucks.
- Really why the hell was this not a GUI program? What is it linux devs and cmdline tools???

