# Server

I have opted for digital ocean cheapest server droplet options. The server is 1 CPU, 1GB of RAM, and 25GB SSD. We can resize later if we need to but for now this will do.

Upon creating a server Digital ocean gives us the ability either to setup up an ssh or password protected, let's selected password for now and setup ssh manually later.

<img width="1192" alt="image" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/924a10c9-bb48-42db-b138-2871067e0300">

## Create a user 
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

## Connect to server
Now that a user have been added we can ssh to the server using the following command
```
ssh user@serveraddress
```
The server will now ask for the user password once entered correctly you'll have connected sucessfuly

## Setting up SSH keys
As mentioned earlier once connected to the server you'll be prompted to enter a password. There is a better more secure way to do this with SSH keys and disabling password authentication and avoiding brute force password hacking.

### Step 1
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

### Step 2 Copying your key to your server

There are couple of ways to copy your key to your server, I used `ssh-copy-id` command.

On your local machine where you generated the keys enter on your terminal
```
ssh-copy-id username@remote_host
```