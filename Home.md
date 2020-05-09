Having worked with many enterprises now, it’s time to build our own platform. Why? To learn, and be ready for a tech stack when it is required in a project.

## Architectural complexity is decided by
* **Business**: quick turnaround time for features/defect-fixes to market, less cost
* **Technology**: problem complexity, business vision, community/enterprise support, cost-effectiveness, developer availability for the tech stack, scaling needs, security constraints

## Platform design
1. **Infrastructure**: machine, network, load-balancer, database, cache, messaging, scaling, container-orchestration, dns, certificate-authority
2. **Cross-functional**: auth, api-management, monitoring, application-performance-management, config-server, service-discovery, secret-service, log-aggregation
3. **Business-applications**
4. **Delivery**: source-code-repo, binary-repo, build-server, deployment-server, quality-gate-server

Each component in the platform design has numerous implementations, some open-source and free to use, some paid. The architecture complexity becomes even more difficult because of these numerous implementations.
Objective of this exercise is to play around with different combinations and have the plumbing ready. We would need help and possibly free of cost platform.

## Steps to achieve
1. Aggregate and classify the platform component implementations. Once we have the list, we want to pull in different combinations and make them work together. Wikepedia, google and thoughtworks radar could be a good place to start. Spring family has almost all of them, so it would be a good place to start too.
2. Make a list of freemiums and start with them.
3. Start with java and spring-family
4. Make use of containers for local development as well as artefacts.
5. Make use of banking domain as it would involve a lot of cross-functional-requirements

## [Delivery Platform Implementations](https://github.com/singsuyash/enterprise-platform/wiki/Delivery-Platform)