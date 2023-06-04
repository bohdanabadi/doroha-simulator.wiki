Welcome to the Traffic-Simulation wiki!

# Traffic-Simulation
Hello, there! As an experienced software engineer with a penchant for tackling complex real-world problems, I'm excited to introduce my personal project: a sophisticated traffic simulation application. Inspired by Juraj Majerik's Uber Clone project, this endeavor leverages algorithms and geospatial data to simulate efficient travel routes, actively avoiding traffic congestion.

Basically this project is google maps directions clone, of course this will be much simpler focused on a small map with simpler variable that influence route such as traffic, shortest route...etc

## Concept 
![traffic map-Page-2 drawio (1)](https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/5f02bddd-b5cc-4cd2-b0fd-84253cf23619)

The basic idea that we will simulate someone driving from point A to point B and we need to navigate them using the fastest route that takes a few things into consideration more about that later.

The main components will be be the Simulation engine, APIs, Database, and a Frontend.

<img width="960" alt="img-6" src="https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/60004444-6a95-44d7-bc8e-0af704c60dd5">


## Simulation Engine
This component will basically be creating rides from point A to point B and interfacing API component. In addition this engine will have various rules based on a time simulation that acts differently depending what hour currently is.

## API
This component be reasponsible for the logic of the app picking up routes, calculating ETA, and more.

## Database 
This will store information about the user, traffic state and more.

## FrontEnd 
We will have a frontend web app, that display a simple map and cars driving to their destination and on the side list of trips and each trip ETA. [More things TBA]
In addition we will have a simple dashboard that displays some metrics about the app itself similar as image below.
![picture1_2](https://github.com/bohdanabadi/Traffic-Simulation/assets/24784589/b6e0b018-7d83-49f1-871a-
