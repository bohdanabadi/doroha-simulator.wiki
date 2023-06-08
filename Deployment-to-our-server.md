## DEPLOYMENT
Now that we built our app and ran it on our local machine. We want to do the same on our server, there are couple of approaches that we can take. I am going to talk about couple and implement just one.

## OPTIONS
When it comes to application deployment, there are several options. A manual approach involves accessing your server via SSH and manually running your build and deployment commands, which, while straightforward, lacks scalability. You can automate this process with a shell script on your local machine, but that still requires manual triggering and doesn't consider different environments. I am going to choose GitHub Actions just because its something I want to be exposed to and learn using it.

So what is Github actions, its basically an automated set of scripts that are triggered on some kind of event. Like a PR, builds, merge..etc. You can learn more in depth on this [quick-starter](https://docs.github.com/en/actions/quickstart) guide.

## GITHUB ACTIONS

So before diving into github actions, what events should trigger actions. I guess two events come to mind, one is a PR and when we merge to our main branch `main`. So what actions should we trigger ?
1. Build to make sure our code compiles and unit test when opening a PR.
1. Deployment when we merge/commit to our `main` branch.

Before diving into our actions, first let's create `.github/workflows` directory as per this [guide](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions).

### BUILD & TEST ACTION
So let's create a yaml file called `build.yml` under our `workflows` directory.
```yml
name: Build and Test

on:
  pull_request:
    branches:
      - main

jobs:
  build_and_test:
    runs-on: ubuntu-22.04
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Go
        uses: actions/setup-go@v2
        with:
          go-version: '1.20'

      - name: Build and Test
        run: |
          go build -o traffic-simulation-api
          ##go test ./...  # placeholder to be modified later
```
So in our build actions, couple of things are happening. Our process gets triggered `on` PR to `main` branch. So every time a PR is opened to `main` it executes. We name our job `build_and_test` That runs on an `ubuntu-22.04` runner which is basically an external server, this server checks out our code as a next step, then we make sure the runner has Go and finally we build our app and test (commented out for).

### DEPLOY TO SERVER 
Let's create another file and call it `deploy.yml` under our `workflows` directory.
```yml
name: Deploy to Server

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-22.04
    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Go
        uses: actions/setup-go@v2
        with:
          go-version: '1.20'

      - name: Upgrade SSH
        run: |
          sudo apt-get update
          sudo apt-get install -y openssh-client

      - name: Setup SSH
        run: |
          mkdir -p ~/.ssh/
          echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_rsa
          chmod 600 ~/.ssh/id_rsa
          ssh-keyscan 165.22.233.166 >> ~/.ssh/known_hosts    

      - name: Setup SSH Agent
        run: |
          eval "$(ssh-agent -s)"
          ssh-add ~/.ssh/id_rsa   
          
      - name: Stop Service
        run: |
          ssh ${{ secrets.USERNAME }}@165.22.233.166 "pkill -f traffic-simulation"
        continue-on-error: true  

      - name: Build and Deploy
        run: |
          # Add your build and deployment commands here
          go build -o traffic-simulation-api
          # Copy the new binary
          scp -v -i ~/.ssh/id_rsa traffic-simulation ${{ secrets.USERNAME }}@165.22.233.166:${{ secrets.BACKEND_APP_DIRECTORY }}
          # Start the service on the remote server
          ssh -o StrictHostKeyChecking=no ${{ secrets.USERNAME }}@165.22.233.166 "${{ secrets.BACKEND_APP_DIRECTORY }}/traffic-simulation-api > /dev/null 2>&1 &"
```
Let dig into this action : 
1. First this gets triggered `on` push to branch `main`. 
2. The first two steps are same as before. 
3. The next 3 steps are related to SSH.
    1. First we upgrade our `openssh-client` we want to make sure our runner are able to use newer version of SSH key format which the key usually begins with `BEGIN OPENSSH...` and its more secure than PEM which start with `BEGIN RSA...`.  
    2. The next step is we Setup SSH on the runner by create `~/.ssh/` directory then write our `SSH_PRIVATE_KEY` to `id_rsa` file give it the permission to read-write for the owner only `chmod 600`.
    3. `ssh-keyscan` appends the SSH host key of the server at IP address `165.22.233.166` to `known_hosts` file in the `.ssh` directory. This improves security and prevent "man-in-the-middle" attacks by ensuring only the runner is connecting to the server it intends to connect.
    4. And finally setting up `SSH Agent` start an agent in the background and loads the private key to the agent and will help accessing our server securely.
4. The next step is to trying to stop our application if it exists so we can bring the new one.
5. And lastly we build our app, copy the file with `scp` to our own server. Once copied we ssh and start our server. Important note `/dev/null 2>&1` discards standard & error output and `&` causes the command to be run in the background. Which means Github Actions runner wont be locked and without them will cause the action to be in an infinite loop.

And that's it! Our pipeline is setup and have an automated process to Build & Deploy