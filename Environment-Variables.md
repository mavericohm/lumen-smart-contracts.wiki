# How to setup the environment variables
After you download the code from the repository, you'll need to set up the environment variables to make sure the project works on your development machine.

These are the steps you'll need to follow to set up those variables.

## Create an .env file within the /dapp folder

```bash
$ touch .env
```

## Setup the environment variables
After you've created the .env file. Setup the following variables within it:

- **UPORT_APP_NAME**: this will be the name of the app. That you've registered with uPort. For example: '"Endorsement Tokens"'

- **UPORT_CLIENT_ID**: The client id of the app registered in uPort.

- **UPORT_SIGNER**: The signer of the app registered in uPort.

- **UPORT_NETWORK**: the test network, eg.: '"rinkeby"'

You'll end up with the content of the file looking something similar to this:

```
UPORT_APP_NAME='"Endorsement Tokens"'
UPORT_CLIENT_ID='"2opR3d4yDyZrXsZOLmXvTpckowk6WyL1etd"'
UPORT_SIGNER='"plt35tpke0eb09803r50t234rry6bfdf6ac45b16071e05b598f1102c76ca96fb"'
UPORT_NETWORK='"rinkeby"'
```

#### You are all set!
