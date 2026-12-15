# Serverless HTTP service

A small AWS backend illustrating GET and POST handlers in JavaScript.

![Service architecture](assets/architecture_diagram.png)

[The handler](handlers/app.js) returns a greeting for GET requests. POST requests also echo the submitted body. See the [AWS template](aws/template.yaml) for infrastructure and [deployment script](deployBackend.sh) for configuration. Review the target account and region before deploying.
