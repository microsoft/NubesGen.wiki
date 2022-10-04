(intro)

## NubesGen and Draft

[Draft](https://github.com/Azure/draft) is an open source tool that helps you getting your app on kubernetes on day 1. It generates your dockerfiles, helm charts and GitHub actions to ensure your app is deployed on an _existing_ AKS/Kubernetes infrastructure. However, you need to have that infrastructure in place.

NubesGen could generate all the Infra as Code necessary to properly deploy that infrastructure on Azure. This includes: 
- A container registry
- An AKS Cluster
- A Key Vault (for secrets, SSL Certificates for HTTP ingress, ...)
- A Monitor workspace
- The GitHub action to deploy that infrastructure, either from Bicep or Terraform

You can easily do something like `draft nubesgen up` in the middle of your draft workflow, and you'll be able to go from a blank subscription to a fully deployed app and a CI/CD in minutes.

## NubesGen targeting Kubernetes on Azure

For now, NubesGen is biased towards deploying your app on PaaS compute services (App Service, Spring Cloud, Functions). 

## NubesGen targeting private Kubernetes