# Server

I have opted for digital ocean cheapest server droplet options. The server is 1 CPU, 1GB of RAM, and 25GB SSD. We can resize later if we need to but for now this will do.

Upon creating a server Digital ocean gives us the ability either to setup up an ssh or password protected, let's selected password for now and setup ssh manually later.

<img width="1192" alt="image" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/924a10c9-bb48-42db-b138-2871067e0300">

## Create A USER 
Let's connect to our server first, lets press on the console button on digital ocean dashboard in the server dashboard

<img width="645" alt="image" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/2b8b16e9-2a4a-47fb-88cb-eeec7da92d22">

Once connected and prompted a new browser window with the console lets begin
Create a new user command 
```
sudo add user 'username'
```
Then add this user to sudo group
```
sudo add 'username' sudo
```
This will add the user to the sudo group and able to execute the highest privileges
Use the below command to double check that the user was added to sudo
```
id 'username'
```

## Connect TO SERVER
Now that a user have been added we can ssh to the server using the following command
```
ssh user@serveraddress
```
The server will now ask for the user password once entered correctly you'll have connected sucessfuly

## Setting UP SSH KEYS
As mentioned earlier once connected to the server you'll be prompted to enter a password. There is a better more secure way to do this with SSH keys and disabling password authentication and avoiding brute force password hacking.

This guide is exactly what I did and a summary of [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04). Refer to the original tutorial for more details
### Step 1 Generate SSH Keys
The first step is to generate SSH private and public keys on your local machine.

Use the following command
`ssh-keygen`
This will generate some keys and you'll have the following output
```
Output
Generating public/private rsa key pair.
Enter file in which to save the key (/your_home/.ssh/id_rsa):
```

Press Enter and and a key will be generated in the `.ssh/` subdirectory or you can specify your own path

Then you'll be prompted 
`Output
Enter passphrase (empty for no passphrase):`

This is optional but recommended to provide a passphrase but remember even when `PasswordAuthentication` getsdisabled on the server you'll have to provide this passphrase every time you try to login with the SSH key.

Once you hit enter you'll generate a key and get a similar output
```Output
Your identification has been saved in /your_home/.ssh/id_rsa
Your public key has been saved in /your_home/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:/hk7MJ5n5aiqdfTVUZr+2Qt+qCiS7BIm5Iv0dxrc3ks user@host
The key's randomart image is:
+---[RSA 3072]----+
|                .|
|               + |
|              +  |
| .           o . |
|o       S   . o  |
| + o. .oo. ..  .o|
|o = oooooEo+ ...o|
|.. o *o+=.*+o....|
|    =+=ooB=o.... |
+----[SHA256]-----+
```

### Step 2 COPYING YOUR KEY TO YOUR SERVER

There are couple of ways to copy your key to your server, I used `ssh-copy-id` command.

On your local machine where you generated the keys enter on your terminal
```
ssh-copy-id username@remote_host
```
Once you see the following output, it means that your public `.ssh/id_rsa.pub` key have been copied to the server
```
Output
Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'username@203.0.113.1'"
and check to make sure that only the key(s) you wanted were added.
```
### Step 3 AUTHENTICATING TO YOUR SERVER USING SSH
Lets use the following command to connect
```
ssh username@remote_host
```
Connecting for the first time might prompt this output.
```
Output
The authenticity of host '203.0.113.1 (203.0.113.1)' can't be established.
ECDSA key fingerprint is fd:fd:d4:f9:77:fe:73:84:e1:55:00:ad:d6:6d:22:fe.
Are you sure you want to continue connecting (yes/no)? yes
```
This means that your local computer does not recognize the remote host. Type yes and `Enter`

### Step 4 Disabling PASSWORD BASED AUTHENTICATION
This step adds additional layer of security and stops relying on password based authentication and prohibits brute force attempts from outsiders to guess your password.

Lets execute these command on your remote server
```
sudo nano /etc/ssh/sshd_config
```
Once inside the file try to locate `PasswordAuthentication` key uncomment it by removing `#` and its value is `no` so it will look like this
```
...
PasswordAuthentication no
...
```
Once finished save and close the file by pressing `CTRL+X` then `Y` to confirm the change and `ENTER`

To make these changes into affect let's restart our `sshd` service by entering this command
```
sudo systemctl restart ssh
```
And finally lets try to reconnect on a new terminal from our local machine
```
ssh username@remote_host
```

Note : if you entered a passphrase when generating your ssh keys, you will be prompted every time you connect to provide the passphrase.