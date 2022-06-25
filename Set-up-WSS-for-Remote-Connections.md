In order to make it possible to connect to 3DPass Node remotely with UI over the Internet you need to set up a proxy for websocket connections. Follow the tips down below to set it up on the remote Node. 

_Note: This should only be done for sync nodes. Never open websockets to your validator node - there's no reason to do that and it can only lead to security gaffes._

In this guide we'll be using Ubuntu 18.04 hosted on a \$10 DigitalOcean droplet. We'll assume you're using a similar OS, and that you have nginx installed (if not, run `sudo apt-get install nginx`).

# Set up a node: 

The Node's default websocket connection: port 9944 on localhost. 
Create a new server on your provider of choice or locally at home (preferred). We'll assume you're using Ubuntu 18.04. 

## Build the Node:

`cd ~
git clone https://github.com/3Dpass/3DP.git
cd 3DP
curl https://sh.rustup.rs -sSf | sh -s -- -y --default-toolchain nightly
source $HOME/.cargo/env
rustup update nightly
rustup target add wasm32-unknown-unknown --toolchain nightly
sudo apt-get install -y libclang-dev libssl-dev clang
cargo build --bin poscan-consensus --release`

This will start the syncing process with 3DPass network. 

## Run the Node: 

`./target/release/poscan-consensus --name "DigitalOcean 10 USD droplet ftw" --rpc-cors all`

The `--rpc-cors` mode needs to be set to all so that all external connections are allowed.

# Set up a certificate

To get WSS (secure websocket), you need an SSL certificate. There are two possible approaches.

## Domain and Certbot
The first approach is getting a dedicated domain, redirecting its nameservers to your IP address, setting up an Nginx server for that domain, and finally [following LetsEncrypt instructions](https://certbot.eff.org/instructions?ws=nginx&os=ubuntubionic) for Nginx setup.

This will auto-generate an SSL certificate and include it in your Nginx configuration. This will let you connect your UI to a URL like mynode.mydomain.com rather than 82.196.8.192:9944, which is arguably more user friendly.

This is simple to do on cloud hosting providers or if you have a static IP, but harder to pull off when running things from your home server.

## Self-signed
The second approach and one we'll follow here is generating a self-signed certificate and relying on the raw IP address of your node when connecting to it.

Generate a self-signed certificate: 

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/nginx-selfsigned.key -out /etc/ssl/certs/nginx-selfsigned.crt
sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048`
