According to [AWS](https://aws.amazon.com/compare/the-difference-between-soa-microservices/), a SOA architecture involves integrating different types of services into an application. It uses an enterprise service bus to connect service types, like these:

- Functional services to support specific business operations
- Enterprise services to expose a particular business functionality to other services
- Infrastructure services to manage nonfunctional features, such as authentication and security
- Application services used by developers for building and deploying applications

Microservices architecture is an evolution of the SOA architectural style. Microservices address the shortcomings of SOA to make the software more compatible with modern cloud-based enterprise environments. They are fine-grained and favor data duplication as opposed to data sharing. This makes them completely independent with their own communication protocols that are exposed through lightweight APIs. It’s essentially the consumers' job to use the microservice through its API, thus removing the need for a centralized ESB.

## Amazon cloud only Microservices

The following chart tries to depict a mapping of building blocks from SOA to Microservices architecture. This is a hypothetical mapping limited to cloud only environments of one cloud provider only, Amazon.

![microservicesBuildingBlocks](images/microservicesBuildingBlocks.svg "Microservices Building Blocks")
