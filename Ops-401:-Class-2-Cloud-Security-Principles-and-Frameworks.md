# Cloud Security Principles and Frameworks


***
> ## Resources 
[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)

Bookmark and Review
* [13 Compliance Frameworks for Cloud-based Orgs](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
* [Cloud Security Alliance (CSA)](https://cloudsecurityalliance.org/)
* [Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
* [CSA Security Guidance for Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)

1. Explain the levels of abstraction in AWS to someone without a technical background.
* The first level of abstraction in AWS is the infrastructure level. This level is closest to the physical hardware.
* The second level of abstraction in AWS is the platform level. This level provides a higher level of abstraction than the infrastructure level.
* The third level of abstraction in AWS is the application level. This level provides an even higher level of abstraction than the platform level, and it allows users to focus on building and running their applications w
2. What are the control plane and data plane responsible for in container abstraction?
* **Control Plane:** Is responsible for exposing the API and interfaces to define, deploy, and lifecycle containers. This is also sometimes referred to as the container orchestration layer.
* **Data Plane:** That is responsible for providing capacity (as in CPU/Memory/Network/Storage) so that those containers can actually run and connect to a network. From a practical perspective this is typically a Linux host or less often a Windows host where the containers get started and wired to the network.
3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
* What makes it so special is its event-driven model. The bare metal abstraction, also known as the “no abstraction.” 

## Things I want to know more about
* What other companies use this model of abstraction? 