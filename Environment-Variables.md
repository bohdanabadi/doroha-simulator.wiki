# ENVIRONMENT VARIABLES
So now we have HTTPS connection on port `443` on production. We want to separate production configuration from our local development environment. Meaning on our local machine we don't need HTTPS and have server running on a different port. This is achievable by using environment variables. We specify through our deployment to our server an environment variable `ENV=production` and as a result our `API` would know how to boot up correctly on our server than our local machine.

The simplest way to achieve this through an `if` statement call it a day. But let's do things a bit more sophisticated that can be easily extended later down the line.

## CONFIG

Let's create a `config.yml` file that would hold some values for us. The `yml` file is basically a key value file.
```yml
serverDev:
  host: "localhost"
  port: "8080"
serverProd:
  host: "0.0.0.0"
  port: "443"
```
And then let's create a `config` struct that will hold these values.
```Go
type Config struct {
     ServerDev struct {
	Port string `yaml:"port"`
	Host string `yaml:"host"`
     } `yaml:"serverDev"`
     ServerProd struct {
	Port string `yaml:"port"`
	Host string `yaml:"host"`
     } `yaml:"serverProd"`
	CertFile string `yaml:"certfile"`
	KeyFile  string `yaml:"keyfile"`
}
```

Now we can start our server with something like this
```GO
switch env {
case "development":
	err = srv.engine.Run(srv.config.ServerDev.Host + ":" + srv.config.ServerDev.Port)
case "production":
	err = srv.engine.RunTLS(srv.config.ServerProd.Host+":"+srv.config.ServerProd.Port, srv.config.CertFile, srv.config.KeyFile)
default:
	log.Fatalf("Invalid environment: %s", env)
}
```
Which says if our env variable is `development` meaning local machine, we run with `development` configuration values. Otherwise we start the app with `production` on server deployment configuration values. The changes can be seen on this branch [env_variables](https://github.com/bohdanabadi/Traffic-Simulation/tree/feature/env_variables)

Now let's commit and trigger our deployment.

Few issue arises with the `config.yml`. The executable can't find `config.yml` because `go build` does not package non go files. We can either embed `not recommended`. A better option is to have executable and `config.yml` under the same directory. This requires changes to our `deploy.yml` to copy our file and properly start our app. 

Let's add this 
```bash
# Copy the configuration file
scp -v -i ~/.ssh/id_rsa config.yml ${{ secrets.USERNAME }}@165.22.233.166:${{ secrets.APP_DIRECTORY }}
```
And make modification how to start the executable to
```bash
 # Start the service on the remote server
ssh ${{ secrets.USERNAME }}@165.22.233.166 "cd ${{ secrets.APP_DIRECTORY }}; ENV=production ./traffic-simulation-api > /dev/null 2>&1 &"
```
Lets trigger our deployment and check on the browser 
<p align="center">
<img width="750" alt="image" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/9318a753-ec1d-442b-8b9c-98fd0f669f22">
</p>