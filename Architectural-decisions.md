# Overview
This page will list all architectural dependencies. If there's any change to the overall architecture (adding or removing a technology) the decision should be registered in this page.

# Project technologies
## Front end technology
### HTML5
* Support several devices such as mobile and desktop. 
* Attend to the requirement "App needs to be responsive".
### React
* Largely used javascript platform. 
* Can deliver all requirements. 

### Reactive Native
* Reuse of front end component created with React

## Back end technology
### NodeJS - express (will be re-evalueted)
Hardest decision. There are several technologies (some are even more solid such as java) that  could deliver all requirements.
* Performance - One of the major requirements of the project.
* Simplicity

### AWS Lambda
Will be used for simple functions that are used frequently. This option is pretty cheap and useful.

### AWS API Gateway
This service will manage our interface endpoints and redirect traffic to Lambda functions or Restful services.

### Relational DB
* MySQL
* PostgreSQL

# CI technologies
## Jenkins
* Open source
* Hundreds of plugins
* Probably can build all sub-projects as a standard solution

## AWS Mobile Services
* App testing support with many devices
* App sign in/sign up as a service
* etc: https://aws.amazon.com/mobile/

# Cross cutting conserns
* Security
** Cryptography for sensitive data
** Login with facebook/google and email
* Logs