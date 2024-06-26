With Satergo, you have the option to add an additional "BIP39 passphrase" or "mnemonic password" to your seed phrase. Meaning, you extend the seed with a passphrase.

A passphrase is different from your 12-24 word seed phrase. It is an optional, advanced security feature that allows you to create a new wallet by adding an additional word to a 12-24 seed phrase. It is a standard feature described in Bitcoin's [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) and is supported by some Ergo wallets but not all.

Think of it as an additional word to your seed phrase that can be anything.

Your seed phrase by itself is technically a wallet with an empty ("") passphrase. And as such, is a valid wallet. Adding a passphrase creates a different brand new wallet on top of your seed.

Thus, you can have one single seed with multiple passphrases to create multiple different wallets. Each wallet would be designated by a different passphrase.

To make a wallet with an extended passphrase in Satergo, start by creating a new wallet. After writing the name and wallet password, click "Initialize", expand the "Advanced options" and turn on the "Extend this seed with a passphrase" option. Then, enter your desired passphrase.

To restore a wallet that was made with an extended seed, click the text under the seed phrase input in the restoration page that says "Click here if you extended your seed phrase with a passphrase when you created the wallet" and write the passphrase you used when creating your wallet. 

New wallets will default to generating a seed phrase without an extended passphrase.

### Sources:
- https://www.blockplate.com/blogs/blockplate/what-is-a-bip39-passphrase (Retrieved 26 June 2024)
- https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki (Retrieved 26 June 2024)