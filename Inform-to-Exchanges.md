# Pre-required instruction for migration. 

## sebak installation 

Please check [sebak installation](SEBAK-Installation-Guide).  

## sebak runs on localhost (A.K.A `standalone`)

Please check contents in [standalone mode](Running-Standalone-Mode) .

## Test API in localhost environment

You can check [Sebak API document contents](https://bosnet.github.io/sebak/api/).

### how to make transaction??
- required
* All data send POST
* Content-type:json/application 
* Data Body consist of 3 parts, ; T, H, B 
    * T :  
    * H : `H` means Header. it consists of version, hash, signature & created.
        * version means to transaction version. At the moment 1. 
        * hash means transaction hash
        * **signature** is signed data from client
           * `
              **How can we make signature?** 
             `
                          
        * created means to transcation created time. 
    * B : `B` means Body. it contains ; source , fee, sequence id, and `operations`.
        * source means that which account send to. 
        * fee
        * sequence id 
        * operations is json array consist of H & B. H include type, which means operation type. 
          B include target & amount. 
            * H : type 
            * B : source , amount 


## Installation account creation tool , sebak-angelbot. 

## Test account creation through sebak-angelbot in localhost enviroment. 

# Instruction Test on Public testnet 

## start before test on public testnet

## sebak public testnet url 
You can access 

## sebak public sebak-angelbot url 

## Let's test for migration 

