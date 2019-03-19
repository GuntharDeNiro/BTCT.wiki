## Gunbot wiki has moved to: https://wiki.gunthy.org 
### This page is no longer maintained. See you at the new wiki!

![image](https://user-images.githubusercontent.com/2372008/54634366-5b54d180-4a82-11e9-918f-dc4ef9e47809.png)# Managing API keys

> **Our wiki moved to a new address: https://wiki.gunthy.org - this version will soon be offline**

After the initial license registration, you can manage your own API keys and change them anytime. With GUNTHY token, license ownership is validated on the blockchain.



> #### Warning:
>
> **You are responsible for your own API keys and GUNTHY wallet.** Please understand that we might not be able to help you if you lose all your API keys and (access to) your wallet address. Make sure to follow all the security advise when setting up a wallet and properly save and backup the API key(s) used for Gunbot.

<hr>

> **Contents:**
>
> 1. [Registering API keys to a GUNTHY wallet address](#registering-api-keys-to-a-gunthy-wallet-address)
> 2. [Updating API keys](#updating-api-keys)
> 3. [FAQ](#faq)
> 4. [Steps to create a GUNTHY wallet](#steps-to-create-a-gunthy-wallet)



## Registering API keys to a GUNTHY wallet address

After your reseller registered an [[API key|api]] to be used for Gunbot, you can take control and update it yourself. This is how it works:

#### Step 1: Reseller registers your API key to be used with Gunbot.

For each exchange you use Gunbot on, your reseller initially registers the API key on the Gunbot license server.

#### Step 2. Create a GUNTHY wallet.

GUNTHY is an ERC-20 token, this means that most Ethereum wallets are compatible. You need to use a wallet you own, a wallet address at an exchange will not work.

Use this smart contract to add the GUNTHY token to your wallet: https://etherscan.io/address/0x3684b581db1f94b721ee0022624329feb16ab653

Contract address: <code>0x3684b581db1f94b721ee0022624329feb16ab653</code>

If your wallet software asks about the number of decimals to use for GUNTHY, enter 18.

Read more about the [steps to create a GUNTHY wallet](#steps-to-create-a-gunthy-wallet).

#### Step 3a. Enter your exchange API key(s) 

Enter your exchange key(s) on **Settings > Trading > Exchanges**.

In Gunbot, use your registered API key as master key. Optionally you can use a secondary API key for trading, this key needs to exist in the same exchange account as the registered API. 

![exchange-keys](https://user-images.githubusercontent.com/2372008/52206416-707ef380-287a-11e9-8f93-881abdbe9e5b.png)


#### Step 3b. Register your GUNTHY wallet address

Enter your GUNTHY wallet address on **Settings > Prefences > Gunthy Wallet**.

Enter **your** GUNTHY wallet address. All of your API keys are then registered to this wallet address. 

When you add registered keys to Gunbot after already having set your wallet address, the new keys are automatically registered to this wallet.

![image](https://user-images.githubusercontent.com/2372008/52208512-32390280-2881-11e9-96fb-29367a31d618.png)



#### Step 4. Receive GUNTHY airdrop

After you've added your wallet address, you'll receive an airdrop with the required amount of tokens for your license type.

These are the required amounts per license:
- Starter: 400 GUNTHY
- Standard: 1000 GUNTHY
- Pro: 1500 GUNTHY
- Ultimate: 2500 GUNTHY

> During the initial rollout of the new license system, airdrops are not yet automatic. Gunbot will work without a token balance until this process is fully tried and tested.


<hr>


## Updating API keys

To update your master key, you can simply choose a connected exchange and enter a new API key. 

The key is then automatically licensed to be used in combination with your GUNTHY wallet. The new key can be used immediately and is entered as Masterkey in your exchange settings. In case you use the same key as trading key, make sure to update this in the settings for connected exchanges.

**The API secret is only used to update your exchange settings.**

![image](https://user-images.githubusercontent.com/2372008/51823048-6ee38780-22de-11e9-9214-993debf69c5c.png)


<hr>


## Updating GUNTHY wallet 

If you need to switch to another GUNTHY wallet, you can update it on **Settings > Prefences > Gunthy Wallet**.

All of your registered API keys connected to the old wallet address will be registered to the new wallet address after updating it.


![image](https://user-images.githubusercontent.com/2372008/52209089-15053380-2883-11e9-9e71-1476b536210b.png)


<hr>


## FAQ


#### Are there costs involved when I update my API key?

No, when you manage your own API keys there are no costs for changing them.

#### How often can I update my API key?

You can update your API keys as often as you want.

#### Can I run multiple Gunbot instances using the same GUNTHY wallet?

Yes.

#### I have more than one registered API key for the same exchange, what to do?

If you have multiple registered API keys for the same exchange, each key needs to be registered to a different GUNTHY wallet. You must run multiple Gunbot instances to do so.

#### Can I change my API key to another exchange?

No. You can only change your API key to a new key from the same exchange.

#### Is it mandatory to register a GUNTHY wallet for my API keys?

This is a new system, it is currently voluntary to register a GUNTHY wallet and self manage your keys. Please be aware that this might change in the future as GUNTHY usage grows.

#### Can't I just use any wallet address?

Abuse will not be tolerated. Only use your own GUNTHY wallet address in Gunbot, not a wallet provided by an exchange. Using your own wallet address is the only way to receive and control the required amount of tokens.


<hr>


## Steps to create a GUNTHY wallet

To create a GUNTHY wallet, you must add a custom token to an Ethereum wallet and enter this contract address: <code>0x3684b581db1f94b721ee0022624329feb16ab653</code>.

Below you'll find short descriptions on how to do that with a few of the most used Ethereum wallet clients. 

**If you already have an Ethereum wallet, only the steps for adding a custom contract apply.**

- [Ethereum Wallet](#ethereum-wallet)
- [MyEtherWallet](#myetherwallet)
- [Metamask](#Metamask)
- [MyCrypto](#MyCrypto)



### Ethereum Wallet

#### Step 1: create an account

Click **Add Account** and follow all the security advice given.

![image](https://user-images.githubusercontent.com/2372008/51180588-eff75380-18c8-11e9-81b5-468596b2026c.png)

#### Step 2: add custom token

Go to **Contracts** and click **Watch Token** to add a new token.

![image](https://user-images.githubusercontent.com/2372008/51180761-97748600-18c9-11e9-9f01-8212e6054467.png)

Enter the GUNTHY token contract address and confirm.

![image](https://user-images.githubusercontent.com/2372008/51180811-c5f26100-18c9-11e9-80b3-59805a60f43a.png)

#### Step 3: copy address

Copy the account address using the **Copy address** button. Use this address in Gunbot.

![image](https://user-images.githubusercontent.com/2372008/51181359-406fb080-18cb-11e9-8b5d-9bd307180660.png)

<hr>

### MyEtherWallet

#### Step 1: create a wallet

Create a new wallet and follow all the security advice given.

![image](https://user-images.githubusercontent.com/2372008/51180120-c25dda80-18c7-11e9-8a5c-da0f25c7dac2.png)


#### Step 2: add custom token

Unlock your wallet and go to **Token balances** and click **Add Custom Token**. 

Enter the GUNTHY token contract address, as well as the token symbol (GUNTHY) and the number of decimals (18).

![image](https://user-images.githubusercontent.com/2372008/51180279-529c1f80-18c8-11e9-9372-a65482eeed4c.png)

#### Step 3: copy address

Copy the account address shown on top of the page. Use this address in Gunbot.

![image](https://user-images.githubusercontent.com/2372008/51180319-73fd0b80-18c8-11e9-8476-99e858267c8b.png)


<hr>


### Metamask


#### Step 1: install browser add-on and create a wallet

Follow the steps shown to be able to use Metamask. Create a new wallet and follow all the security advice given.

![image](https://user-images.githubusercontent.com/2372008/51181077-6f395700-18ca-11e9-99fe-502e4da0bfc9.png)

#### Step 2: add custom token

Click **Add Token** to add a new token. 

![image](https://user-images.githubusercontent.com/2372008/51181206-d22aee00-18ca-11e9-8d87-4dc53c653a42.png)

Enter the GUNTHY token contract address and confirm.

![image](https://user-images.githubusercontent.com/2372008/51181226-e66eeb00-18ca-11e9-9778-c8ea53419c70.png)

#### Step 3: copy address

Copy the account address shown on top left side of the page. Use this address in Gunbot.

![image](https://user-images.githubusercontent.com/2372008/51181438-72811280-18cb-11e9-9eb4-3794b2d4e84f.png)

<hr>


### MyCrypto

#### Step 1: create a wallet

Follow the wizard and all the security advice given.

![image](https://user-images.githubusercontent.com/2372008/51181737-3f8b4e80-18cc-11e9-9f92-ff32210a77fa.png)

Create a new wallet and follow all the security advice given.

![image](https://user-images.githubusercontent.com/2372008/51181789-6184d100-18cc-11e9-910b-7e4810d843af.png)

#### Step 2: add custom token

Go to **View & Send** and then to **Token Balances** to add a custom token.

Enter the GUNTHY token contract address and confirm.

![image](https://user-images.githubusercontent.com/2372008/51182045-30f16700-18cd-11e9-9a33-a6c4b25aee90.png)

#### Step 3: copy address

Copy the account address shown on top of the page. Use this address in Gunbot.

![image](https://user-images.githubusercontent.com/2372008/51182092-541c1680-18cd-11e9-97b3-4f70322d5fd8.png)
