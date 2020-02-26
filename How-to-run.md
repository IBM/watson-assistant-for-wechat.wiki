To avoid the hassle of deploying a PoC on cloud platforms, we will use [ngrok](https://ngrok.com/) to expose the local server on the public internet. 

Follow the [instruction](https://ngrok.com/download) to install `ngrok`.

## Setup

```bash
# Clone the project on your workstation
$ git clone https://github.com/IBM/watson-assistant-for-wechat.git

# Install dependencies
$ yarn install

# Or, if you don't have yarn install
$ npm i

# Setup environment variable, and modify the file as you need
$ cp .env.example .env
```

## Run

```bash
# Spin up the webserver
$ npm run start

# Open another terminal, and keep it running
$ ngrok http 3000
```

[![Image from Gyazo](https://i.gyazo.com/e2cbf2cef81bc29706faafb9a854b56a.png)](https://gyazo.com/e2cbf2cef81bc29706faafb9a854b56a)

## Config WeChat

Go to [WeChat Sandbox](https://mp.weixin.qq.com/debug/cgi-bin/sandboxinfo) and create a sandbox environment.

Grab the `https` forwarding URL, `https://92832de0.ngrok.io` from the previous step.

Type in the forwarding url with `/watson` at the endpoint since we mount the application under `http://${hostname}:${port}/watson`, and the `WECHAT_TOKEN` environment variable we just set from the previous step.

Click save and scan the QRCode of the test account, and start sending text.

[![Image from Gyazo](https://i.gyazo.com/42890bae4eaa6daa9ef8af7b196db205.png)](https://gyazo.com/42890bae4eaa6daa9ef8af7b196db205)