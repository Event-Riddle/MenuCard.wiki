# CI/CD Pipeline

As CI/CD Pipeline for our microservices we use **Pivotal Concourse** (https://concourse.ci). Concourse provides a simple and scalable pipeline with a streamlined UI, which gives the developer fast feedback. Moreover, it comes with CloudFoundry specific resources out of the box.


## Setup

Concourse provides different ways to install an instance. The easiest way is to set up Concourse with Vagrant. In our case this is not possible as we would have nested virtualisation when using the Bluemix VM service. So we decided to setup an native Concourse instance running on a VM provided by the Bluemix VM service.  

## What our Pipeline does

Well,it simply pushes Cuisine and Riddle-API to Bluemix when the master branch of the respective Git-Repo was updated.

---

_Author: Julian Skupnjak (Software Engineer @ IBM Cloud)_
