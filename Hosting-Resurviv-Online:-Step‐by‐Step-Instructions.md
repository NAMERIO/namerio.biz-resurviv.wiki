
# Hosting your own surviv server
If you arer Looking to host your own Surviv server follow the steps below.
## Prerequisites
Before you do anything, make sure you have the following things below:
 * SSH access to a VPS (or some other form of dedicated hosting)
 * The ability to open ports on said machine
You can find cheap VPS hosts at [Linode](https://www.linode.com), [Ionos](https://https://www.ionos.com/servers/vps), [A2 Hosting](https://www.a2hosting.com), or [Vultr](https://www.vultr.com/).
## Setup
This tutorial is written assuming you are using [Ubuntu 20.04](https://ubuntu.com/). Follow accordingly based on the distribution you are using.
### Logging into the machine 
If you bought a VPS (or other form of hosting) from a hosting company, then these credentials should be accessible via their dashboard. Typically, they will consist of three things:
 * **IP:** The IP of your server.
 * **Username** The username (usually root), to log in with.
 * **Password:** The password to log in with.
Open a terminal (Command Prompt for Windows) and write the following command:
```sh
ssh username@host
```
replacing username and host with your username and host.
If you have a custom SSH port (not 22), then use this instead:
```sh
ssh username@host -p port
```
additionally replacing port with the custom SSH port provided.
After writing this command, hit enter. You will be prompted for a password.
For security reasons, you cannot view your password as you type it. Type in the password, and hit enter.
If you see a notice notifying you of the machine you have just logged into, congratulations! You have succesfully SSH'd into your server.
### Dependencies
 * [Git](https://git-scm.com)
 * [Node.js](https://nodejs.org)
 * [pnpm](https://pnpm.io)

If you are logged in as root, start by making sure sudo is installed:
```sh
apt -y install sudo
```
Then install git and with the following command.
```sh
sudo apt install git
```
To install Node.js, install the appropriate package from your distro, or for Ubuntu:
```sh
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - &&\
sudo apt-get install -y nodejs
```
And finally, install pnpm:
```sh
npm i -g pnpm
```
### Building source
Next, move into `/root`, clone the repository and traverse into it:
```sh
cd /root
git clone https://github.com/NAMERIO/namerio.biz-surviv-reloaded.git
cd namerio.biz-surviv-reloaded
```
Install the necessary dependencies:
```sh
pnpm install
```

Update the server config.json file in the server folder by manually going to config.json or you can run this command in terminal:
```
nano config.json
```
replace accordingly:
```js
{
  "host": "your_ip_adress_or_domain_name",
  "port": 4000,
  "https": true, // Set to true if you have a domain name
  "webSocketHost": "your_ip_adress_or_domain_name", // Use your IP address or domain name
  "webSocketPort": 4001,
  "webSocketHttps": true, // Set to true if you have a domain name
  "webSocketDevAddress": "your_ip_adress_or_domain_name:4001", // Use your IP address or domain name
  "useWebSocketDevAddress": true,
  "webSocketRegions": {
    "na": "na.resurviv.io",
    "eu": "eu.resurviv.io",
    "as": "as.resurviv.io"
  },
  "defaultRegion": "na",
  "keyFile": "/etc/letsencrypt/live/domain_name/privkey.pem", // replace domain_name with your domin name.
  "certFile": "/etc/letsencrypt/live/domain_name/fullchain.pem", // replace domain_name with your domin name.
}

// make sure you dont have any comment in this file.

 ```

### Starting the server
Next, run this command to start the server.
```sh
pnpm run dev
```

If you do everything here correct ur server should be up in:
```sh
https://your_domin_name/
```
or

```sh
http://your_ip_adress/
```

## Cridet to **suroi.io**

I used their instruction to make this, so thanks to them. here is their instrction to host suroi server.

[Suroi self hosting instruction](https://github.com/HasangerGames/suroi/wiki/Self%E2%80%90hosting)




