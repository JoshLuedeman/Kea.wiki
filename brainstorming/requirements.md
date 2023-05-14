# Requirements

## Architecture Requirements

I don't want cost to be a barrier for people to be able to use this solution. I want to create deployments for my infrastructure to be cloud/vendor agnostic, and be able to run on open source software. This way its a good tool for learning and can be used by anyone, anywhere. There is no compromise on this point. It is a foundational requirement.

### Compute

While there are probably different languages that might have characteristics that are better suited for what I'm trying to do, I'm not a full time application developer and I'm trying to minimize complexity. For data processing and application compute, I will be using Python. I know enough Python already to do what I need to do, and it can do everything I need to do between scraping, processing, and analyzing.

The architecture the compute runs on needs to be able to do a lot with a little. For that reason, I'm looking to use a Kubernetes based solution. That way I can deploy containers to do what needs to be done. I can also use configurations in Kubernetes to control scaling, it can support distributed solutions like Spark, and I can use apps and config databases to control the deployment on the cluster for deploying the needed services.

### Storage

The storage for the solution is a little bit of everything. I will need storage for:

- Relationally structured data 
- NoSQL Key/Value structured data

Also, for storage we need to adhere to the foundational requirement of using open source tooling so that it can be deployed to any cloud, public or private. Data platforms, both relational and NoSQL will run on the Kubernetes platform. The solution will need to be extensible to target specific endpoints for users to direct their files to. The solution will need to start with common protocols including  protocols used by public cloud providers since I don't expect users to only store their data in a local environment.

### Deployability

The solution will need to be built to be redeployed at each step. This means that each piece of the architecture will be accompanied by and update to the GitHub Action based build to deploy that step of the solution. Each application will include a docker file to build the container image. All deployments will be handled by GitHub action build and deploy paths that will be included in the repository.

*Using tools to configure virtual machines to run the Kubernetes cluster on is outside the scope of this solution. It will require an existing Kubernetes cluster to be deployed to.*

### Manageability

I will also be looking to add monitoring tools to the solution as well to collect logs and performance metrics. I expect this will be done with the [Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/) tools. This will allow me to monitor the solution and make sure that it is running as expected.