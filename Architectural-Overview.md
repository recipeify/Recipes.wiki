![Architectural Diagram](https://github.com/recipeify/Recipes/blob/master/api/docs/recipeify_architecture.png)

# AWS

## Elastic Beanstalk (ELB)

ELB is the primary driver of the application, as a Platform as a Service (Paas) solution we use it to deploy a docker container containing our express.js server code and our React Single Page Application (SPA). ELB allocates compute resources, network VPCs and monitors our application's health. Using the Elastic Load Balancer we are able to define automatic scaling policies depending on metrics like our average request latency and more.

## Elasticsearch (ES)

The managed offering of Elasticsearch by AWS is the main data warehouse containing all our scraped recipes and facilitating the advanced search logics offered to our users.

## Lambda 

We use serverless instance to run our recipes crawler periodically and update our ES with new recipes from around the web. Simultaneously we update our recommendation engine (Recombee) inventory to sync our recommendation logics with the recipes at hand.

## Elastic Container Registry (ECR) 

A container registry which is continuously deployed to from our CI/CD pipeline in Github Actions. The images are pulled to compute (EC2) instances by ELB.

