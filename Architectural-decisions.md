# Overview
This page will list all architectural dependencies. If there's any change to the overall architecture (adding or removing a technology) the decision should be registered in this page.

# Project technologies
## Front end technology
### HTML5
* Support several devices such as mobile and desktop. 
* Attend to the requirement "App needs to be responsive".
### AngularJS 2
* Largely used javascript platform. 
* Can deliver all requirements. 
* Integrates with IONIC.

### IONIC
* CrossPlatforms mobile framework.
* Integrates with Angular.

## Back end technology
### NodeJS - express
Hardest decision. There are several technologies (some are even more solid such as java) that  could deliver all requirements, but with node we can reuse code on the client if necessary, it's also faster.
* Performance - One of the major requirements of the project.
* Compatibility with AngularJS

### Mongo DB
* NoSQL
* Integrates well with Angular

# CI technologies
## Jenkins
* Open source
* Hundreds of plugins
* Probably can build all sub-projects as a standard solution

## AWS Mobile Services
* App testing support with many devices
* App sign in/sign up as a service
* etc: https://aws.amazon.com/mobile/