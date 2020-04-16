## Overview

In this example we will be using `cardano-tx` and `cardano-wallet` command line tools to construct and then send transaction on Cardano Byron [Testnet](https://testnets.cardano.org/en/cardano/byron/).

[Cardano-wallet](https://github.com/input-output-hk/cardano-wallet) binary can be downloaded from its [release page](https://github.com/input-output-hk/cardano-wallet/releases).

### Starting cardano-node and cardano-wallet server

Please note that for some steps of this tutorial we need to have `cardano-node` and `cardano-wallet` running. In particular this is needed for submitting a transaction or checking payment fee using `cardano-wallet`. Instructions for running `cardano-wallet` and `cardano-node` can be found [here](https://github.com/input-output-hk/cardano-wallet/wiki/Wallet-Command-Line-Interface-(cardano-wallet-byron)#serve)

It is however not needed for constructing a transaction via `cardano-tx`.

### Constructing transaction

#### The wallet

In the example we will be using an Icarus sequential wallet identified by following mnemonic sentence:

```
fit today convince mixture crumble design identify swim jelly charge vast expect below science stove
```

The balance of the wallet is 10 ADA (10 000 000 Lovelace). All funds are placed on the *first* address of the wallet:

```
2cWKMJemoBaiixhDwzTcKdsubvquPmrsvMa29ZURf7CqjwJV9yQmW411MrWWdAj4Mfgc5
```

In this example, funds were sent to this address as the second output of a transaction with id `1d4ca4d72a1e02fbb79bec42392d9eb3da179f8a2316fd9e9a5ffe9c441d8bce`. On a 0-based index, it makes it the output #1.

#### Signing key

The transaction needs to be signed with the key owning funds at the address.

We can use `cardano-wallet` CLI utility to get the key that we'll use for signing our transaction. 

```
ROOT=$(cardano-wallet key root --wallet-style icarus \
    fit today convince mixture crumble design identify swim jelly charge vast expect below science stove)

XPRV=$(cardano-wallet key child --path 44H/1815H/0H/0/0 $ROOT)
```

> :information_source: Since this was the first external address of our wallet, we know that the derivation path of the underlying private key is `44H/1815H/0H/0/0`. The second address would be `44H/1815H/0H/0/1` and so forth...
 
#### :warning: Change address :warning:

Before we send transaction we need to specify the change, i.e. the how much of the remaining funds need to go back to our wallet.

This is **extremely** important! if we don't specify the change all remaining funds will be lost and we end up with balance 0 on our wallet after the transaction.

The change is calculated as `total_balance - amount_to_be_sent - fee`.

In this example we will be sending 1 lovelace to a destination address `2cWKMJemoBajjWtQf8kVfCYMmaHbarDKLriPeMw3shDg1o2eQ19KfNKuU4nPvGYpUJppR`. As stated before the source wallet has total balance of 10 000 000 lovelaces, therefore the amount to be send back as a change should be:
 ```
 10000000 - 1 - fee
 ``` 
The fees on on Byron testnet can be calculated using the following [formula](https://docs.cardano.org/cardano/transaction-fees/#minimal-transaction-fees).

We can also check the fee using `cardano-wallet` CLI:
```
cardano-wallet transaction fees 761ddaf7760aaf9c98cd8956417760c4b7f2c656 \
    --payment 1@2cWKMJemoBajjWtQf8kVfCYMmaHbarDKLriPeMw3shDg1o2eQ19KfNKuU4nPvGYpUJppR

Ok.
{
    "amount": {
        "quantity": 168433,
        "unit": "lovelace"
    }
}
```
Ok, so finally the change should be:
```
10000000 - 1 - 168433 = 9831566
```

#### Constructing a transaction

Finally we can construct transaction using `cardano-tx` CLI.
```
cardano-tx empty 1097911063 \
  | cardano-tx add-input 1 1d4ca4d72a1e02fbb79bec42392d9eb3da179f8a2316fd9e9a5ffe9c441d8bce \
  | cardano-tx add-output 1 2cWKMJemoBajjWtQf8kVfCYMmaHbarDKLriPeMw3shDg1o2eQ19KfNKuU4nPvGYpUJppR \
  | cardano-tx add-output 9831566 2cWKMJemoBajdXf1pQf2yUEsryKamaSDQ4RWW6Qq24yrufD3GJ2ioq3oEdmUce78f7qbu \
  | cardano-tx lock \
  | cardano-tx sign-with $XPRV \
  | cardano-tx serialize --base16
  ```
|command|explanation  |
|--|--|
| `cardano-tx empty 1097911063` | Specify Network Magic for Testnet. |
| `cardano-tx add-input 1 1d4ca4d72...` | The input for the transaction to be send will come from this particular transaction id that is already in_ledger for the source wallet.   |
| `cardano-tx add-output 1 2cWKMJemoBajjW...` | We will be sending 1 lovelace to this destination address. |
| `cardano-tx add-output 9831566 2cWKMJemoBajdX...` | We need to send the remaining change back to the source wallet `(10000000 - 1 - 168433 = 9831566)`|
| `cardano-tx lock` | Lock the transaction, so it can be signed. |
| `cardano-tx sign-with $XPRV` | Sign transaction. |
| `cardano-tx serialize --base16` | Serialize it, so it can be submitted via `cardano-wallet`. |

### Submitting transaction

Now we can send the transaction over using `cardano-wallet transaction submit`:
```
cardano-wallet transaction submit 82839f8200d81858248258201d4ca4d72a1e02fbb79bec42392d9eb3da179f8a2316fd9e9a5ffe9c441d8bce01ff9f8282d818582883581c9c19ec69f7d3acad269e4bbbfcad67129c268bd772060b426b7e23cba102451a4170cb17001a1c281652018282d818582883581c95eaa323cac6cd8916a02c58b133d9b576ceb7bcb1f8c0716a701118a102451a4170cb17001a5e6fce581a0096048effa0818200d8185885825840b8cdd384ec1ef3dffe4db999d6bfce40afaa964543e2e1592c932f552fe9e8301233bbc1f45472837b904b719db5d32d947ec521e7fccd1aec6ad6cf884fc45858403964714f761d79a67b34c8e1fcc337af6ef44a894e6e740927dbec86d1be63e9987dc9ceb7905a53a0ddddf3a9ea4508e41a02d18ed3994461eb20cb0ba2710b
Ok.
{
    "id": "e26e56411e10282700313e66dbe04b2f3fc201378417d2d135bca0f34df52e5c"
}

```