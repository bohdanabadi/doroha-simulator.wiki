# HTTPS
As we noticed in our previous page, we are able to access our api using domain `api.bohdanbadi.com` on port `80. Which means using HTTP that is not secure. Let's setup HTTPS that will enable us to send and receive encrypted communication.

This is relatively simple step, we need to generate keys and install them on our server. We will be using `LetsEncrypt certbot`. Let's see how can we do this.

## Server 
Let's connect to our server and perform few steps.

First step let's install `certbot`
```bash
sudo apt update
sudo apt install certbot
sudo certbot certonly --standalone -d api.bohdanabadi.com
```
This will install `certbot` and generate private and public keys in the following directory `/etc/letsencrypt/live/api.bohdanabadi.com/`

In addition let's execute a command that will renew our certificates, usually generated certificates are valid for 90 days. Before we execute the next command make sure port `80` is free and in our case our app running on port `80` so let's stop it 
```bash
sudo lsof -i :80
```
This will get us the PID of the process running on port `80`, then execute 
```bash
kill -p <PID>
```
Now our port `80` should be free and let's setup automatic certificate renewer with
```bash
sudo certbot renew --dry-run
```

## API 
We need to make a small change in our `API` app to make sure it runs on an HTTPS port `443` and using the generated certificate so let's make a small change in our `func main` 
```GO
r.RunTLS(":443", "/etc/letsencrypt/live/api.bohdanabadi.com/fullchain.pem", "/etc/letsencrypt/live/api.bohdanabadi.com/privkey.pem")
```

Our new deployment succeeded but starting the app failed, that's because `LetsEncrypt` keys are in a directory that is owned by `root` so we have to use `sudo` every-time we start our app. Let's do something else.
Let's create a group 
```bash
sudo groupadd ssl-cert
```
This create a new ssl-cert group then let's add our use to that group
```bash
sudo usermod -a -G ssl-cert bohdan
```
And change directory ownership and permission with
```bash
sudo chgrp -R ssl-cert /etc/letsencrypt
sudo chmod -R 750 /etc/letsencrypt
```

Let's rerun our deploy action and try to hit our URL
<p align="center">
<img width="750" alt="Screenshot 2023-06-11 at 3 47 15 PM" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/bf7e8185-17a6-4e44-91ea-151993f11d15">
</p>
<p align="center">
<img width="260" height="360" alt="image" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/1109f2a4-ffa8-46cf-a74a-e160c18e9721">
</p>
And we have result and our connection is secured over HTTPS

