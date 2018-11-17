# Pre-required instruction for migration. 
 - **Before access to Sebak public test-net, BOScoin devteam strongly recommend test in your localhost environment with [Sebak standalone mode](Running-Standalone-Mode) & [Sebak-angelbot](https://github.com/spikeekips/sebak-angelbot).**

## Sebak installation 

Please check [sebak installation](SEBAK-Installation-Guide).  

## Sebak runs on localhost (A.K.A `standalone`)

Please check contents in [standalone mode](Running-Standalone-Mode).

## Installation account creation tool , sebak-angelbot. 
You can check specific information in [this repo](https://github.com/spikeekips/sebak-angelbot).
- Your source.txt file have to be in `tmp` directory. 
## Test account creation through sebak-angelbot in localhost enviroment. 

### How to create account using sebak-angelbot?
- Running sebak node as [standalone](Running-Standalone-Mode) mode.
- Execute sebak command `sebak key generate` as much as you want. this key pair will create new account in sebak node in localhost. 
- Open text editor and put secret-keys and save in `{filename you want}.txt`file. 
- Running sebak-angelbot in your localhost.
    - When you type sebak-anglebot command, --secret-seed have to be `genesis block` secret seed or account should have some amount of BOScoin.  
- From now you can create new accounts.
- You can check account existed or not, when you used `http(or https)://{IP}/api/v1/accounts/{Public address you mentioned on sources.txt}` 

## Test API in localhost environment

You can check [Sebak API document contents](https://bosnet.github.io/sebak/api/).

### how to make transaction??
**required below data format & data**
* All data send POST
* Content-type:json/application 
* Data Body consist of 3 parts, ; T, H, B 
    * T : 'transaction'
    * H : `H` means Header. it consists of version, hash, signature & created.
        * version means to transaction version. At the moment 1. 
        * hash means transaction hash
        * **signature** is signed data from client
            * How can you make signature?
              
              Please check this [link](https://github.com/bosnet/web-wallet/blob/5bed0573aee1c76caa60aa399054e85e5223c534/src/libs/newTransaction.js#L70) first. 
              
              You can see that Which kinds of variables necessary. 
              
              You need 3 variables to make signature; RLPdata which is hashing, network id and source's secret seed.  
              
              You can use [JS SDK](https://github.com/bosnet/sebakjs-util) to make signature or [Python SDK](https://github.com/spikeekips/sebakpy-util).
              
              Please check above SDKs. 
        * created means to transcation created time. 

    * B : `B` means Body. It is RLP data. so you have to encode `B` data to RLP format. 
          It contains ; source , fee, sequence id, and `operations`.
        * source; means that public address which will BOScoin withdraw . 
        * fee : data type is **String**. 
        * sequence id
            * How can you get sequence id?
              - When you finished account creation, you can access 'http(or https)://{IP that you set up sebak node}/api/v1/accounts/{Public address that account you created}'. Then you can see `sequence_id` in response. 
        * operations; is json array consist of H & B. H include type, which means operation type. 
          B include target & amount. 
            * H : type ( type should be set 'payment' )  
            * B : target ( Public address you want to send.) , 
                  amount ( amount data type is **String** .) 

# Instruction Test on Public testnet 

## Start before test on public testnet
**NOTE: SEBAK support HTTP/2.**

**In case of you have seen errors**
* When you have seen the errors, please record error result call [test net](https://testnet-sebak.blockchainos.org) in json file. 
* **In your json file, node.version & node.block information have to be written.**
* And then send us [e-mail](dev-support@blockchainos.org). 

## Sebak public testnet url
You can access [here](https://testnet-sebak.blockchainos.org/).

Link:http://testnet-sebak.blockchainos.org/
- When you access through links, you can test sebak API
    - https://{sebak-ip}/{API}
    - [API doc link is here](https://bosnet.github.io/sebak/api/)

## Sebak-angelbot url for testing. 
You can access [here. it's angelbot for test!!](https://testnet-angelbot.blockchainos.org/)

Link : https://testnet-angelbot.blockchainos.org/ 

## Let's test for migration.
- You can access sebak public test net & use sebak-angelbot for test. 
- You can make account & transaction like as localhost test aforementioned.

