# Setting UP OUR BACKEND ENVIRONMENT 

There are two main environments that we need to setup to run a backend. The first one is our local environment where we will be developing our app and our server environment where our app will be deployed and run publicly.

Before diving into the instruction let's talk about the technologies for our backend server which will be Go and Gin micro framework. These two technologies offer simplicity, efficiency, and a lightweight framework for building high-performance web applications.

## LOCAL ENVIRONMENT

Here we need to setup our local environment in order to run our app while developing and making sure everything is working. These instructions are for Mac machines.

### STEP 1 INSTALLING GO

This is fairly simple step all you need to do is to [download](https://go.dev/doc/install) Go and execute the installer. Once installation finished we can double check on our terminal using the following command :
```
go version
```
This should print the installed version of Go once installation is successful.

### STEP 2 INITIATING GO MOD
Let's initiate go mod which is a dependency management system in Go that facilitates versioning and dependency resolution for more efficient and reproducible builds. Resembles `maven` or `gradle` if you are familiar with java.
To initiate go mod use the following command 
```
go mod init <module-path>
```
Then we replace <module-path> with our own path, typically following the convention of a domain name in reverse. You can read more on this [link](https://go.dev/doc/modules/gomod-ref).

This will create 
#### File: go.mod

```go
module github.com/bohdanabadi/Traffic-Simulation

go 1.20
```

### STEP 3 INSTALL GIN
Gin is a lightweight and high-performance web framework for Go, to add Gin to our Go project add an import in our main.go file
```
import "github.com/gin-gonic/gin"
```

Then execute 
```
go mod tidy
```
And this should modify our go.mod file and add gin as a dependency.

### STEP 4 RUN THE APP
Now let's run our app, let's modify our `main.go` file `func main()` to look like this

```go
func main() {
	r := gin.Default()

	r.GET("/", func(context *gin.Context) {
		context.String(http.StatusOK, "Hi!, Keep your Gin up")
	})
	// Start server
	r.Run(":8081")
}
```
And execute `go run main.go` and it should start a server running locally on `localhost:8081` And indeed if we head to our browser and hit `localhost:8081` we git the following result

<img width="1238" alt="image" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/fc2b4377-9abe-4f6b-b4a3-b7ac56a2f1ee">

And that's it for setting up our local machine, ready for development.

## SERVER ENVIRONMENT
For our server much less effort is needed, for the time being we can just install go but not necessarily as it depends how we will deploy our app. But for now let's install `Go` on the server and we'll discuss deployment later.

To setup `Go` on our Linux server all we need is to execute this command 
```
sudo apt update && sudo apt install -y golang
```
This is the easiest and fastest way and will set the necessary environment variable to use `go` on the command line. But there are more in depth tutorial for Go installation via this [link](https://www.digitalocean.com/community/tutorials/how-to-install-go-on-ubuntu-20-04)

Finally let's check if installation was successful using `go` command on the terminal. 
