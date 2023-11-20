According to [AWS](https://aws.amazon.com/compare/the-difference-between-soa-microservices/), a SOA architecture involves integrating different types of services into an application. It uses an enterprise service bus to connect service types, like these:

- Functional services to support specific business operations 
- Enterprise services to expose a particular business functionality to other services
- Application services used by developers for building and deploying applications
- Infrastructure services to manage nonfunctional features, such as authentication and security

In contrast, the microservices architecture is a more granular and independent implementation of SOA. Microservices do not share resources like SOA services do. Each microservice operates independently to provide very specific functionalities.


The following chart tries to depict a mapping of building blocks from a SOA to a microservices architecture.

![microservicesBuildingBlocks](images/microservicesBuildingBlocks.svg "Microservices Building Blocks")

> Note: Currently only the left (SOA) side is shown; the goal is to extend the image with the right (microservices) side.