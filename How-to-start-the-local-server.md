
## Make sure you are using the right node version
There is a .nvmrc file within the /dapp folder that contains the version of node that the rest of the developers are using.

To make sure you are using that version, use nvm as follows:

```bash
$ nvm use
```

If you get an error because that version of node is not installed, install it with nvm.

## Use truffle to compile and migrate the smart contracts

```bash
$ truffle compile
$ truffle migrate
```

If truffle is not installed on your machine follow this tutorial to insall it:
[Tutorial to setup Truffle.](http://truffleframework.com/boxes/react-uport)


## Start the server
To do a light check for bugs:
```bash
$ testrpc
$ truffle test
```

## Start the server
Install all the packages in your local machine and start the server:
```bash
$ npm install
$ npm start
```

## Guides
If you find any issues with the steps above, the following guides could be helpful:

[**Tutorial to setup Truffle**](http://truffleframework.com/boxes/react-uport)

[**How to setup a pet shop**](http://truffleframework.com/tutorials/pet-shop)
