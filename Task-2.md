# Task 2 - CI/CD Pipeline & Quality Gates

## What?
At this stage you now have your REST API. Eventually we want this to be deployed continuously to a cloud service. In order to you'll need a pipeline. 

## Requirements
You can choose the tool, but ideally it should be hosted and be available as a service (save you having to install/manage etc). Some SaaS options:
* Travis (https://travis-ci.org/)
* Circle CI (https://circleci.com/) 

## Code quality
In the past we have used Sonar, Codacy is an online tool which is founded on the same principles. Create an account and add it to the pipeline.

* Codacy (https://www.codacy.com)

The following steps should be included:

Trigger based on code commit --> get the latest code --> compile to code --> runs the tests --> code quality --> tag the master branch --> update the version to include the build number

In the future, once we dockerize, we will need to include a steps to create a the docker image, to push to dockerhub and then to deploy to our cloud service (eventually to kubernetes).

## Success criteria
The creation of a valid job that fulfills our small quality gates (outlined earlier).

## Deadline
This task shouldn't take very long. End of November is a good date.

## Who is taking part?
| Who | Tool| Status|
|-----|------|------|
|Imam | Circle CI | Not started.|