# loopback-lookup-server

Objective - Create a lookup server with in-memory caching for a REST API using loopback. 
[loopback](https://loopback.io/)

# Overview
This example demonstrates the use of loopback for creating REST services. It also demonstrates the basic usage of [loopback-connector-rest](https://github.com/strongloop/loopback-connector-rest). 

The example has two servers
## api-server
This is a REST service that doles out a product catalog. Using loopback to create a REST application for the products is quite simple, the following are the commands that were used in getting this setup. 
1. ### `lb app api-server`
Creates api-server application with the requisite node-js code. A series of questions regarding config are requested - for the type of application we use the hello-world which will generate the requisite REST and Datasource related code.

2. ### `lb model` 
Creates the model objects, a simple product object would look like below

3. ### REST endpoint generated
We can run the server at this stage with `node .` command in the api-server folder. Accessing `http://localhost:3000/explorer/#/product` gives us the explorer that we can use to work with the REST endpoint generated for the model. 

 

# Run Instructions
1. Download the code in a folder
2. Open a terminal
3. Go to api-server folder
4. Run `npm install`
5. Run `node .`

# API Service
We have a product service that provides a REST endpoint.
