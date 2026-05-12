![](images/978-1-4842-9729-2_CoverFigure.jpg)

ISBN 978-1-4842-9728-5e-ISBN 978-1-4842-9729-2 [https://doi.org/10.1007/978-1-4842-9729-2](https://doi.org/10.1007/978-1-4842-9729-2) © Himanshu Agrawal 2023 This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors, and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Apress imprint is published by the registered company APress Media, LLC, part of Springer Nature.

The registered company address is: 1 New York Plaza, New York, NY 10004, U.S.A.

*For my mother, my sister, and my Pittar Baavji.*

*Love you, Papa, Unnat, Yashi, Jiju, Bittu, Shanu, Kanak, Mamaji, Mamiji, and Naaniji.*

*कर्मण्येवाधिकारस्ते मा फलेषु कदाचन।*

*मा कर्मफलहेतुर्भूर्मा ते सङ्गोऽस्त्वकर्मणि॥*

*Bhagavad Gita Chapter* [2](#606829_1_En_2_Chapter.xhtml)*, Verse 47:*

*You are only entitled to act (karma), not to the fruits of your act.*

*Do not become attached to the fruits of your actions. At the same time, do not become attached to inaction (no karma).*

Foreword

The technological landscape is evolving at an unprecedented pace. Over the last three decades, I have seen a lot of advancements and am more excited and optimistic about technological advancements now than ever. We are making momentous, responsible progress across the technological spectrum, from human intelligence to machine learning and artificial intelligence, manual tasks to automation and RPA, distributed ledgers to blockchains, on-premise to cloud computing, and so on. They all have one thing in common: a piece of software, an application, on top of the stack that requires a container to run on.

Along with these technological advancements, we are also making a significant shift in application design and deployment strategies. Moving from a monolithic to a microservices architecture is no longer a choice but rather a fundamental need, a strategic decision in order to maintain a competitive edge in a world where scalability and resilience are the foundations of customer expectations. This is where containerization comes into play. It is expected that, eventually, all production-grade large to medium-sized applications will be migrated to a containerized platform.

Kubernetes as the best container orchestrator is almost becoming cliché. Kubernetes sits in the center of any greenfield or brownfield application architecture and is changing the way applications are developed and maintained. Container orchestrators such as Kubernetes are also critical components of the DevOps architecture. And today we cannot imagine a production design that is not woven with the fabric of DevOps. This brings us to our central point: Kubernetes is quickly becoming an indispensable technology for application development and deployment, and it is a must-learn for anyone working in the field.

Himanshu begins his book *Kubernetes Fundamentals* by discussing how application design and deployment have evolved over time, eventually leading to containerization. Then he delves into Kubernetes application development concepts in depth. Himanshu is a distinguished engineer who has grown from being a software engineer to a technical architect and is well-known within CGI and various technology forums for his technical expertise. Himanshu has brought his best knowledge to this essential book on Kubernetes.

I am pleased to present Himanshu Agrawal’s *Kubernetes Fundamentals*.

> Krishna Prasad
> 
> Vice President Consulting Delivery, CGI

Introduction

This book is a step-by-step development guide designed with an interview-driven approach. This book will walk you through the breadth of Kubernetes concepts required to develop, deploy, and manage applications on Kubernetes, and as you do so, you will be getting ready for job interviews. Each concept in the book is presented in the form of a Q&A, with questions being framed exactly as they would be in an interview. This book can be of great advantage if you are preparing for a job interview that involves working with Kubernetes.

Specifically, in Chapter [1](#606829_1_En_1_Chapter.xhtml), “Welcome to The World of Containers!” you will understand how application development and deployment have evolved over the decades and led to containerization. We will discuss a broad range of concepts such as virtualization, hypervisors, microservices, and more.

In Chapter [2](#606829_1_En_2_Chapter.xhtml), “Kubernetes Deep Dive,” we will enter the world of Kubernetes. We will start our discussion with the Kubernetes architecture and how all its components work together to form a Kubernetes cluster. You will also be taken through the history and evolution of Kubernetes.

In Chapter [3](#606829_1_En_3_Chapter.xhtml), “Fundamental Objects in Kubernetes Clusters,” and Chapter [4](#606829_1_En_4_Chapter.xhtml), “Advanced Objects in Kubernetes Cluster,” you will learn about all the important Kubernetes objects: containers, pods, deployments, ReplicaSets, and more. We will go into detail about how to work with each of them to maximize their potential. We will also go through Kubernetes deployment strategies and concepts related to rollout and rollback.

In Chapter [5](#606829_1_En_5_Chapter.xhtml), “Objects Important for a Secure Kubernetes Clusters,” you will learn about Kubernetes objects such as namespaces, jobs, etc., that play a pivotal role in creating a secure Kubernetes cluster. You will learn how labels, label selectors, and annotations work in Kubernetes. You will also understand Kubernetes access control mechanisms, covering authentication, authorization, and admission control.

In Chapter [6](#606829_1_En_6_Chapter.xhtml), “Networking in Kubernetes,” and Chapter [7](#606829_1_En_7_Chapter.xhtml), “The Kubernetes Storage System,” you will learn about two critical components in any computing ecosystem: networking and storage. We will discuss Kubernetes services and ingress. We will also go over the various storage options available in Kubernetes for both normal and confidential data.

In Chapter [8](#606829_1_En_8_Chapter.xhtml), “Manage Your Kubernetes Cluster Efficiently,” you will gain an understanding of how to manage a Kubernetes cluster using health checks, probes, resource quotas, and resource limits. You will also learn about taints and tolerations.

In Chapter [9](#606829_1_En_9_Chapter.xhtml), “Docker Overview and Kubernetes Best Practices,” you will get an overview of Docker. We will also cover some best practices for using Kubernetes and Docker together.

In Chapter [10](#606829_1_En_10_Chapter.xhtml), “kubectl: The Command-Line Tool,” you will be introduced to the `kubectl` command-line tool. We will also provide a summary of key `kubectl` commands.

Over the course of the book, you can expect to learn about the following:

*   How application design and deployment have evolved over the past decades, including all the related technologies such as virtualization, hypervisor, distributed computing, containerization, microservices architecture, and more

*   The architecture and history of Kubernetes

*   The two most fundamental objects of Kubernetes: containers and pods

*   Advanced Kubernetes objects and workload resources: `Deployment`, `ReplicaSet`, `StatefulSet`, `DaemonSet`, `Job`, and `CronJob`

*   Kubernetes deployment strategies

*   Creating virtual clusters within the same Kubernetes cluster, using the `Namespace` object

*   Access control in Kubernetes, covering authentication, authorization, and admission control

*   Filtering, selection, and tagging using labels, label selectors, and annotations

*   The Kubernetes networking and storage system

*   Managing a Kubernetes cluster using health checks, probes, resource quotas, and resource limits

*   The `kubectl` command-line tool and a cheat sheet of important `kubectl` commands

Acknowledgments

I would like to thank Apress and its editorial team for giving me the opportunity to write this book.

A special thanks to Divya Modi, acquisition editor, for working with me throughout the project. Without her, this book would not have seen the light of day. Thanks to the book’s production editor, Sowmya Thodur. Thanks also to the book’s development editor, James Markham, and the technical reviewer, Nikhil Jain, for their feedback.

I would like to thank God for everything He has given me.

Finally, I would like to thank my parents, my sister, and my Pittar Baavji, without whom I would not have gotten this far in my life.

About the Author About the Technical Reviewer

# 1. Welcome to The World of Containers!

In this chapter, we will lay some solid groundwork by introducing key technologies involved in the evolution of containerization. We will start by covering how application deployment has evolved over the decades. We will discuss what virtualization is and how hypervisors are key to the process of virtualization. We will extend that discussion to understand distributed architecture, cloud computing models, and how virtualization and distributed architecture are at the core of cloud computing. We will also discuss the microservices architecture and how containerization is different from the microservices architecture.

Next, we will start our discussion of two key containerization technologies: Docker and Kubernetes. We will explain why container orchestrators like Kubernetes and Red Hat’s OpenShift Container Platform (OCP) are needed, what it means to be “cloud-native,” and what serverless is.

Lastly, we will review some popular alternatives to Docker and Kubernetes and explain how these technologies are related to each other. We will also compare and contrast two popular container orchestration platforms: Kubernetes and Docker Swarm.

With those expectations in mind, let’s begin!

## Fundamental Questions We Need to Ask

In this section, we will go through several fundamental concepts related to how application design and deployment have evolved over the past several decades, as well as key technologies involved in the evolution of containerization.

### How Has Application Deployment Evolved?

We can categorize the evolution of application deployment into three deployment models: the traditional deployment model, the virtualized deployment model, and the containerized deployment model. Figure [1-1](#606829_1_En_1_Chapter.xhtml#Fig1) depicts the evolution of the application deployment model.

![](images/606829_1_En_1_Chapter/606829_1_En_1_Fig1_HTML.jpg)

A horizontal flow diagram. 1, Traditional deployment model with App 1, operating system, and hardware. 2, Virtualized deployment model with Virtual machine, hypervisor, host operating system, and hardware. 3, Containerized deployment model with Containers 1 and 2, container runtime, operating system, and hardware.

Figure 1-1

Application deployment models

#### Traditional Deployment Model

In the traditional deployment model, the application runs directly on the operating system, and the OS runs on the hardware. This deployment model clearly has a problem because a bad application can end up hogging most of the server’s resources while other applications are starved for the server’s resources. A typical solution used for this problem is to run each application on a different physical server, but running a set of physical servers is expensive even for big organizations.

Suppose we have four applications and a 5GB physical server (for easy understanding, we are only considering RAM size). So, to overcome the problem, we would deploy our application on different physical servers of 1GB each, guaranteeing a fixed set of server resources to each application.

#### Virtualized Deployment Model

In the virtualized deployment model, an application runs on a (guest) OS, and the (guest) OS, instead of running on the hardware as in the case of the traditional deployment model, runs inside a VM. The VM runs on a hypervisor, the hypervisor runs on an OS, and the OS runs on the hardware. The only major problem with this deployment model is that virtual machines are too heavy, and therefore scalability and performance become bottlenecks.

Using the same example as before, in the virtualized deployment model, we would create four 1GB virtual machines on our 5GB physical server and then deploy each of our four applications in a separate virtual machine.

#### Containerized Deployment Model

In the containerized deployment model, an application runs inside a container, and the container runs on a container runtime (like Docker). Now, this container runtime runs either on an operating system, as in the case of a traditional deployment model, or on a (guest) operating system, as in the case of a virtualized deployment model. In this deployment model, the container runtime virtualizes the operating system.

Using the same example as before, in the containerized deployment model, we would deploy our four applications in different containers and assign 1GB of server resources to each container.

This is the best and most flexible deployment model because if, at any point in time, we think that one of our applications needs only 500MB of server resources, then we can make this adjustment within seconds by reconfiguring the container to use only 500MB of server resources, thereby freeing up 500MB of server resources that can then be used somewhere else. And these adjustments are possible because containers are very lightweight.

### What Is a Hypervisor?

A *virtual machine* is an emulation of a physical computer, and a *hypervisor* is software that creates and runs VMs. A hypervisor virtualizes a host system’s hardware by emulating CPU, memory, and networking resources so that these resources can be divided and several virtual machines can be created from them. Since the hypervisor provides hardware virtualization, each virtual machine can have a different operating system.

Primarily, hypervisors are of two types: type-1 and type-2\. Figure [1-2](#606829_1_En_1_Chapter.xhtml#Fig2) shows a graphical depiction of type-1 and type-2 hypervisors.

![](images/606829_1_En_1_Chapter/606829_1_En_1_Fig2_HTML.jpg)

Two architectures. 1, Type 1 hypervisor with V M 1, V M 2, V M 3, hypervisor, and bare metal hardware. 2, Type 2 hypervisor with V M 1, V M 2, V M 3, hypervisor, host operating system, and bare metal hardware.

Figure 1-2

Type-1 versus type-2 hypervisor

#### Type-1 (Native or Bare-Metal) Hypervisor

A type-1 hypervisor runs on bare metal (or the host’s hardware), so we can say that a hypervisor type-1 is an abstraction of the hardware. And since type-1 hypervisors run on bare metal, they have complete control of the computer resources, and hence type-1 hypervisors can perform resource management and allocation without interfacing with the host OS.

The stack for the type-1 hypervisor will look like this: at the bottom, there is bare metal or hardware; on top of the hardware, there is a hypervisor; and on top of the hypervisor, there are many different virtual machines.

IBM z/VM, Oracle VM Server for SPARC, Microsoft Hyper-V, etc., are type-1 hypervisor examples.

#### Type-2 (Hosted) Hypervisor

A type-2 hypervisor runs on a host operating system, and the host operating system runs on the hardware. And since type-2 hypervisors don’t run directly on the hardware, they cannot perform complete resource allocation and management; instead, the system administrator performs resource allocation and management and distributes them to the required number of VMs.

The stack for the type-2 hypervisor will look like this: at the bottom, there is bare metal or hardware; on the hardware, there is a host OS; on the host OS, there is a hypervisor; and on the hypervisor, there are many different VMs.

VirtualBox (a product of Oracle), VMware Player, etc., are some type-2 hypervisor examples.

### What Is Virtualization?

Virtualization is a broad concept that means creating a virtual representation of something. In the world of IT, virtualization is a technology that allows us to virtualize computing resources such as servers, networks, storage, etc. By hardware virtualization, we get virtual machines (VMs). Two core entities in the concept of virtualization are hypervisors and virtual machines. Hypervisors were already discussed in the previous section, and virtual machines are nothing but byproducts of hypervisors.

#### What Are Different Virtualization Types?

As mentioned, virtualization is a broad concept through which we can create a virtual representation of something. In terms of IT, different virtualization types can be as follows:

*   Virtualization of server

*   Virtualization of storage

*   Virtualization of network

*   Virtualization of data

*   Virtualization of desktop

#### How Are Virtualization and Cloud Computing Different?

Cloud computing is nothing but the delivery of computing resources on an on-demand basis, and virtualization is the technology that makes cloud computing possible. Without virtualization technologies, there would be no cloud computing. In cloud computing, when you create a compute instance, technically it is nothing but a virtualized instance of the physical server.

Another backbone of cloud computing is distributed architecture.

### What Is Distributed Design?

A distributed design, also known as *distributed computing* or *distributed system* or *distributed architecture*, is a group of computing systems spread across multiple computing nodes that work together to achieve a common goal. These computing systems could be software processes or hardware devices.

A distributed design is in contrast to a centralized design, where the complete state of the system lies on a central node or a central node that plays the role of the master. In a centralized design, since all key decisions are centralized, there are always chances of bottlenecks and the failure of one node resulting in complete system failure. Chances of such bottlenecks or cascading failure are greatly reduced with distributed designs.

![](images/606829_1_En_1_Chapter/606829_1_En_1_Fig3_HTML.jpg)

Two network diagrams. The distributed design on the left has 16 nodes connected to the successive nodes. The centralized design on the right has 16 nodes connected to the center.

Figure 1-3

Distributed design versus centralized design

As shown in Figure [1-3](#606829_1_En_1_Chapter.xhtml#Fig3), both in distributed systems and in centralized systems, there are many nodes (computing systems), but the difference is that in the case of a centralized system, one node will play the role of the master, managing all other worker nodes, while in the case of a distributed system, there is no such master node. This master node of the centralized system can result in a cascading failure of nodes, and since this master node is absent in the distributed system, there is no single point of failure, making distributed systems very resilient.

In simple words, having a distributed system or design just means that your system is designed in such a way that there is no single point of failure.

Cloud computing, the microservices architecture, and containerization, in some way or another, are all practical examples of distributed systems.

### What Are Different Application Design Architectures in Distributed Design?

Depending on how you are designing your application, there can be four application architectures in distributed computing:

*   An architecture with one client and one server

*   An architecture with three tiers

*   An architecture with *n* tiers

*   An architecture involving peer-to-peer communication

#### An Architecture with One Client and One Server

This is the most basic type of distributed computing architecture, which consists of one server and one or more clients. The server is responsible for providing a service, and the clients consume the service by making requests to the server. Most commonly, these requests are made using a lightweight protocol like HTTP. Email servers, web servers, and file servers are good examples of a client-server architecture.

And since client-server architecture is a centralized architecture, it is prone to issues of a centralized architecture like communication bottlenecks and single points of failure.

#### An Architecture with Three Tiers

In an architecture with three tiers, on the server side, there is more than one tier: one tier representing application servers and one tier representing database servers.

The tier representing application servers commonly plays the role of the middle tier, sitting between clients and database servers. They contain all the application and business logic needed for running the application.

The tier representing database servers commonly plays the role of the data tier that is responsible for data storage and management. There is no direct communication with this third tier from the client tier; the third tier communicates only with the middle tier.

The advantage of a three-tier architecture is that it reduces communication bottlenecks and single points of failure and improves distributed computing performance.

#### An Architecture with *n* Tiers

In an architecture with *n* tiers, which is commonly known as a *multitier* architecture, is an upgrade of the architecture with three tiers in which server responsibilities are further divided into layers or tiers and each layer has a specific responsibility.

Suppose the application design is broken down into five parts; then it becomes a five-tier application architecture. The three-tier architecture is an example of *n*-tier architecture.

#### Peer-to-Peer

The peer-to-peer architecture eliminates the roles of client and server because, in this architecture, there is no separate node that performs the role of a server and there is no separate node that performs the role of a client; any node can have the role of a client or a server.

The peer-to-peer architecture is the closest form of a decentralized system. In peer-to-peer architecture, since any node can play the role of a server or client, the scalability of peer-to-peer architecture is the highest. Blockchain and instant messaging are the best examples of a peer-to-peer architecture.

### What Is Cloud Computing?

Simply put, cloud computing is the delivery of computing resources on an on-demand basis, and the client pays on a usage basis. These computing resources could be ready-to-use applications, servers (either physical or virtual machines), storage, networking, etc. A cloud provider hosts these computing resources at a remote data center and makes them available over the Internet on an on-demand basis.

The cloud computing model is in contrast to the traditional on-premises IT model, where organizations either pay huge up-front costs to purchase the expensive infrastructure or pay heavy monthly bills for all the infrastructure they have rented or leased, irrespective of whether it is used. In this way, cost savings are among the many advantages of cloud computing. Another big advantage of the cloud computing model is that it makes infrastructure provisioning very rapid. With cloud computing, the provisioning of resources can be achieved in just a couple of mouse clicks and within a few seconds or minutes, which is in contrast to the traditional on-premises IT model, where clients need not go through a tiresome bureaucratic process and wait for days or weeks to get the requested infrastructure resources.

Virtualization and distributed architecture are enablers of cloud computing. And, containerization and the microservices architecture are complementary technologies that, when combined, provide a very cost-effective, scalable, and fault-tolerant application ecosystem.

#### What Are the Types Of Cloud Deployment Models?

Broadly, cloud deployment models can be categorized as follows:

*   Public cloud model

*   Private cloud model

*   Hybrid cloud model

A public cloud is a cloud deployment model in which a cloud provider makes all the computing resources available to users over the Internet. Google Cloud by Google, Azure by Microsoft, and AWS by Amazon are examples of public clouds. A private cloud is a cloud deployment model in which a cloud provider makes all computing resources available to the client on-premises in the client’s data center. Many companies opt for private clouds for security and regulatory compliance reasons. A hybrid cloud deployment model is a cloud deployment model that combines both public clouds and private clouds.

#### What Are the Types of Cloud Services?

Broadly, cloud deployment models can be categorized as follows:

*   Infrastructure as a Service (IaaS)

*   Platform as a Service (PaaS)

*   Software as a Service (SaaS)

In IaaS, complete infrastructure—storage, networking, physical servers, etc.—is rented, and the client is responsible for setting up and managing everything. In PaaS, infrastructure is managed by the cloud provider, and the client gets an environment for developing and delivering applications. In SaaS, the client gets on-demand access to ready-to-use applications over the Internet.

### What Is Containerization?

Containerization is a form of virtualization, because they both allow for full isolation of applications from underlying infrastructure so that they can be operational in different types of environments. With containerization, we can bundle all of the components of an application needed to run the code into a single lightweight executable called a *container* and run it in an isolated user space on the same shared operating system.

The idea of containerization and process isolation has been around for a long time, but the architectural shift to microservices and the release of the open-source Docker Engine accelerated the widespread adoption of this idea. Another major reason for the widespread adoption of containerization is that it makes the application totally portable. Once we have packaged all the components of an application into a single container image, we can run this image in any environment as long as there is a container runtime in that environment. The way the JVM makes the Java platform independent, similarly containerization makes applications “write once and run anywhere.”

There are many use cases for containerization, but the most popular ones are microservices and multicloud deployment.

#### What Is the Open Container Initiative?

The Open Container Initiative (OCI) is an open governance framework created specifically to develop an open and common industry standard for container runtimes.

The rapid growth in interest and use of container-based solutions has necessitated the development of container technology standards and methods to bundle the application code. Docker and other container industry leaders established the OCI in June 2015\. The runtime specification, image specification, and distribution specification are the three specifications that currently make up the OCI. The image specification outlines standards for the creation of a container image. The OCI image specification contains an image index, an image manifest, a set of file system layers, and a configuration. The distribution specification outlines how to facilitate and standardize the distribution of content.

The advantage of the OCI standard is that you can easily move your application between OCI-compliant container runtimes.

### What Are the Advantages of Containerization Over Virtualization?

Figure [1-4](#606829_1_En_1_Chapter.xhtml#Fig4) illustrates the advantages of containerization over virtualization, which we will explore in detail in this section.

![](images/606829_1_En_1_Chapter/606829_1_En_1_Fig4_HTML.jpg)

An illustration of containerization versus virtualization. The cube at the center leads to portability, better fit for microservices, and resource efficiency on the left, fault isolation at the bottom, and isolation and allocation, scalability and speed, and automation on the right.

Figure 1-4

Containerization versus virtualization

These are the advantages:

*   *Portability*: One of the biggest advantages of containerization over virtualization is portability. A containerized application will run the same in all environments, whether it is development or production, as long as there is an underlying container runtime running in that environment. And that is because a containerized application has everything it needs to run. This is much like how the JVM makes the Java code platform independent.

*   *Isolation and allocation*: In the case of virtualization, you cannot put applications in certain resource boundaries. But with containerization, you can specify the resource limits of containers, thereby putting resource boundaries on the application itself. Please note that here the comparison is between virtualization and containerization technologies to provide resource limits directly on the applications; this comparison is not with runtimes like JVM, which provide an option to limit memory usage. And even if we compare it with runtimes like the JVM, with JVM there is no option to specify CPU and other resource limits, which is possible in the case of containerization.

*   *Better fit for microservices*: Containerized applications are an excellent fit for the microservice architecture because we can deploy and scale containers individually. So, with the microservices architecture, we can decompose our application into smaller services and run each of these services inside a container that can be scaled up or down as per request traffic requirements.

*   *Scalability and speed*: Containers can be created, replicated, or destroyed much faster as compared to hypervisors because the OS kernel is shared among applications. Please note that how fast a container can start will depend on the size of the application, but typically containers can start within a few seconds while virtual machines can take a couple of minutes. And since containers are lightweight and faster to re-create, scaling containers is much easier than scaling virtual machines.

*   *Resource efficient*: Since containers (container images, to be more precise) include only the applications really needed to run, they are much smaller in size as compared to a virtual machine, and this allows the underlying machine (whether physical or virtual) to run more containers on the same server capacity.

*   *Fault isolation*: Each container running on a container runtime runs in isolation from other running containers; therefore, if one container fails, then it doesn’t impact the working of other running containers. In fact, this is an advantage in the sense that if we have an e-commerce application with three services (in turn, containers): account, billing, and catalog. If for whatever reason the account container has crashed, then users can still do cataloging and billing. Please note that fault isolation is not the same as fault tolerance. Containers themselves don’t provide fault tolerance, but container orchestration systems like Kubernetes do.

*   *Automation*: Designing an automation solution that would work seamlessly across different platforms and resources is easier with containerization as compared to virtualization.

### Can Containerized Applications Run on a Cloud Infrastructure?

Yes. Containerized applications don’t depend on the type of hardware infrastructure. Underlying hardware infrastructure can be our own laptop or cloud infrastructure spread across multiple data centers.

### What Is the Microservices Architecture?

Microservices (or the microservices architecture) is a cloud-native architectural approach in which an application is decomposed into many loosely coupled and independently deployable services.

The microservices architecture has many characteristics, but the following are the most essential characteristics of any microservices architecture-based application:

*   Each application service should be independently deployable.

*   There should not be any tight coupling between the services of the application. This basically means that if a change is needed in one service, then another service should not be significantly impacted.

*   Each service should be built around a single business function or use case.

*   Each service should be designed for failure without bringing down the complete application. This basically means that if a service crashes or fails, then the entire application should not come down.

*   Each service should communicate with the other using a lightweight protocol like HTTP and a lightweight data exchange format like JSON.

*   Preferably, all interfacing with all the services should pass through some API Gateway.

Figure [1-5](#606829_1_En_1_Chapter.xhtml#Fig5) is a simple graphical depiction of the microservices architecture.

![](images/606829_1_En_1_Chapter/606829_1_En_1_Fig5_HTML.jpg)

An architecture consists of the clients on the left. They lead to the A P I gateway. It leads to the microservices with services 1 and 3 at the top and service at the bottom. The block below microservices is a container management and orchestration platform.

Figure 1-5

Microservices architecture

The microservices architecture has many advantages, but the following are some fundamental ones:

*   *Easier to build*: The whole idea behind the microservices architecture is to break down a big application into smaller pieces, so it gets easier to build smaller pieces. Different teams can work on each piece with a total focus on a single business function.

*   *Easier to deploy*: Since services in a microservices architecture are smaller, they will have fewer environmental dependencies and other complications related to deploying a large application, making them easier to deploy.

*   *Easier to maintain*: If a bug arises in a large application, then it can become a major challenge because of so many moving parts, but if the application size is small, then it becomes easier to find issues and maintain the application.

*   *Higher performance and scalability*: Most commonly, each of the services of the microservices architecture gets deployed on a containerized platform, and containers inherently provide performance and scalability.

#### Microservices vs. Monolithic

The microservices architectural approach is in contrast to the monolithic architectural approach, in which everything is bundled into one application and shipped as a single deployable unit. The biggest disadvantage of monolithic architectural approach is that if one part of the application fails or crashes, it brings down the entire application because everything is tightly coupled. The microservices architecture remedies this problem by promoting cohesion and loose coupling.

#### Microservices vs. SOA

The microservices architectural approach is also contrasted with the service-oriented architecture (SOA) architectural approach, in which reusable components are designed via service interfaces. The central component of SOA architecture that performs integrations between applications is an enterprise service bus (ESB). The biggest disadvantage of this architectural approach is that over time, the system can become more and more complex and end up with several interdependencies between services. To sum up, SOA architecture is around integration and has enterprise-wide scope, while microservices are around application design architecture and have application-wide scope.

### How Is Containerization Different from the Microservices Architecture?

I think it is incorrect to compare containerization and the microservice architecture. Containerization and the microservices architecture are not competing technologies but rather complementing technologies. Using a microservices architecture, an application is broken down into smaller services, and then each service is deployed in a separate container that can be scaled up and down as per the requirements.

A container is a key component of the microservices architecture, and other key components and technologies are Kubernetes, API gateways, and messaging.

### What Is the Future of Containerization?

Even though containerization has taken center stage in the last decade, I still think the future of containerization is just getting warmed up. Eventually, almost all applications (whether enterprise applications or small applications) will get containerized to take maximum advantage of the cost benefits offered by the cloud computing model and ease of application maintenance and scalability.

Many prominent technology research firms have done numerous polls, and all of the results agree that containerization is the way of the future.

## Understanding Key Container Technologies

In this section, we will understand two key container technologies: Docker and Kubernetes. We will also discuss Red Hat’s OpenShift Container Platform (OCP) and what is it means to be “cloud-native.”

### What Is Docker?

Docker is an open-source platform that allows you to develop, run, and ship containerized applications. Simply put, Docker is a container runtime that enables you to package all your application code along with its dependencies (external as well as system) into an image and then create containers by running the image.

A container runtime is a piece of software that knows how to run a container from a container image. Docker is one of the most popular container runtimes. There are other popular container runtimes, such as the following:

*   *CRI-O*: A Kubernetes Container Runtime Interface (CRI) implementation that makes it possible to use runtimes that are compliant with OCI standards.

*   *containerd*: A Cloud Native Computing Foundation (CNCF) project and another open-source container runtime, which was introduced as an alternative to Docker with its significant focus on simplicity, robustness, and portability.

Before Kubernetes v1.24, there was a direct integration with Docker Engine using a component named Dockershim. Kubernetes v1.27 requires that you use a runtime that conforms to the Container Runtime Interface.

### What Is Kubernetes?

Kubernetes allows you to deploy, scale, and manage containerized applications in a regulated and automated manner. Simply put, Kubernetes is a container orchestrator. Within the technical community, Kubernetes is also referred to as K8s. Using container runtimes like Docker, you can package your code, dependent libraries, and runtime into an image and run it to create containers, but containers are transient; if your container crashes, you will need to ensure that another container is created automatically, so these are the kinds of things that a container orchestrator like Kubernetes does. Kubernetes also enables you to do resource management, group the containers to create clusters, etc.

There are many technologies and projects that are built on Kubernetes, for example, Kubeflow. The Kubeflow project aims to simplify the overall design, portability, and scalability of machine learning (ML) workflow deployments on Kubernetes.

### What Is Red Hat’s OpenShift Container Platform?

The OpenShift Container Platform (OCP) is a highly scalable Kubernetes platform by Red Hat that allows you to develop and run containerized applications. Using OCP, you can quickly scale an OCP cluster from a handful of servers to hundreds of thousands of servers.

The OpenShift Container Platform has its foundation in Kubernetes, and it integrated very well with other Red Hat technologies, which allows you to quickly extend and move your application from a single server or VM to any cloud environment. The OCP provides enterprise-level enhancements to Kubernetes, such as the following:

*   *Hybrid cloud deployments*: You can deploy your OCP clusters in a variety of cloud deployment models.

*   *Red Hat Enterprise Linux CoreOS (RHCOS)*: This is a container-tailored OS created specifically for hosting containerized applications and is the OS platform used by OCP. This RHCOS includes CRI-O as the container runtime. CRI-O is a Kubernetes CRI implementation that makes it possible to use runtimes that are compliant with OCI standards. the CRI-O container runtime is known to deliver a better Kubernetes experience.

*   *Integrated Red Hat technology*: Major components of the OCP are the enterprise edition of Red Hat Linux (RHEL) and other Red Hat technologies. OCP thus gains from Red Hat’s extensive certified testing programs for business-grade software.

### What Does Being “Cloud-Native” Mean?

In simple words, “being cloud-native” means your application/design/solution is compatible with the cloud computing delivery model. Cloud-native is a software approach to developing and running applications that takes full advantage of the distributed computing capabilities provided by the cloud delivery model.

Cloud-native apps are designed to get maximum benefits from the elasticity, flexibility, resiliency, and scalability that are offered by cloud computing.

Cloud-native technologies such as microservices and container orchestrators allow you to create, deploy, run, and scale containerized and noncontainerized applications in any sort of cloud deployment model.

### What Is Serverless?

Serverless is a cloud computing development model that enables developers to build applications without the need to manage servers. Serverless doesn’t mean that there are no servers; servers are there, but they are totally transparent to the application development. This means that application developers need not worry about underlying servers; the cloud provider makes sure that all the server management tasks like provisioning and maintenance are duly handled. Developers can simply deploy their code in a serverless environment.

The serverless development model commonly falls into two cloud computing offerings: function as a service (FaaS) and backend as a service (BaaS).

BaaS provides ready-to-use access for a number of backend services such as logging, authentication, auditing, encryption and decryption, etc. FaaS is a cloud service that is based on events; some external event will trigger the code/logic written by developers, and clients get changed only when the code/logic is executed. This makes FaaS a very economical option.

Since with serverless computing there is no need to manage servers and other overhead, the serverless computing model is great for rapid development. Almost all major cloud providers provide a serverless service that can be used for rapid development, like GCP, which provides Google Cloud Functions; Azure, which provides Microsoft Azure Functions; and AWS, which provides AWS Lambdas.

FaaS and serverless are often used synonymously, but technically speaking, they are different. FaaS is just a small subset of the serverless development model. Serverless is a very broad category that encompasses many cloud computing categories like storage, computing, messaging, API gateways, etc.

The biggest advantage of the serverless computing model is that customers pay only for the computing resource that is being used, and that is because the serverless environment will provision the computing resources on demand, scaling them upward based on incoming requests and scaling back to zero when there are no requests.

#### What Is Knative?

Knative allows you to build event-driven, serverless, and cloud-native applications. Knative lets you build serverless containers in Kubernetes environments. Knative is an open-source project and is currently run by the Cloud Native Computing Foundation (CNCF). Google developed it in collaboration with IBM, Red Hat, and several other companies.

Knative also comes under the umbrella of serverless. Therefore, much like serverless, with Knative, developers need not worry about the underlying infrastructure and servers and can totally focus on the application code. A Knative application can be deployed to both Kubernetes and OpenShift.

### Why Use Docker and Kubernetes?

Container runtimes like Docker and container orchestrators like Kubernetes are now the foundation of containerized application development. And together, microservices, containers, and Kubernetes form an indispensable part of the cloud computing ecosystem.

All these technologies complement each other. So, it goes like this: using a microservices architecture, you will decompose your application into smaller services, which is needed so that the whole application is loosely coupled and the failure of one service doesn’t bring down the whole application. Then, you will use a container runtime like Docker to run each of these services as a container, which is needed because containers are very lightweight and hence can be scaled up and down very quickly, responding to incoming traffic. Then, you will use a container orchestrator like Kubernetes to manage and orchestrate all application containers, which is required to provide high availability and fault tolerance to the application. And all these application containers will run on either a physical machine (most likely not) or a virtual machine, which would be running in the cloud.

## Comparing Key Container Technologies

In this section, we will compare and contrast key container technologies.

### What Are the Alternatives to Docker?

The introduction of Docker Engine in 2013 popularized the concept of containerization, and at one point, in 2017, as per a survey, Docker made up 99 percent of containers. But since then, many alternatives to Docker have evolved. The following are the top five Docker alternatives (not listed in any particular order). All five alternatives are open-source.

*   containerd

*   runC

*   Podman

*   LXC (Linux Containers)

*   Cloud Foundry

Podman is a daemon-less architecture that is more secure than Docker. LXC is preferred for data-intensive applications and operations.

### What Are the Alternatives to Kubernetes?

As of 2023, Kubernetes is inarguably the most popular open-source container orchestrator. Below are a few open-source container orchestrator alternatives to Kubernetes:

*   Docker Swarm

*   Marathon

*   Nomad

Docker Swarm is the most popular open-source container orchestrator alternative to Kubernetes and is best suited when your application already uses Docker technologies such as Docker Engine, Docker Compose, Docker Hub, and so on. Marathon is a container orchestration platform that is open-source and was created by the University of California, Berkeley, for Mesosphere’s DC/OS and Apache Mesos. Nomad is a simple container orchestration platform by HashiCorp.

Almost all major cloud providers have used Kubernetes as their foundation and created their own managed Kubernetes service. The following are the managed Kubernetes services that are based on paid subscriptions:

*   GCP offers the Google Kubernetes Engine (GKE).

*   Microsoft Azure offers the Azure Kubernetes Service (AKS).

*   Amazon offers the Amazon Elastic Kubernetes Service (Amazon EKS).

*   Red Hat offers the OpenShift Container Platform (OCP).

### How Are Kubernetes and Docker Related?

Docker is a container runtime, and Kubernetes is a container orchestrator that supports containers from many different container runtimes. Kubernetes supports most of the popular container runtimes such as Docker, containerd, etc.

A good analogy is that the way you run applications on an operating system, you run containers on Kubernetes; the way the operating system can run one or more applications, Kubernetes can run one or more containers; the way the operating system orchestrates the running of applications, Kubernetes orchestrates the running of containers.

It would be wrong to compare Docker and Kubernetes because they are not competing technologies but rather complementary technologies. Docker and Kubernetes can be used together or separately; however, they greatly benefit from each other.

If you really want to draw a comparison between Docker technology and Kubernetes technology, then it is better to compare Kubernetes to Docker Swarm because both are container orchestrators.

### How Is Kubernetes Different from Docker Swarm?

Both Kubernetes and Docker Swarm offer container orchestration, but Kubernetes offers more advanced and comprehensive container orchestration capabilities. The biggest selling point of Docker Swarm is its ease of use and integration with other Docker technologies, so if you are building your system around Docker technologies, then Docker Swarm is a better fit for container orchestration requirements.

In terms of scalability and monitoring, Kubernetes provides better features. Kubernetes provides built-in horizontal scaling, while Docker Swarm doesn’t. But in terms of load balancing, Docker Swarm provides automatic load balancing, while Kubernetes doesn’t.

From the developer’s and administrator’s perspective, Kubernetes has a much higher learning curve than Docker Swarm.

### How Is Kubernetes Different from Red Hat OpenShift, Google Kubernetes Engine, and Others?

Kubernetes is an open-source technology, while OpenShift by Red Hat, GKE by Google Cloud, AKS by Azure Cloud, and EKS by Amazon Cloud are managed services. Managed services mean that customers pay for their usage.

An important thing to note is that all Kubernetes-managed services such as OpenShift, GKE, AKS, and EKS have the Kubernetes kernel at their foundation, and then they enhance the Kubernetes experience and offer more features on top of it. One of the many advantages of these managed Kubernetes services is that they provide a very user-friendly GUI.

## Summary

Over the past several decades, the application deployment model has evolved from a traditional deployment model to a virtualized deployment model to a containerized deployment model. Virtualization is a technology that allows us to virtualize computing resources such as servers, networks, storage, etc., and a hypervisor is a software that creates and runs virtual machines. Containerization is a form of virtualization because they both allow for full isolation of applications so that they can be operational in multiple environments.

A distributed design, also known as distributed architecture, is a group of computing systems spread across multiple computing nodes that work together to achieve a common goal. Cloud computing is the delivery of computing resources on an on-demand basis, and the client pays on a usage basis. Microservices (or the microservices architecture) is a cloud-native architectural approach in which an application is decomposed into many loosely coupled and independently deployable services.

Virtualization and distributed architecture are enablers of cloud computing. And containerization and the microservices architecture are complementary technologies that, when combined, provide a very cost-effective, scalable, and fault-tolerant application ecosystem.

Docker is an open-source platform that allows you to develop, run, and ship containerized applications. Kubernetes allows you to deploy, scale, and manage containerized applications in a regulated and automated manner. Simply put, Kubernetes is a container orchestrator. The OpenShift Container Platform is a highly scalable Kubernetes platform by Red Hat that allows you to develop and run containerized applications.

There are five popular alternatives to Docker: containerd, runC, Podman, LXC, and Cloud Foundry. And there are three popular alternatives to Kubernetes: Docker Swarm, Marathon, and Nomad.

In the next chapter, we will start diving into Kubernetes concepts and learn about the history and architecture of Kubernetes.

# 2. Kubernetes Deep Dive

After building a solid foundation of containerization concepts in the previous chapter, in this chapter, we will kick off our Kubernetes journey. We will start our discussion by going through the history of Kubernetes, including who developed and designed Kubernetes. We will also learn about the role of the Linux Foundation and the Cloud Native Computing Foundation (CNCF) in the evolution of Kubernetes.

After running through the historical background of Kubernetes, we will discuss the architecture of Kubernetes. You will learn what Kubernetes is and, more importantly, what Kubernetes is not. We will explore two primary components of Kubernetes architecture: the master node and the worker node. We will also explore several components of these two primary components. We will understand in detail what the purpose of each component is and how communication happens between them.

Next, we will touch on an important topic: object management and garbage collection in Kubernetes. In Kubernetes, almost every entity is an object, so it is important to understand how objects are managed and garbage collected.

Lastly, we will go through some key concepts related to the installation of Kubernetes and several tools available for installing Kubernetes.

## History of Kubernetes

In this section, we will go through the history of Kubernetes and understand the role of the Linux Foundation and the Cloud Native Computing Foundation in the evolution of Kubernetes.

### How Did Kubernetes Come into Existence?

Kubernetes traces its lineage to, and was highly inspired by, Borg, Google’s secret container management system. For decades, Google ran its power-intensive online services such as Google Search, Gmail, and YouTube on Borg.

According to Craig McLuckie, cofounder of Kubernetes, the journey of Kubernetes began in the summer of 2013 when he pitched the idea of an open-source container management system to Urs Hölzle. Although it didn’t go well at that time, but good ideas eventually win at Google, and later this idea of an open-source container management system gave birth to Kubernetes. Originally, the project was named Seven of Nine, but later it was changed to Kubernetes.

Trivia

The Kubernetes logo retains seven sides in homage to the original name.

Kubernetes inherited four of its core features directly from Borg:

*   *Pod*: A pod is the fundamental unit of scheduling in any container management system. A pod is used to run one or more containers, and containers that are part of the same pod will always get scheduled on the same machine.

*   *Services*: A Kubernetes service is used to expose the application, which is running on a set of pods, as a network service. Container management systems such as Borg and Kubernetes use the concept of a service for naming and load balancing.

*   *Labels*: In container management systems like Borg and Kubernetes, labels organize/segregate a set of objects, and label selectors select the objects based on specified labels.

*   *IP-per-pod*: Both Borg and Kubernetes are based on the IP-per-pod networking model. In this model, each pod has a single and unique IP address that is assigned from the pod CIDR range of its node, and within the same pod, all containers will share the same IP address.

Borg, and thus effectively Kubernetes as well, was designed to provide three main benefits.

*   To hide all the resource management and failure handling details from the users so that they can totally focus on their primary task, i.e., application development

*   To reliably operate the applications running on it with high availability

*   To run the workloads across hundreds to thousands of machines

Between Borg and Kubernetes, Google designed and implemented another container management system called Omega. Omega was created to enhance and improve the architecture and design of Borg. So, Google designed three container management systems: Borg, Omega, and Kubernetes. Google kept Borg and Omega as internal systems while open-sourcing Kubernetes.

### What Is the Linux Foundation?

The Linux Foundation is an organization that was created in 2000 as a result of the merger between the Free Standards Group and Open Source Development Labs.

In April 2015, Google introduced Borg to the world. The Linux Foundation and Google partnered to create a project named Cloud Native Computing Foundation and released Kubernetes v1.0, which subsequently became part of the CNCF.

### What Is the Cloud Native Computing Foundation?

The Cloud Native Computing Foundation is a project that was created as a result of the partnership between Google and the Linux Foundation, with an aim to open-source Kubernetes and create a dedicated team that can work toward the growth of containerization technologies such as microservices, containers, container orchestration systems, and cloud applications.

CNCF hosts many cloud-native projects and provides all the needed resources for these open-source projects. CNCF categorizes projects into four categories.

*   *Graduated*: Projects that are considered stable and widely adopted in the production

*   *Incubating*: Projects that are successfully used in production but only by a small number of users

*   *Sandbox*: Projects that are in the experimental or R&D phase

*   *Archived*: Projects that have become inactive and have reached the end of their life cycle

Kubernetes was accepted to CNCF on March 10, 2016, and currently is at the Graduated project maturity level.

## Kubernetes Architecture

In this section, we will explore the architecture of Kubernetes. We will go through the important features of Kubernetes and understand what Kubernetes is not.

### What Is the Architecture of Kubernetes?

When you deploy Kubernetes, you get a Kubernetes cluster—it’s as simple as that! A Kubernetes cluster commonly contains one or more master nodes and one or more worker nodes. Every Kubernetes cluster must have at least one worker node.

Figure [2-1](#606829_1_En_2_Chapter.xhtml#Fig1) shows a typical Kubernetes cluster, highlighting three main components: the master node (also known as the *control plane*), the worker node, and the cloud API provider. The master node is where all cluster management and execution decisions reside; it can be thought of as the mind of the Kubernetes cluster. The worker node is where the pods are created and run, and a pod is the Kubernetes component inside which your application runs. The master node is responsible for managing the worker nodes.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig1_HTML.jpg)

An overview of the Kubernetes cluster. It begins with master node including kube-scheduler, kube-controller manager, kube-A P I server, and cloud controller, followed by worker node including kube-proxy, and kubelet, and finally to cloud A P I provider.

Figure 2-1

Kubernetes architecture

From a production environment perspective, there should be more than one master node running across multiple failure zones, providing fault tolerance and high availability. However, from a technical perspective, it is possible to have just one master node in a Kubernetes cluster.

### What Are the Key Features of Kubernetes?

There are many features and advantages that can be attributed to Kubernetes, as shown in Figure [2-2](#606829_1_En_2_Chapter.xhtml#Fig2).

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig2_HTML.jpg)

An overview of the features of Kubernetes. It includes automated rollouts and rollbacks, horizontal scaling, secret and config management, self-healing, service discovery and load balancing, automatic bin packing, batch execution, and storage orchestration.

Figure 2-2

Kubernetes features

The key features are as follows:

*   *Automated rollouts and rollbacks*: Kubernetes iteratively rolls out configuration or code changes while ensuring that the application’s health is green and that all the instances of the application are not killed at the same time. If anything goes wrong, Kubernetes will automatically roll back the changes.

*   *Self-healing*: Kubernetes tries to self-heal containers and pods. Kubernetes will try to restart the container that has failed; try to replace and reschedule the pods when the node dies; and automatically bring down the containers and pods that don’t answer to the configured health checks.

*   *Automatic bin packing*: Containers get automatically placed based on their specific requirements of computing resources, without any downtime for the application.

*   *Horizontal scaling*: You can scale your application manually using a simple command or GUI click, or scale it automatically based on CPU usage.

*   *Batch execution*: Kubernetes provides batch execution capabilities using Kubernetes jobs or cronjobs.

*   *Secret and configuration management*: Kubernetes provides Secret and ConfigMap objects to manage your confidential and nonconfidential data.

*   *Load balancing and service discovery*: Kubernetes gives each pod its own IP address and gives a single DNS so that a set of pods can be reached using the same DNS name. This caters to the requirement of load balancing and service discovery.

*   *Orchestration of storage*: Kubernetes enables you to mount the storage of your choice.

### What Is Kubernetes Not?

While it is important to understand what Kubernetes is, it is equally important to understand what Kubernetes is not. The following are points that clear up any major confusion about what Kubernetes is not:

*   Kubernetes is not a runtime for a specific type of programming language or technology. Kubernetes allows running any kind of application, as long as it can run inside a container.

*   Kubernetes is not a source code building and deployment tool. It is often assumed that Kubernetes can also build and deploy the source code, but this is the wrong assumption.

*   Kubernetes doesn’t provide middleware services that are needed for running an application, meaning services such as databases, MQs, memory caches, etc. You can run an MQ or an in-memory cache like Redis on a Kubernetes cluster, but Kubernetes doesn’t provide it; you need to do that.

*   Kubernetes doesn’t provide CI/CD pipelines to deploy source code or build applications.

*   Kubernetes is neither infrastructure as a service (IaaS) nor platform as a service (PaaS), as commonly thought.

In the end, Kubernetes is not just an orchestration system; it is much more than that. In fact, Kubernetes removes the necessity for any sort of orchestration. Strictly speaking, the orchestration process defines a workflow to reach from A to D (A to B, then B to C, and then C to D). But Kubernetes doesn’t define a hard workflow like this; Kubernetes simply tries to regulate the cluster’s existing state toward the cluster state, which was specified using the Kubernetes template/specification.

## Master Node (Control Plane)

Figure [2-3](#606829_1_En_2_Chapter.xhtml#Fig3) shows a simplified view of the master node and its key interactions. The kube-apiserver component is the key component of the control plane or master node and is responsible for all the interactions within and outside of it.

Note

The *master node* is also known as the *control plane*, and the terms are used interchangeably.

The Kubernetes cluster runs on top of either a physical or virtual environment.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig3_HTML.jpg)

An overview of the Kubernetes cluster. The master node includes kube-scheduler, kube-controller manager, kube-A P I server, and cloud controller, followed by worker node includes external clients, cloud provider A P I, and underlying infrastructure.

Figure 2-3

Master node components

### What Does the Master Node Do?

Master node components make scheduling and controlling decisions related to the cluster. Simply put, the master node manages the whole Kubernetes cluster, which includes the worker nodes.

The following are a few examples of what master nodes do:

*   Suppose a pod needs to be scheduled; that scheduling decision will be made by the master node component.

*   Suppose a pod is defined to have three replicas, but one pod has gone down. The master node component will ensure that a new replica is created so that the specification of three replicas is met.

### What Are the Different Components of the Master Node?

The following are the key components of a master node or control plane:

*   API server (kube-apiserver)

*   Scheduler (kube-scheduler)

*   Controller managers (kube-controller-manager)

*   Data store (etcd)

### What Is the API Server (kube-apiserver)?

The kube-apiserver component implements and exposes the Kubernetes API and validates and configures data for the API objects. The kube-apiserver component provides an entry point to the calls made using the Kubernetes REST API. All the requests are targeted to kube-apiserver, whether coming from the worker node or any other channel. The kube-apiserver component can be thought of as the front end of the Kubernetes master node.

kube-apiserver exposes an HTTP API, through which any component or client can communicate with the API server. Most of the operations performed by the `kubectl` or `kubeadm` command-line interface use this Kubernetes API. The Kubernetes API can also be accessed using REST calls.

kube-apiserver is the only component of the control plane or master node with which the worker nodes interact.

The kube-apiserver component can be scaled horizontally so that at any point in time you can deploy more kube-apiserver instances and load balance the incoming traffic between those kube-apiserver instances.

### What Is the Scheduler (kube-scheduler)?

The kube-scheduler component contains all the scheduling algorithms and makes all the scheduling-related decisions for the Kubernetes cluster. So, whenever a request for a new pod or node comes in, the kube-scheduler component checks the current state of the Kubernetes cluster, checks if any limit is breached, etc., and accordingly makes the scheduling decision.

Note

The kube-scheduler component doesn’t launch the pod; it only selects the most suitable node for running the pod and writes the name of that node on the pod object. It is the kubelet component of the worker node that will pull the image, create the container, start the container, etc.

### What Is the Controller Manager (kube-controller-manager)?

The controller manager runs processes and controllers to regulate the state of the Kubernetes cluster. They are continuous watch loops that compare the cluster’s existing state to the specified state, and in case of any mismatch between the states, corrective action is taken.

Suppose, for whatever reason, that a node comes down. The kube-controller-manager component will detect this failure and respond to it by rescheduling the pods running on that failed node to a healthy node.

The following are some types of kube-controller-managers:

*   *Node controller*: Watch loop noticing and responding to node failures

*   *Job controller*: Responsible for watching job and cron-job objects

*   *Endpoint slice controller*: Responsible for managing EndpointSlice.

*   *Service account controller*: Responsible for managing the ServiceAccounts inside namespaces

### What Is etcd?

etcd is a distributed key-value store that stores and manages all the vital data required for any distributed system to function. Kubernetes is among the most popular use cases of etcd; in Kubernetes, etcd is used to store and manage the config data and data related to the Kubernetes cluster state.

Please note that etcd is not used to store any sort of client application data.

### What Is cloud-controller-manager?

The cloud-controller-manager component lets you manage your cloud provider’s API, but if you are not running your Kubernetes cluster on cloud infrastructure, then you might not need this component. The way kube-controller-manager component runs controllers that manage and regulate core Kubernetes resources, and cloud-controller-manager runs controllers that manage and regulate cloud provider resources. For example, if you want to use a cloud provider’s load balancer or persistent storage, it will be provisioned and managed using a cloud-controller-manager component.

The cloud-controller-manager component was added to the Kubernetes architecture as part of Kubernetes v1.6\. Before that, its functionality was part of kube-controller-manager. This was separated to decouple the core Kubernetes design and code from the cloud providers.

### Can the Master Node and Worker Nodes Run on the Same Machine?

Technically speaking, running a master node and worker nodes on the same machine is possible, but it is not recommended. The best practice is to run the master node on a different machine than the worker node. And if it is a production environment, then it is better to have more than one machine to run your master nodes.

## Worker Node

Worker nodes in a Kubernetes cluster run containerized applications. Figure [2-4](#606829_1_En_2_Chapter.xhtml#Fig4) shows all the components of a worker node and its key interactions.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig4_HTML.jpg)

An overview of the worker node. The components of the worker node includes kube-proxy, kubelet, and container runtime. Double arrows are indicated between master and worker nodes.

Figure 2-4

Worker node components

### What Are the Components of a Worker Node?

Every worker node within a Kubernetes cluster must run three services:

*   Node agent (kubelet)

*   Node agent (kube-proxy)

*   Container runtime

### What Is the Node Agent kubelet?

kubelet is the main node agent that runs on every worker node of the Kubernetes cluster. The kubelet node agent enables the interfacing between kube-apiserver and the worker nodes. This kubelet node agent is also responsible for managing pod requirements such as mounting volumes, starting containers, and reporting status.

A PodSpec, which is just a JSON or YAML object describing the specification of a pod, is the object on which kubelet depends to work. kube-apiserver sends pod specifications to kubelet, and then it is the responsibility of kubelet to ensure that all the containers are running as per the requirements defined in that pod specification. kubelet registers the node with the API server.

It is the kubelet component of the worker node that pulls the image (either from the image registry or from a pre-downloaded image from the local system), creates the container, and starts the container, as you can see in the following output. Please note that kubelet does not manage containers that are not created by Kubernetes.

```
Type    Reason      Age      From                   Message
-------------------------------------------------------------
Normal  Pulled      45s      kubelet                Container image "nginx:1.10.1" already present on machine
Normal  Created     45s      kubelet                Created container ha-nginx-c-1
Normal  Started     44s      kubelet                Started container ha-nginx-c-1
```

### What Is the Node Agent kube-proxy?

Each worker node runs a network proxy, known as *kube-proxy*, that is responsible for all networking-related things on the worker nodes. kube-proxy is responsible for the maintenance of all the networking-related rules and uses them to enable pod communication from within and outside the cluster.

### What Is the Container Runtime?

Simply put, the *container runtime* is the piece of software that knows how to create and run containers from a container image. A container runtime can be thought of as OS virtualization.

Kubernetes is not a container runtime but a container orchestrator; therefore, Kubernetes needs an underlying container runtime to manage the life cycle of containers. Kubernetes supports many container runtimes, such as the following:

*   *Docker*: First container runtime, launched in 2013

*   *containerd*: A robust runtime for containers

*   *CRI-O*: A lightweight runtime for containers

### What Is the Container Runtime Interface?

The Container Runtime Interface (CRI) is used to plug in many different container runtimes, without any need to rebuild the container software. Every worker node needs a working container runtime, and the CRI is the communication interface between kubelet and the OCI-compliant container runtimes. CRI consists of gRPC APIs, libraries, and buffers to facilitate this communication interface.

The CRI was introduced as part of Kubernetes v1.5 to decouple the Kubernetes core design from the underlying container runtimes. Before v1.5, container runtimes like Docker and rkt were directly integrated into the Kubernetes design. But this changed with v1.5, and now any OCI-compliant container runtime can be used with Kubernetes.

kubelet communicates with a CRI shim, and there can be different CRI shims for different container runtimes. For example, for integrating Docker, there is a Docker CRI shim. Figure [2-5](#606829_1_En_2_Chapter.xhtml#Fig5) demonstrates the use of CRI shims to interface with container runtimes.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig5_HTML.jpg)

A flow diagram depicts the C R I shims to interface with container runtimes. It begins with kebelet, followed by C R I layer including docker C R I shim and container shim. Docker C R I shim follows docker container runtime, and the container shim follows its runtime.

Figure 2-5

CRI shim

## Communication Between Worker Nodes and Master Nodes

In this section, we will look at how the master node and worker node communicate with each other.

### How Does the Worker Node Communicate with the Master Node?

The communication from the worker node to the master node is facilitated using kube-apiserver (on the master node side) and kubelet (on the worker node side). All API requests, whether generated from the worker node or another source, terminate at the API server (kube-apiserver). Commonly, the API server (kube-apiserver) is set up to accept remote connections over an HTTPS port (typically 443).

The worker nodes are given the cluster’s public root certificate, so secure communication can happen between the API server and worker nodes. If a pod wants to securely interface or communicate with the API server, it can be done via a service account.

### How Does the Master Node Communicate with the Worker Node?

Primarily, there are two ways the master node can communicate with the worker node. First, the master node’s API server (kube-apiserver) communicates with the worker nodes’ kubelet. Second, the master node’s API server (kube-apiserver) communicates directly to any pod or any service running on any node.

#### API Server to kubelet

The master node’s kube-apiserver can communicate with the worker nodes’ kubelet for the following reasons:

*   For extracting and checking pod logs

*   For interfacing with running pods

*   For enabling functionalities related to networking

Any request generated from kube-apiserver will be processed by kubelet, and in the default mechanism kube-apiserver doesn’t validate the SSL certificate of kubelet; therefore, this communication between kube-apiserver and kubelet is unsafe. However, you can force SSL certificate verification by using the `--kubelet-certificate-authority` flag. SSH tunnelling is another option for communication between the API server and kubelet.

#### API Server to Pods, Services, and Nodes

The master node’s API server (kube-apiserver) can directly communicate with the pods or services running in the worker node by making an HTTP or HTTPS request using the API URL. By default, these requests are neither encrypted nor authenticated, so they are not recommended for communication between the master node and worker nodes.

## Object Management and Garbage Collection

Almost every entity in Kubernetes is an object; therefore, it important for us to walk through object management and garbage collection in Kubernetes.

### What Are Objects in Kubernetes?

In Kubernetes, objects are entities that are created and stored in the cluster and are used to represent the cluster’s state. Kubernetes keeps updating these objects to reflect the latest state. When you create a pod, deployment, job, or namespace, you are basically creating a Kubernetes object.

You can create, update, or delete these Kubernetes objects using the Kubernetes API. Recall that kube-apiserver exposes an HTTP API, through which any component or client can communicate with the API server, and using the Kubernetes API you can query and update any object/entity state.

Using client libraries, you can use the Kubernetes API directly in your application code. Kubernetes provides client libraries for all popular languages; you can download the needed client library and use it in your application to communicate with the kube-apiserver component of the Kubernetes cluster. This way, you do not need to implement the API calls and request/response types yourself.

### What Are the Important Elements of a Kubernetes Object?

In Kubernetes, most of the objects include two fields that are used to define, and manage, the object’s configuration: `spec` and `status`. The `spec` field defines the desired state of the object, and it is a mandatory field. The `status` field described the object’s existing state, which gets regularly modified by the Kubernetes.

When you create a Kubernetes object, apart from the `spec` field, you need to provide some more basic information, such as the name of the object. Let’s examine the Kubernetes `Deployment` object in Listing [2-1](#606829_1_En_2_Chapter.xhtml#PC2).

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: ha-nginx-deployment
spec:
selector:
matchLabels:
app: ha-nginx-d
replicas: 2
template:
metadata:
labels:
app: ha-nginx-d
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 2-1
A Sample Deployment Object
```

The following are the basic fields that are associated with almost every Kubernetes object. Note these are the top-level fields for every object.

*   `apiVersion`: Specifies the Kubernetes API version for this object.

*   `kind`: Specifies which Kubernetes object this is. This is a deployment object, which is why the value is `Deployment`, but if this were a `Pod` object, then the value would have been `Pod`.

*   `metadata`: Specifies the metadata that can be used to uniquely identify the object. In the metadata field, you can specify the name of the object, the ID of the object, or the namespace of the object.

*   `spec`: Specifies the specification of this object. In other words, this is the desired state of the Kubernetes object.

You can put the template/specification code shown in Listing [2-1](#606829_1_En_2_Chapter.xhtml#PC2) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check the successful creation of the Kubernetes deployment, as shown in Figure [2-6](#606829_1_En_2_Chapter.xhtml#Fig6):

`kubectl get deployment ha-nginx-deployment`

`kubectl get pods`

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig6_HTML.jpg)

An output page displays the execution of the Kubernetes deployment. It includes the deployment name, ready state, up-to-date, available numbers, and age. Here, the command is running on two of the accessible Kubernetes.

Figure 2-6

Execution logs depicting the successful creation of the deployment

Please note that the format and nesting of the `spec` field will be different for each Kubernetes object. For example, Table [2-1](#606829_1_En_2_Chapter.xhtml#Tab1) shows a spec field comparison for `Pod` and `Deployment` objects. In the `Deployment` object, notice that `spec.template` has a `spec` field, which is nothing but the `spec` of the `Pod` object, and that is because a Kubernetes deployment consists of one or more pods.

Table 2-1

Specification for Pod and Deployment Objects

| Pod Object | Deployment Object |
| --- | --- |
| `spec:`  `containers:`  `- image: nginx:1.10.1`    `name: ha-nginx-c-1`    `ports:`    `- containerPort: 80` | `spec:`  `replicas: 2`  `selector:`    `matchLabels:`        `app: ha-nginx-d`  `template:`    `metadata:`      `labels:`          `app: ha-nginx-d`    `spec:`      `containers:`      `- image: nginx:1.10.1`          `name: ha-nginx-c-1`          `ports:`          `- containerPort: 80` |

Note

To create a Kubernetes object, commonly the object definition/template/specification is placed in a YAML file and executed with the `kubectl create` or `kubectl apply` command.

The difference between the `kubectl create` and `kubectl apply` commands is discussed in Chapter [10](#606829_1_En_10_Chapter.xhtml).

Lingo

There is no strict way to refer to the Kubernetes code present in YAML files; we will refer to it as template/specification code, which is also commonly used.

Recall that there are two ways to create objects in Kubernetes: either use the `kubectl` command or use the Kubernetes REST API, but whichever way you use for creating an object, kube-apiserver needs the object definition in JSON format. So, this means when you create an object using the `kubectl` command by specifying the YAML file, the `kubectl` command converts the YAML object into a JSON object before calling kube-apiserver.

### How Do You Manage Objects in Kubernetes?

There are three primary techniques for managing objects in Kubernetes:

*   Commands that are imperative

*   Specifying object configuration using an imperative approach

*   Specifying object configuration using the declarative approach

Recommendation

Kubernetes object management should be handled using only one approach; you should not try to mix and match the techniques. Try to follow a standard approach for object management.

#### Imperative Commands

In the imperative command technique, you use the `kubectl` command to work directly on the live objects in the cluster. If you just want to execute a one-off task in the cluster, then you can use this technique:

```
kubectl create deployment ha-nginx --image nginx:1.10.1
```

This command is an example of an imperative command where you are creating a deployment based on the `nginx` image.

The advantage of using the imperative command technique is that you can write commands in the form of a single action word.

The disadvantages of using the imperative command technique are follows:

*   It doesn’t provide a history of the previous configuration because imperative commands directly work on live objects in the cluster.

*   It doesn’t work with change review processes and doesn’t create source code revisions because you are directly creating and executing the command.

*   It doesn’t give a standard template for new object creation.

#### Imperative Object Configuration

In the imperative object technique, you use the `kubectl` command to specify the CRUD operation (create, delete, update, etc.) along with the filename that contains the definition of the object. The specified file could be a JSON file or a YAML file.

```
kubectl create -f ha_ngnix_deployment.yaml
```

This command is an example of imperative object configuration where you are creating a new deployment whose specification is defined in the `ha_ngnix_deployment.yaml` file.

The advantages of using the imperative object configuration technique over the imperative command technique are follows:

*   It works well with change review processes and creates source code revisions.

*   It provides a template for creating new objects.

The disadvantage of using the imperative object configuration technique over the imperative command technique is that you cannot use it without some basic understanding of Kubernetes object schemas and structures.

#### Declarative Object Configuration

In the declarative object configuration technique, you use the `kubectl` command to mention the name of the file that needs to be executed, but you don’t define the operation that needs to be performed. The `kubectl` command automatically detects CRUD operations such as create, update, and delete, per object.

### What Is Garbage Collection in Kubernetes?

Garbage collection in Kubernetes serves the same purpose as in any other programming language: to collect unused or redundant objects or resources. Kubernetes also runs a garbage collection process to clean up Kubernetes objects and resources such as the following:

*   Terminated pods

*   Completed jobs

*   Unused containers and container images

*   Expired certificate signing requests (CSRs)

#### What Happens to Dependent Objects After You Delete an Owner Object?

In Kubernetes, there is a concept called *owner references* that refers to the owner object holding a reference to its dependent object. The reference is done using the `metadata.ownerReferences` field on the dependent objects. Owner references are used for cleaning up resources before or after the owner object is deleted. For example, when a `Deployment` object is created, its `ReplicaSet` will be the owner of all the pods. Now, if you delete this `ReplicaSet`, then Kubernetes will use owner references to delete the dependent pods.

#### What Is Cascading Deletion?

Cascading deletion enables the automatic deletion of dependent objects. There are ways to perform cascading deletion: background cascading deletion and foreground cascading deletion.

In the case of foreground cascading deletion, once a request is issued for the deletion of the owner object, it goes into a *deletion in-progress state*. After this, the controller will delete all the dependent objects, and once all dependent objects are deleted recursively, the controller will delete the owner object.

In the case of background cascading deletion, the owner object gets deleted as soon as the request is issued, and then the controller will delete all the dependent objects as part of the background process. By default, objects are always cleaned up in the background in cascading deletion mode.

#### What Are Finalizers?

Finalizers in Kubernetes play the same role as in any object-oriented programming language like Java: they give the runtime the opportunity to do some resource cleanup before the actual object marked for deletion gets deleted.

Suppose you want to make sure that some specific conditions are met before a resource gets deleted. In the object template/specification, you can add the `metadata.finalizers` field. Now, when a deletion request for such a resource is received, kube-apiserver will make sure that the conditions specified by the finalizer are met before the resource gets deleted. An example of this in Kubernetes internals is a persistent volume associated with a pod. Suppose you have associated a PV with a pod. Kubernetes must make sure that while the pod is running, the PV doesn’t get deleted. So, Kubernetes will add a finalizer to the PV to make sure that the PV gets deleted only after the pod with which it is associated gets deleted.

Whenever you add the `metadata.finalizers` field to the template/specification of any object, the following things happen:

1.  The `metadata.deletionTimestamp` field gets added to the object for specifying the time when the process to delete the object was started.

2.  The Kubernetes makes sure that the resource doesn’t get deleted until the `metadata.finalizers` field is empty.

3.  Return an HTTP 202 (Accepted) status.

## Installing Kubernetes

In this section, you will get a high-level overview of Kubernetes installation. Please keep in mind that this is not intended to be an exhaustive guide to Kubernetes installation but rather to familiarize yourself with the process.

### What Are Several Kubernetes Installation Configurations?

Kubernetes can be installed in many different configurations, such as the following:

*   All-in-one single-node installation

*   Single master and multiple workers

*   Multiple masters and multiple workers

The first configuration option is commonly used in development environments. The second configuration option is a general option that can be used in UAT environments. The third configuration option is the preferred option for production environments.

### What Are Several Options for Running a Kubernetes Cluster on Any Local Box?

There are several options to run a Kubernetes cluster on any local box, such as Minikube, kind, Minishift, etc. Among all the available options, Minikube is the most popular and easy-to-use option.

### What Is Kubeadm?

Kubeadm is a command-line tool for creating a minimally viable Kubernetes cluster with minimal configuration.

### What Is Minikube?

Minikube is a utility that allows you to run a Kubernetes cluster locally and can be deployed as a virtual machine. Minikube runs an all-in-one or multinode local Kubernetes cluster so that you can try Kubernetes in your development box.

#### What Are the Available Minikube Drivers?

The following are driver options on various OSs that are needed to deploy and run Minikube. These drivers are needed for running Minikube locally.

*   On the Linux OS
    *   Docker (preferred)

    *   KVM2 (preferred)

    *   VirtualBox

    *   Bare metal

*   On macOS
    *   Docker (preferred)

    *   Hyperkit

    *   VMware and VirtualBox

*   On the Windows OS
    *   Hyper-V (preferred)

    *   Docker (preferred)

    *   VirtualBox

#### How Can You Start a Kubernetes Cluster Using Minikube?

After installing Minikube, you can start a Kubernetes cluster using Minikube by executing the `minikube start [flags]` command. A key thing to note here is that, in the Windows box, when Minikube is started using the `minikube start` command from a normal command prompt, it might not succeed, and you might face permission issues, so it should always be started using an elevated command prompt.

If Minikube is able to successfully start a local Kubernetes cluster, then a log output similar to Figure [2-7](#606829_1_En_2_Chapter.xhtml#Fig7) will get printed. Notice in the second bolded and highlighted text that the Minikube has started Kubernetes with Docker as the container runtime.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig7_HTML.jpg)

A sample log output execution of minikube to start a local Kubernetes cluster. Here the minikube in the first line, Kubernetes with docker as the container runtime, and the final configuration of the minikube cluster on the rest of the lines are bold and highlighted.

Figure 2-7

Minikube success start logs with Docker container runtime

Once you have started Minikube, you can execute the `minikube dashboard` command, which will print the URL on which the dashboard is running. You can open that URL and access the dashboard.

#### How Can You Check the Running Status of Minikube?

If at any time you are facing issues related to the Kubernetes cluster, you should immediately check if anything is wrong with Minikube. To check the running status of Minikube, you can use the `minikube status` command. Figure [2-8](#606829_1_En_2_Chapter.xhtml#Fig8) shows the output of command execution. The important thing to note here is that the host, kubelet, and the API server should be in running status.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig8_HTML.jpg)

A sample output of the command execution. It begins with minikube status, type, host, kubelet, A P I server, kube configuration, and time to stop options below. The host, A P I server, and kubelet are in running state.

Figure 2-8

Minikube status check logs

The following are other useful Minikube commands:

| Command | Description |
| --- | --- |
| `minikube pause` | Pauses the Kubernetes instance (no impact on deployed apps) |
| `minikube unpause` | Resumes a paused Kubernetes instance |
| `minikube stop` | Halts the Kubernetes cluster |
| `minikube delete --all` | Deletes all Kubernetes clusters running in minikube |

#### What Happens When Minikube Is Not Able to Find Any Container Runtime?

When you start Minikube using the `minikube start` command, it picks the default container runtime (in other words, the default Minikube driver), and if you have Docker running on your system, it selects Docker. If Docker is not running and you have Hyper-V enabled, then it will use Hyper-V, and the last driver or container runtime option is VirtualBox.

In the event that Docker is not running and Minikube is not able to pick any container runtime or VM manager, it exits with an error, as shown in Figure [2-9](#606829_1_En_2_Chapter.xhtml#Fig9).

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig9_HTML.jpg)

An output execution displays the error. Minikube is unable to select a container runtime or V M manager and the Docker is not currently executing in this situation.

Figure 2-9

No container runtime error log

#### How Can You Use the CRI-O Container Runtime with Minikube?

To use the CRI-O container runtime, Minikube can be started with the following command:

```
minikube start --container-runtime cri-o
```

In Figure [2-10](#606829_1_En_2_Chapter.xhtml#Fig10), notice the second bolded and highlighted text; it shows that Minikube has started Kubernetes with CRI-O as the container runtime. Now compare this with the output of Figure [2-7](#606829_1_En_2_Chapter.xhtml#Fig7), where Kubernetes was started with Docker as the container runtime.

![](images/606829_1_En_2_Chapter/606829_1_En_2_Fig10_HTML.jpg)

An output execution of minikube begins at kubernetes with C R I-O as the container runtime. The starting of C R I-O runtime in the first line and the creation of kubernetes in the following line are bold and highlighted.

Figure 2-10

Minikube success start logs with CRI-O container runtime

#### What Are Some Basic Requirements for Running Minikube?

Minikube can be installed on Linux, macOS, or Windows workstations. To fully utilize all of Minikube’s features, a Type-2 hypervisor or a container runtime should be installed on the local workstation and used in conjunction with Minikube. This does not imply that we must create any VMs or containers with guest operating systems using this hypervisor, because Minikube creates all its infrastructure as long as we have a Type-2 hypervisor installed on our workstation.

From a technical perspective, you will need the following to run Minikube:

*   CPU with two or more cores

*   2GB of free RAM

*   20GB of free disk space

*   Container runtimes or virtual machine managers, such as Docker, Hyper-V, Podman, VirtualBox, or VMware Fusion/Workstation

## Summary

Google designed and developed Kubernetes as an internal project (called Borg) that was open sourced in 2015 in collaboration with the Linux Foundation. The Cloud Native Computing Foundation is a project that was created as a result of a collaboration between Google and the Linux Foundation, and it currently manages the open-source version of Kubernetes.

A typical Kubernetes cluster consists of three main components: the master node (or control plane), the worker node, and the cloud API provider. The master node is responsible for all scheduling and control decisions related to the cluster, while the worker node is responsible for running the application. Every master node has four main components: kube-apiserver, kube-scheduler, kube-controller-manager, and etcd. Every worker node has three main components: kubelet, kube-proxy, and the container runtime.

Almost every entity in Kubernetes is an object, and you can create, update, or delete these Kubernetes objects using the Kubernetes API. Almost every Kubernetes object has the following four top-level fields: `apiVersion`, `kind`, `metadata`, and `spec`. There are three primary techniques for managing objects in Kubernetes: imperative commands, imperative object configuration, and declarative object configuration.

Now that you understand the overall architecture and components of Kubernetes, in the next chapter we will explore two objects that are essential to any Kubernetes cluster: the container and the pod.

# 3. Fundamental Objects in Kubernetes Clusters

After getting to know the Kubernetes architecture and object management in the previous chapter, in this chapter you will learn everything you need to know about containers and pods.

We will start our discussion with containers, including what a container is and what a container image is. We will go through several important questions such as can containers heal by themselves, and can containers hold any application state? We will explore container life-cycle hooks and how we can use them to perform some important actions after a container starts and before a container stops. Next, we will discuss two important categories of containers: init containers and ephemeral containers. Finally, we will close our discussion of containers after going through multicontainer pod patterns.

A pod runs one or more containers, so after a solid understanding of containers, we will start our discussion on pods. We will go through several important questions such as can pods heal by themselves? How many containers can a pod run? We will also go through several life-cycle phases of a pod and the associated pod conditions and pod statuses.

Next, we will continue our discussion of networking in pods. Because having a thorough understanding of networking is critical, in this chapter you will look at networking from a pod perspective (Chapter [6](#606829_1_En_6_Chapter.xhtml) will cover networking in great detail). In this chapter, we will also discuss what node selection, affinity, and anti-affinity are, and how we can make sure that a certain pod gets created on a certain node.

These are two important points to remember for the rest of the book:

*   YAML files are sensitive to whitespace and indentation, and tabs are not accepted for indentation. We have taken care of this in our code snippets, but there is always the possibility of a typo when you copy-paste the code, so if you run into any issues, please double-check your code for proper whitespace and indentation.

*   Wherever a command has a Kubernetes-generated name, replace it with the object name generated on your side because these are system specific and will be different from mine. For example, if a command is specified as `kubectl logs pod/ha-nginx-job-parallel-25qtn`, then you need to replace `ha-nginx-job-parallel-25qtn` with the object name generated on your side. This is not required if the object name is explicitly specified in the specification/template file.

With those expectations in mind, let’s begin!

## Containers

In this section, we will go through several concepts related to containers. A container is where the application runs, so it is important to understand how we can control and manage containers.

### What Is a Container and a Container Image?

Simply put, a *container image* is a box containing everything you need to run an application, which means that a container image will have application code, all the dependent application and system libraries, and a runtime. For example, a container image of a simple Java program will have Java code, all the dependent libraries, and the JVM.

Simply put, when you run a container image on a container runtime, a container gets created. A container runs on top of a container runtime, and the container runtime decouples applications from the underlying host infrastructure, much like the JVM makes Java platform independent. Because containers package your application and depend only on the container runtime, you can run your application on any platform (cloud, desktop, on-premises), on any OS (Linux, Windows), and in any language (Java, Python, Node). This decoupling of application from the underlying infrastructure greatly improves application portability.

### Are Containers Immutable and Stateless?

Yes, containers are immutable. This means that once a container has started running and you want any code changes, nothing can be done on that container. You will need to re-create the container image and then create another container from that image.

Yes, containers are stateless. This means when the container is destroyed, all the application data/state stored in the container is lost. If you need to persist the application data/state, consider using Kubernetes volumes.

### Can Containers Self-Heal?

Yes, a container can self-heal, which means that if a container within a pod crashes, the pod will try to restart that container. But whether the pod will try to restart that container will depend on the `spec.restartPolicy` field of the pod specification.

### Which Kubernetes Component Creates Containers Within a Pod?

kubelet is responsible for creating pods and containers, and to create containers within the pod, kubelet will use a container runtime.

### Do We Always Need to Pull the Container Image?

This will depend upon the project requirements, but from a technical perspective, it is possible to specify not to pull the container image each time the container gets created.

The `imagePullPolicy` field of `PodSpec` controls whether to pull the image. There are three possible values for this field.

*   `IfNotPresent`: This policy value means that if the image is not present on the system, then pull it from the image registry.

*   `Always`: This policy value means that irrespective of whether the image is present on the system, pull it from the image registry.

*   `Never`: This policy value means that the image should not be pulled from the image registry. Now, if the image is present on the system, then that will be used. Otherwise, the container will fail to launch.

### How Do I Create a Pod with a Single Container?

Listing [3-1](#606829_1_En_3_Chapter.xhtml#PC1) shows a pod object with a single container.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod
labels:
app: ha-nginx-p
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 3-1
A Simple Pod Object
```

The following is a detailed description of each field:

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Pod` in this case.

*   The `metadata.name` field is used to specify the name of the pod, which is `ha-nginx-pod` in this case.

*   The `metadata.labels` field is used to specify labels. In this case, we have associated a label with a key-value pair named `app=ha-nginx-p`.

*   The `spec.containers` field is used to specify the list of containers for this pod. You can nest multiple `spec.containers.name` elements to create multiple containers. In this case, only one container is defined. Listing [3-4](#606829_1_En_3_Chapter.xhtml#PC4) is an example of a pod with multiple containers.

*   The `spec.containers.name` field is used to specify the name of the container, which is `ha-nginx-c-1` in this case.

*   The `spec.containers.image` field is used to specify the image name of the container. kubelet will try to download this same image from the image registry.

*   The `spec.containers.ports.containerPort` field is used to specify the port on which each container within a pod listens for traffic.

You can put the template/specification code shown in Listing [3-1](#606829_1_En_3_Chapter.xhtml#PC1) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can execute the `kubectl get pod ha-nginx-pod` command and check that the pod is running, as shown in Figure [3-1](#606829_1_En_3_Chapter.xhtml#Fig1).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig1_HTML.jpg)

An execution log to execute a run a pod. The highlighted text in the first and the last line read tilde, forward slash, chapter 3, forward slash, and t m p.

Figure 3-1

Execution logs depicting a running pod

Using the following commands, you can also try to select the pod based on the label we have associated with it or show all labels associated with a pod, as shown in Figure [3-2](#606829_1_En_3_Chapter.xhtml#Fig2).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig2_HTML.jpg)

An execution log to display the name, ready, status, restarts, age, and labels. The highlighted text in four lines read tilde, forward slash, chapter 3, forward slash, and t m p.

Figure 3-2

Command execution logs

*   `kubectl get pods`

*   `kubectl get pod -l app=ha-nginx-p`

*   `kubectl get pods --show-labels`

### What Are Container Life-Cycle Hooks?

There are two container life-cycle hooks: `PostStart` and `PreStop`.

#### PostStart

A `PostStart` hook gets executed soon after a container is created. Suppose you want to execute something as soon as the container is created; then you can specify that command using the `spec.containers.lifecycle.postStart` field of the pod template/specification.

If the `PostStart` hook fails, then the `FailedPostStartHook` event is generated. Listing [3-2](#606829_1_En_3_Chapter.xhtml#PC2) shows a `Pod` object with `postStart` and `preStop` hooks configured for the container.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod-hooks
labels:
app: ha-nginx-p-h
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
lifecycle:
postStart:
exec:
command: ["/bin/sh", "-c", "echo postStart is executing> /tmp/message"]
preStop:
exec:
command: ["/bin/sh", "-c", "echo preStop is executing> /tmp/message"]
Listing 3-2
A Pod Object with postStart and preStop Hooks Configured for the Container
```

You can put the template/specification code shown in Listing [3-2](#606829_1_En_3_Chapter.xhtml#PC2) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, using the following commands, you can log in to your container and see whether the `postStart` hook was executed successfully, as shown in Figure [3-3](#606829_1_En_3_Chapter.xhtml#Fig3). Please note that the `kubectl exec` command is used to execute commands within the container.

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig3_HTML.jpg)

An execution log to display the name, ready, status, restarts, and age. It also indicates the execution of post-start. The highlighted text in three lines read tilde, forward slash, and chapter 3.

Figure 3-3

Execution logs depicting the trigger of hooks

*   `kubectl get pods`

*   `kubectl get pod ha-nginx-pod-hooks`

*   `kubectl exec -it ha-nginx-pod-hooks -- /bin/bash`

#### PreStop

Before the container termination (which can happen due to either some external API request or liveness probe failure), any configured `PreStop` hook will get called. Suppose you want to execute something before the container gets terminated; then you can specify that command using the `spec.containers.lifecycle.preStop` field of the pod template/specification.

If the `PreStop` hook fails, then the `FailedPreStopHook` event is generated.

### What Are the Possible Container Life-Cycle States?

A container can have three life-cycle states.

*   The waiting state

*   The running state

*   The terminated state

Initially, the container will be in a `waiting` state, then a `running` state, and then a `terminated` state.

#### Waiting

This is the very first state of any container, and if a container is in this state, then it means the container runtime is still performing some steps that are needed to create the container. Let’s say the container runtime is pulling the image; this means the state of such a container will be shown as `waiting`.

#### Running

If a container is in this state, then it means the waiting state of the container is over, and now the container is running just fine. Any `postStart` hook, if specified, is successfully completed.

#### Terminated

If a container is in this state, then it means the running state of the container is over, and then the container either completed successfully or failed because of some issues.

### What Are Init Containers?

The init container is just another flavor of the normal container, with the difference that they always get terminated successfully at some point. The init containers always run before the normal containers.

A pod can have one or more normal containers as well as one or more init containers. If you have specified more than one init container, they will be executed sequentially.

#### How to Mark a Container as an init Container?

In the pod template/specification, you can add an init container by specifying the `spec.initContainers` field.

#### How Are init Containers Different from Normal Containers?

As mentioned earlier, the normal container can keep running, while the init containers get terminated successfully at some point. And once all init containers are terminated, normal containers are started.

You will use normal containers to host your application, while you will use init containers to run tasks before your application starts (or before any normal container starts).

#### Create a Pod with an init Container

Listing [3-3](#606829_1_En_3_Chapter.xhtml#PC3) shows a pod object with one normal container and one init container.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod-init
labels:
app: ha-nginx-p-i
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
initContainers:
- name: ha-init-c-1
image: busybox:1.28
command: ['sh', '-c', 'echo ha-init-c-1 initContainers is running!']
Listing 3-3
A Pod with an init Container
```

The following is a detailed description of each field:

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Pod` in this case.

*   The `spec.containers` field is used to specify normal containers.

*   The `spec.initContainers` field is used to specify init containers.

You can put the template/specification code shown in Listing [3-3](#606829_1_En_3_Chapter.xhtml#PC3) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can execute the following command to verify that the init container was started, as shown in Figure [3-4](#606829_1_En_3_Chapter.xhtml#Fig4):

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig4_HTML.jpg)

An execution log indicates the container is running. The highlighted text in two lines read tilde, forward slash, and chapter 3.

Figure 3-4

Execution logs depicting the start of the init container

*   `kubectl logs ha-nginx-pod-init -c ha-init-c-1`

Additionally, the following command can be used to verify that the init container was created before the normal container. In Figure [3-5](#606829_1_En_3_Chapter.xhtml#Fig5), you can see that the `ha-init-c-1` container (which is the init container) was created before the `ha-nginx-c-1` container (which is the normal container).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig5_HTML.jpg)

An execution log titled events indicates the creation and starting of the containers. The column headers are type, reason, age, from, and message.

Figure 3-5

Execution logs depicting the start of the init container before the normal container

*   `kubectl describe pod ha-nginx-pod-init`

### Explain Ephemeral Containers

Ephemeral containers are special containers that can be added to a running pod.

But before you start thinking that, you can create an ephemeral container to add another application to a running pod. Note that ephemeral containers are not appropriate for running applications for two reasons.

*   They are not restarted automatically.

*   There is no guarantee that all the needed resources will be allocated for them and that they will get executed.

#### Specify Uses for Ephemeral Containers

There are many uses for ephemeral containers; for example, you can add them to a pod for performing some admin tasks such as debugging, auditing, etc.

In real time, you may run into situations where you need to check what’s going on inside a container or pod so that you can better understand the root cause of an issue. In such scenarios, ephemeral containers can come in handy because they can be added to the pod at runtime for debugging.

#### Can Ephemeral Containers Have Their Own Resource Allocation Limits?

No, ephemeral containers cannot have their own resource allocation limits. They run within the pod’s existing resource limits and share container namespaces.

### What Are Different Multicontainer Pod Patterns?

There are three primary multicontainer pod patterns: Sidecar, Adapter, and Ambassador.

#### What Are Sidecar Containers, and Why Would You Need a Sidecar Container?

Sidecar containers run alongside the main container and allow you to extend the functionality of the main container without modifying its codebase. Furthermore, the sidecar container application can be written in a different language than the main container application, providing greater flexibility.

The two containers (the main container and the sidecar container) share resources such as pod network interfaces, pod storage, etc. Because storage volumes can be shared between them, data from sidecar containers can be accessed by the main containers.

#### What Is an Adapter Container?

Adapter containers serve the same purpose as the adapter design pattern. They are basically used to transform the output of the main container. They can be used to inspect the contents of application files, maybe do some kind of update, and then write the updates back to the files.

#### What Is an Ambassador Container?

Ambassador containers are used to proxy connections from the application containers to other services. An ambassador container creates a virtual link between a service consumer and a service.

For example, rather than directly calling an external service from your application, an ambassador container can sit between your application and the external service so that your application will call the ambassador container and the ambassador container will call the external service. The advantage here is that if you need to change the external service, no code changes will be needed in your application. This improves portability.

## Pods

In this section, we will go through several questions and concepts related to pods. A pod is the most fundamental unit in any Kubernetes cluster, so it becomes important to understand how we can control and manage pods.

### What Is a Pod?

In Kubernetes, pods are the smallest and most fundamental deployable unit. Within a pod, you can find one or more containers, and all containers will share the network and storage associated with the pod.

Note

Pods are not processes. Rather, consider pods to be an environment or an enclosure within which many containers can run.

### Can a Pod Have More Than One Container Running Inside It?

Yes, many containers can run within the same pod. Within a pod, you can run one or more normal containers, one or more init containers, and one or more ephemeral containers.

### Is It Recommended to Have More Than One Container in a Pod?

There is no specific guideline that dictates this. However, since from a technical perspective this is possible, you may choose to have more than one container inside a pod. You may choose to have more than one container in a pod when you want to stitch two separate services together to improve their performance. For example, you can have two containers in the same pod: one for updating the data in a file and the other for reading that data from the file.

If you put only one container in a pod, then that is known as the *one-container-per-pod* model. It is rather a common practice to have only one container in one pod.

If you want to use two containers in the same pod, you can specify multiple values for the `spec.containers` field, as shown in Listing [3-4](#606829_1_En_3_Chapter.xhtml#PC4).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-two-container-pod
labels:
app: ha-nginx-p
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 8080
- name: ha-nginx-c-2
image: quay.io/fluentd_elasticsearch/fluentd:v4.0.0
Listing 3-4
A Pod with Two Containers
```

You can put the template/specification code shown in Listing [3-4](#606829_1_En_3_Chapter.xhtml#PC4) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can execute the following commands to verify that two containers were created, as shown in Figure [3-6](#606829_1_En_3_Chapter.xhtml#Fig6):

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig6_HTML.jpg)

An execution log to display a list of containers with name, ready, status, restarts, and age. The highlighted text in three lines read tilde, forward slash, and chapter 3.

Figure 3-6

Execution logs depicting two containers in the same pod

*   `kubectl get pods`

*   `kubectl get pods -o custom-columns="List of containers":.spec.containers[*].name`

### Can You Add a New Container After the Pod Has Been Created?

No, adding a new container to a running pod is not possible. Pods are meant to be replaced and disposed of. A new container cannot be added to the running pod; instead, a new pod is created with the required number and type of containers.

The only exception to this is ephemeral containers, which can be added to a running pod for administrative actions or debugging.

### Can Pods Self-Heal?

No, pods are not meant to self-heal by themselves. The important point to understand is that while pods are not meant to self-heal by themselves, there are mechanisms that facilitate automatic pod creation in the event of pod failure.

Note

`ReplicaSet` allows the automatic deletion and creation of pods.

### Do Containers Inside a Pod Share Resources like IP Addresses?

Yes. All containers within a pod share the pod’s resources, such as the network and storage, so all containers within a pod will have the same IP address.

### Within a Pod, Can Containers Have the Same Names?

No. Within a pod, containers cannot have the same names. If you try to create two containers with the same name, you will get an error.

### What Is the Threshold for the Number of Pods You Can Create on a Node?

This is something that depends on the Kubernetes version. For Kubernetes v1.27, you should not have more than 110 pods per node.

### What Are the Different Pod Life-Cycle Phases?

The pod phases provide an overview of what is currently happening in the pod’s life cycle. Please note that the pod phase is only indicative and not an exact picture.

In a happy scenario, the first pod will be in a `Pending` state, then a `Running` state, and then a `Succeeded` state. In exceptional cases, it can go into either a `Failed` or `Unknown` state. Figure [3-7](#606829_1_En_3_Chapter.xhtml#Fig7) shows several pod life-cycle phases.

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig7_HTML.jpg)

A horizontal flow diagram indicates pending, running, succeeded, failed, and unknown. Pending indicates that the pod is accepted, but not all containers running. Running, pod bound to a node, all containers running. Succeeded, all containers terminated successfully. Failed, at least one container failed.

Figure 3-7

Pod life-cycle phases

You can check the pod status by applying the `kubectl get` `pods` command, as shown in Figure [3-8](#606829_1_En_3_Chapter.xhtml#Fig8).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig8_HTML.jpg)

An execution log displays the status of four pods with name, ready, status, restarts, and age.

Figure 3-8

Execution logs depicting pod statuses

Another way to check the pod status is by applying the `kubectl describe pod <<<<<NAME_OF_THE_POD>>>>>` command, as shown in Figure [3-9](#606829_1_En_3_Chapter.xhtml#Fig9).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig9_HTML.jpg)

An execution log depicts the name, namespace, priority, service account, node, start time, labels, annotations, status, sec comp profiler, and I P.

Figure 3-9

Execution logs depicting pod status

#### Pending

This phase indicates that all the specifications and constraints specified by the pod template are met and the pod is accepted, but not all containers are created and made to run.

Note

A pod security policy can prevent a pod from being accepted.

#### Running

This phase indicates that the pod and its containers are scheduled on some node and that one or more containers are running or restarting.

#### Succeeded

This phase indicates that all pod containers have been completed successfully and will not be restarted.

#### Failed

This phase indicates that among all the containers in the pod, one or more have failed.

#### Unknown

This phase indicates that, currently, the pod state can’t be established because the node on which the pod is running is probably not reachable.

### Pod Status vs. Pod Phase Status

When you execute the `kubectl get pod <<<<<POD_NAME>>>>>` command, you get the pod’s status. When you execute the `kubectl describe pod <<<<<POD_NAME>>>>>` command, you get the pod phase’s status.

Since the pod status and pod phase status are different, it is possible that when you execute the `kubectl get pod <<<<<POD_NAME>>>>>` command, you see the status as `ERROR`, but when you execute the `kubectl describe pod <<<<<POD_NAME>>>>>` command, you see the status as `RUNNING`. The pod phase status `RUNNING` indicates that one or more pod containers are still either running or restarting, while the pod status `ERROR` indicates that the pod is not in a healthy state.

### What Are the Different Pod Conditions?

The `PodConditions` field of the pod object specifies the pod condition, and there are four possible values.

*   `PodScheduled`: This value indicates that the pod was successfully created on some node.

*   `ContainersReady`: This value indicates that all pod containers are up.

*   `Initialized`: This value indicates that all init containers have terminated successfully.

*   `Ready`: This value indicates that the pod can now handle incoming requests.

You can check the pod condition by applying the `kubectl describe pod <<<<<NAME_OF_THE_POD>>>>>` command. If the pod is running successfully and serving incoming requests, it has passed all these conditions, as shown in Figure [3-10](#606829_1_En_3_Chapter.xhtml#Fig10).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig10_HTML.jpg)

An execution log indicates the conditions, volumes, Q o S class, and node selectors. The conditions are type, initialized, ready, containers ready, and pod scheduled. The volumes include the type, token expiration seconds, configuration map name, configuration map optional, and downward A P I.

Figure 3-10

Execution logs depicting the statuses of pod conditions

### How Do You Control Container Restarts Within a Pod?

The `spec.restartPolicy` field of the pod specification can be used to control the restarting of containers in a pod. There are three possible values for this field.

#### Always

A container restart policy of `Always` means the pod will always restart the container even if the container terminates with 0 as the exit code (i.e., successfully completed). This is also the default value.

##### OnFailure

A container restart policy of `OnFailure` means the pod would try to restart the container only if the container was terminated with some nonexit code (which would indicate that there was a failure).

#### Never

A container restart policy of `Never` means the pod will never try to restart the container.

### How to List Pods from All Namespaces?

You can list all pods from all namespaces using the `kubectl get pod --all-namespaces` command.

### What Is Pod Networking?

On a node, every pod gets a unique IP address. Within a pod, all containers share the pod resources; therefore, all containers share the same IP address. And since the IP address is shared, all containers can interface with each other via `localhost`. But this also means that two containers within the same pod cannot use the same port number.

If two containers that are not in the same pod want to communicate with each other, they can use the usual networking process to do so.

#### Within the Same Pod, How Can Containers Interface with Each Other?

Within the same pod, containers can interface with each other via `localhost`.

### Within the Same Pod, Can Containers Share the Pod’s Storage Volume?

Yes, within the same pod, all containers can share the pod storage volumes. Therefore, they can also share data with each other. You can also use persistent storage so that data gets persisted even after the container is terminated.

### How Are Pods Created or Managed?

Pods can be created on a stand-alone basis, but in that case, they will not get re-created automatically in the event of a pod failure. For automatic pod management (automatic deletion and creation), you can use Kubernetes workload resources such as the following:

*   `Deployment` and `ReplicaSet`

*   `StatefulSet`

*   `DaemonSet`

*   `Job` and `CronJob`

In a production environment, you will almost never create a pod to run a service. Instead, you will create a workload resource like `Deployment`, `StatefulSet`, or `DaemonSet` to run the service.

### What Are Static Pods?

Static pods are pods that are internal to Kubernetes; that’s why applications do not use static pods. They are used by Kubernetes to bootstrap services internal to the Kubernetes. Static pods can also be used to bootstrap the master node.

Static pods are scheduled on a worker node, and the kubelet component of that worker node will continuously monitor them. If they fail, kubelet will restart them.

#### How Are Static Pods Different from Normal Pods?

Unlike normal pods, static pods are not controlled by the master node. Static pods are controlled by the kubelet of the worker node.

Unlike normal pods, static pods do not support ephemeral containers.

### What Happens to Pods When a Node Dies, and Can the Same Pod Get Rescheduled to Another Node?

When a worker node dies for any reason, all pods running on that worker node will get deleted after a timeout period. The master node’s kube-controller-manager cleans up deleted pod instances.

In the event of a node failure, Kubernetes can schedule all pods currently running on that node to run on another node. But the important thing to note here is that it is not the same pod; it would be a different pod. You can verify this by checking the UIDs of the old and new pods.

### What Happens to Terminated Pods?

The pod garbage collector (PodGC), a controller in the master node, cleans up the terminated pods when the number of terminated pods exceeds the configured threshold.

The `terminated-pod-gc-threshold` field specifies the maximum number of terminated pods that can be present on the worker node before the GC process starts cleaning them. The GC of terminated pods can be disabled by specifying a value of 0.

### Can the Pod Be Forcefully Deleted?

Yes, you can force delete the pods by applying the `kubectl delete --force` command. By “deleting the pod,” it means the entry of the pod object in the Kubernetes cluster will get deleted.

Within 30 seconds, all deletions are considered to be gracefully done, and this is the default mechanism. This default value can be overridden using the `--grace-period=<seconds>` option.

### What Are Affinity and Anti-affinity in Kubernetes?

Affinity enables you to define conditions for node selection. Anti-affinity enables you to define conditions for node rejection. The affinity could be either a node affinity or a pod affinity.

#### Node Affinity

The node affinity allows you to define constraints/conditions for node selection based on the labels associated with the node.

Node affinity is classified into two types.

*   `requiredDuringSchedulingIgnoredDuringExecution`: This is like a hard constraint. If a matching node is not found, then the pod will not be scheduled.

*   `preferredDuringSchedulingIgnoredDuringExecution`: This is like a soft constraint. Kubernetes will try to find a matching node, but even if one cannot be found, the pod will still be scheduled.

In both the previous types, `IgnoredDuringExecution` means that if the node label is removed after the pod is scheduled, the node will not delete the pod, and the pod will continue to run.

While specifying the constraint, you can use the following operator to expand or narrow the selection:

*   `NotIn` and `In`

*   `DoesNotExist` and `Exists`

*   `Lt` and `Gt`

Please note that by using `NotIn` and `DoesNotExist`, you specify the node anti-affinity.

The node affinity can be specified using the `.spec.affinity.nodeAffinity` field, and the node ant-affinity can be specified using the `.spec.affinity.nodeAntiAffinity` field in your pod spec. Listing [3-5](#606829_1_En_3_Chapter.xhtml#PC5) shows a pod object with node affinity specifications.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-node-affinity-pod
labels:
topology.kubernetes.io/region: us-central1
spec:
affinity:
nodeAffinity:
requiredDuringSchedulingIgnoredDuringExecution:
nodeSelectorTerms:
- matchExpressions:
- key: topology.kubernetes.io/region
operator: In
values:
- us-central1
- us-central1-b
containers:
- name: ha-node-affinity-c-1
image: registry.k8s.io/pause:1.0
Listing 3-5
A Pod with the Specification for Node Affinity
```

You can put the template/specification code shown in Listing [3-5](#606829_1_En_3_Chapter.xhtml#PC5) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, the pod will be created on a node that has the key-value pair of `topology.kubernetes.io/region= us-central1` or `topology.kubernetes.io/region= us-central1-b`. Please note that you need to make sure that a node exists with such a key-value pair.

You can execute the following commands to check that the desired label is associated with a node and that your pod (having a node affinity specification) gets created on such a node, as shown in Figure [3-11](#606829_1_En_3_Chapter.xhtml#Fig11).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig11_HTML.jpg)

An execution log highlights the pod name and node name. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 3.

Figure 3-11

Command execution logs

*   `kubectl get node <<<<<NODE_NAME>>>>> --show-labels | grep topology.kubernetes.io/region=us-central1`

*   `kubectl get pod -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName'`

#### Inter-Pod Affinity and Anti-affinity

Inter-pod affinity and anti-affinity provides a way to specify constraints for node selection based on pod labels.

It is important to note the difference between inter-pod affinity and node affinity: node affinity provides a way to specify constraints based on “node labels,” while inter-pod affinity provides a way to achieve the same thing but using “pod labels.”

Like node affinity, inter-pod affinity can also be classified into two types.

*   `requiredDuringSchedulingIgnoredDuringExecution`: This is like a hard constraint. If a node with matching pod labels is not found, then the pod will not be scheduled.

*   `preferredDuringSchedulingIgnoredDuringExecution`: This is like a soft constraint. Kubernetes will try to find a node with a matching pod label, but even if one cannot be found, the pod will still be scheduled.

While specifying the constraint, you can use the following operator to expand or narrow the selection:

*   `NotIn` and `In`

*   `DoesNotExist` and `Exists`

*   `Lt` and `Gt`

Please note that by using `NotIn` and `DoesNotExist`, you specify the node anti-affinity.

Please note that inter-pod affinity and anti-affinity are memory- and CPU-intensive operations. Therefore, you should avoid using them too much because they can negatively impact your Kubernetes cluster performance.

Note

For the sake of simplicity, inter-pod affinity is also be referred as *pod affinity*.

The pod affinity can be specified using the `.spec.affinity.podAffinity` field, and pod anti-affinity can be specified using the `.spec.affinity.podAntiAffinity` field in your pod spec. Listing [3-6](#606829_1_En_3_Chapter.xhtml#PC6) is a pod object with pod affinity specifications.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-pod-affinity-pod
spec:
affinity:
podAffinity:
requiredDuringSchedulingIgnoredDuringExecution:
- labelSelector:
matchExpressions:
- key: topology.kubernetes.io/region
operator: In
values:
- us-central1
- us-central1-b
topologyKey: topology.kubernetes.io/zone
containers:
- name: ha-pod-affinity-c-1
image: registry.k8s.io/pause:2.0
Listing 3-6
A Pod with the Specification for Pod Affinity
```

You can put the template/specification code shown in Listing [3-6](#606829_1_En_3_Chapter.xhtml#PC6) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, the pod will be created on a node that has one or more pods with the key-value pair as either `topology.kubernetes.io/region= us-central1` or `topology.kubernetes.io/region= us-central1-b`. Please note that you need to make sure that a pod exists with such a key-value pair.

You can execute the following command to check that there is a pod with the desired label and that the new affinity pod gets created, as shown in Figure [3-12](#606829_1_En_3_Chapter.xhtml#Fig12).

![](images/606829_1_En_3_Chapter/606829_1_En_3_Fig12_HTML.jpg)

An execution log indicates the name, ready, status, restarts, age, and labels. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 3.

Figure 3-12

Execution logs depicting pod affinity and node affinity pods

*   `kubectl get pod ha-node-affinity-pod --show-labels`

*   `kubectl get pods`

### What Happens When More Than One Node Selection Term Is Specified with Node Affinity?

Suppose more than one selection term is specified in the `nodeSelectorTerms` field of the `nodeAffinity` spec; then the scheduling will be based on which node matches at least one of the node selection terms. Basically, node selection terms are OR’ed.

### What Happens When More Than One Match Expression Is Specified with Node Affinity?

Suppose more than one expression is specified in the `matchExpressions` field of `nodeSelectorTerms` of the `nodeAffinity` spec; then the scheduling will be based on which node matches all the expressions. Basically, match expressions are OR’ed.

### How Will You Make Sure That a Certain Pod Gets Created on a Certain Node?

There could be scenarios where you want a specific pod to be scheduled on a specific node. Say you have a requirement that a pod gets created only on a worker node that has some sort of storage device attached to it. Or you have a requirement to make sure that pods that communicate a lot with each other are created on the same node.

For such scenarios, there are three key approaches of implementing this:

*   Use the `nodeName` field of PodSpec

*   Use the `nodeSelector` field of PodSpec

*   Use affinity and anti-affinity

#### nodeName Field of PodSpec

This is the easiest approach, in which the `nodeName` field of `PodSpec` can be used to directly define the name of the node on which you want to create the pod. The pod shown in Listing [3-7](#606829_1_En_3_Chapter.xhtml#PC7) will be created on a node whose name is `foo-node`.

The biggest disadvantage of this approach is that you are hard-coding the node name in the pod specs, and hard-coding is always bad. Listing [3-7](#606829_1_En_3_Chapter.xhtml#PC7) is a pod object with the `nodeName` specification.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nodename-pod
spec:
nodeName: ha-cluster-1-pool-1-8e091408c-2drw
containers:
- name: ha-nodename-c-1
image: nginx:1.10.1
Listing 3-7
A Pod with the Specification for nodeName
```

You can put the template/specification code shown in Listing [3-7](#606829_1_En_3_Chapter.xhtml#PC7) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, the pod will be created on a node with the name `ha-cluster-1-pool-1-8e091408c-2drw`. Please note that the node name you will put in the template/specification file will be different.

You can execute the following commands to check that a node with such a name exists and that a pod gets created on it.

*   `kubectl get nodes`

*   `kubectl get pods`

*   `kubectl get pod ha-nodename-pod`

#### nodeSelector Field of the PodSpec

Using the `nodeSelector` field of the `PodSpec` is the second approach to implementing node selection constraints. Using it, you can specify the desired key-value pairs on the pod object, and then that pod will get created only on a node that has such a key-value pair. Listing [3-8](#606829_1_En_3_Chapter.xhtml#PC8) is a pod object with the `nodeSelector` specification.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nodeselector-pod
spec:
containers:
- name: ha-nodeselector-c-1
image: nginx:1.10.1
nodeSelector:
topology.kubernetes.io/region: us-central1
Listing 3-8
A Pod with the nodeSelector Specification
```

You can put the template/specification code shown in Listing [3-8](#606829_1_En_3_Chapter.xhtml#PC8) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, the pod will get created on a node with the key-value pair `topology.kubernetes.io/region= us-central1`. Please note that you need to make sure that a node exists with such a key-value pair.

You can execute the following commands to check that a node with such a key-value pair exists and that a pod gets created on it:

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-nodeselector-pod`

*   `kubectl get node <<<<<NODE_NAME>>>>> --show-labels | grep topology.kubernetes.io/region=us-central1`

Note

In the event that the label is removed from the node after the pod has been scheduled, the pod will not be removed and will continue to run on the node.

### How Will You Make Sure That Your Pod Gets Scheduled Only on a Node That Is Already Running a Certain Pod?

Inter-pod affinity can be used to fulfil this requirement. Recall that inter-pod affinity and anti-affinity are used to constrain node selection based on pod labels.

### How Will You Ensure That Two Pods Get Scheduled on the Same Node?

Consider this scenario: there is a seven-node cluster, and you want to run a front-end application and its back-end service. Because maximum performance can be obtained when latency between the front-end and back-end services is lowest, you would want to make sure that each set of front-end and back-end service pods gets scheduled on the same node. To achieve this, you can use pod affinity and pod anti-affinity.

Let’s demonstrate this with an example. First, let’s create the back-end service deployment specs, and for that, what we need is to make sure that no two back-end pods get scheduled on the same node, so we will use pod anti-affinity for this. In the back-end service deployment specification shown in Listing [3-9](#606829_1_En_3_Chapter.xhtml#PC9), we are giving the `serv=backend` label to the pods, and then using pod anti-affinity, we are saying that the pod should not get scheduled on a node that is already running a pod with the label `serv=backend`. Listing [3-9](#606829_1_En_3_Chapter.xhtml#PC9) is the pod object with the back-end service specification.

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: ha-backend-service-pod
spec:
selector:
matchLabels:
serv: backend
replicas: 2
template:
metadata:
labels:
serv: backend
spec:
affinity:
podAntiAffinity:
requiredDuringSchedulingIgnoredDuringExecution:
- labelSelector:
matchExpressions:
- key: serv
operator: In
values:
- backend
topologyKey: "kubernetes.io/hostname"
containers:
- name: ha-backend-c-1
image: nginx:1.10.1
Listing 3-9
A Pod with the Back-End Service Specification
```

You can put the template/specification code shown in Listing [3-9](#606829_1_En_3_Chapter.xhtml#PC9) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can execute the following commands to check that both pods were created and they were created on different nodes:

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-backend-service-pod`

*   `kubectl get nodes`

Now, we will create the front-end service deployment specs, and for that, we need two things. First, much like back-end services, we need to make sure that no two front-end service pods get created on the same node. Second, the front-end service pod should be created on a node that is running a back-end service pod. To achieve this, we are doing the following things in the front-end service deployment specification shown in Listing [3-10](#606829_1_En_3_Chapter.xhtml#PC10):

1.  We are giving the `serv=frontend` label to the pods, and then using pod anti-affinity, we are saying that the pod should not get scheduled on a node that is already running a pod with the label `serv=frontend`.

2.  Using pod affinity, we are saying that the front-end service pods should get scheduled on a node that is already running a pod with the label `serv=backend`.

    ```
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: ha-frontend-service-pod
    spec:
    selector:
    matchLabels:
    serv: frontend
    replicas: 2
    template:
    metadata:
    labels:
    serv: frontend
    spec:
    affinity:
    podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
    matchExpressions:
    - key: serv
    operator: In
    values:
    - frontend
    topologyKey: "kubernetes.io/hostname"
    podAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
    matchExpressions:
    - key: serv
    operator: In
    values:
    - backend
    topologyKey: "kubernetes.io/hostname"
    containers:
    - name: ha-frontend-c-1
    image: nginx:1.10.1
    Listing 3-10
    A Pod with the Front-End Service Specification
    ```

You can put the template/specification code shown in Listing [3-10](#606829_1_En_3_Chapter.xhtml#PC10) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can execute the following commands to check that both the pods got created, that they got created on different nodes, and that they got created on a node that was running a “back-end” pod.

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-`

*   `kubectl g``et nodes`

### How Can You Control Pod Security?

You can control pod security by creating a pod security policy. Pod security can be used to specify the constraints that must be fulfilled before a pod can be accepted into the Kubernetes cluster. The pod security settings work at the cluster level.

A pod security policy is needed because container images can come from different sources that can or cannot be trusted. So, using the pod security policy, you can control things such as which container image registry can be trusted and which cannot.

To apply a pod security policy at the namespace level, you can create a `ClusterRoleBinding` or `RoleBinding` object and apply the pod security policy at the namespace level.

### What Is the Runtime Class?

The `RuntimeClass` is a Kubernetes resource that lets you choose the container runtime configuration. By using `RuntimeClass`, you can do the following:

*   Use different container runtimes with different pods.

*   Use the same container runtimes with all the pods but with different container runtime settings.

For example, say you are running on container runtime A by default, but you think that some of your workload (but not all) can benefit from another container runtime that offers a higher level of security and hardware optimization. In this case, you can create and use a `RuntimeClass` to run those workloads on a different container runtime.

```
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
name: ha-runtimeclass
handler: ha-configuration
Listing 3-11
A Sample RuntimeClass Specification
```

In Listing [3-11](#606829_1_En_3_Chapter.xhtml#PC11), `ha-configuration` refers to the corresponding CRI configuration, and `ha-``runtimeclass` is the name of this `RuntimeClass` object. You need to refer the same name in the `spec.runtimeClassName` field of pod specification, as shown in Listing [3-12](#606829_1_En_3_Chapter.xhtml#PC12). Please note that Listing [3-12](#606829_1_En_3_Chapter.xhtml#PC12) is not a complete pod object; it is only meant to depict the use of the `spec.runtimeClassName` field in the pod object.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-runtimeclass-pod
spec:
runtimeClassName: ha-runtimeclass
# ...
Listing 3-12
A Pod Object Explicitly Specifying a Runtime Class
```

## Summary

A container image is, metaphorically, a box containing everything you need to run an application, and when you run a container image on a container runtime, a container gets created. Containers are immutable and stateless, and they can self-heal, which means that if a container within a pod crashes, the pod will try to restart that container again, but this depends on the restart policy specified by the `spec.restartPolicy` field of the pod specification.

Init containers and ephemeral containers are two special types of containers that are used for performing actions that are not part of the main container. Three popular multicontainer pod patterns are Sidecar, Adapter, and Ambassador.

Pods are the smallest and most fundamental deployable units. Within a pod, you can run one or more containers, and all containers will share the network and storage associated with the pod. Therefore, containers inside the same pod can interface with each other over the localhost. A pod can have five life-cycle phases: `pending`, `running`, `succeeded`, `failed`, and `unknown`. There are four pod conditions: `PodScheduled`, `ContainersReady`, `Initialized`, and `Ready`.

You can use three approaches to make sure that a certain pod gets created on a certain node: use the `nodeName` field of `PodSpec`, use the `nodeSelector` field of `PodSpec`, and use affinity and anti-affinity. The `nodeName` field and `nodeSelector` field of PodSpec are the basic approaches for node selection, while affinity and anti-affinity are advanced approaches for node selection, using which you can implement node selection at a very granular level.

Having thoroughly discussed containers and pods, in the next chapter, we will start our discussion on Kubernetes workload resources. Kubernetes workload resources are higher-level objects that allow us to better control and manage pods, for advanced use cases.

# 4. Advanced Objects In Kubernetes Clusters

After thoroughly discussing the two most fundamental objects of Kubernetes, containers and pods, in the previous chapter, now we will start our discussion of more advanced Kubernetes objects such as `Deployment`, `ReplicaSet`, `StatefulSet`, etc.

We will look at what workload resources are and their importance. Then, we will start exploring workload resources such as `DaemonSet` and `StatefulSet`. You will see how `DaemonSet` can ensure that a certain pod always gets created on every existing and new node in the cluster. Next, you will learn what `ReplicaSet` is and how it helps with the automatic management of pods.

Finally, we will jump to the most important Kubernetes object from an application development and deployment perspective: `Deployment`. We will answer a range of questions about `Deployment` objects. We will go through some of the most fundamental requirements related to deployments, such as how to roll back a deployment, how to restart a deployment, how to pause and resume a deployment, and so on. Next, we will see some more advanced use cases, such as how we can scale a running deployment and how we can monitor the rollout of an in-progress deployment. We will also discuss several Kubernetes deployment strategies, along with their advantages and disadvantages.

Excited? Let’s begin! Or maybe, in Kubernetes terminology, let’s roll out.

## Workload Resources

In this section, we will discuss what workload resources are and why we need them.

### What Are Workload Resources?

In Kubernetes, an application that runs in the Kubernetes cluster is referred to as a *workload*. Now, whether it is a single-component application or several components working together, each workload runs inside a pod. In Kubernetes, a pod is also considered a workload.

Now, suppose a pod running on a node fails or the complete node fails, which means all pods running on that node are impacted. In such a situation, we need to get all the pods back up and running quickly so that the application can keep servicing requests. But recall that pods don’t self-heal and are intended to be ephemeral and disposable. So, this means either all pods need to be re-created manually or there should be some automated way to do that. That is where workload resources come into the picture. Workload resources provide automatic pod management so that you do not need to directly work with pods.

### What Are Several Built-in Workload Resources?

There are a couple of workload resources in Kubernetes that are built-in.

*   `Deployment` and `ReplicaSet`: `Deployment` is for managing stateless applications. `ReplicaSet` is for maintaining a stable set of pods running at any given time.

*   `StatefulSet`: `StatefulSet` is for running stateful applications.

*   `DaemonSet`: `DaemonSet` is for defining pods that provide node-local facilities.

*   `Job` and `CronJob`: `Job` is for creating tasks that run to completion. `Job` is for one-off tasks, whereas `CronJob` is for job scheduling.

## DaemonSet and StatefulSet

In this section, we will discuss two important workload resources: `DaemonSet` and `StatefulSet`. While `DaemonSet` allows us to run a certain pod on every node that gets created in a Kubernetes cluster, `StatefulSet` allows us to run and manage stateful applications.

### What Is DaemonSet?

`DaemonSet`, as the name indicates, is used to run a daemon (a pod) on all (or some) nodes. Now, once you have created a `DaemonSet` object and a new node gets added, the `DaemonSet` object will ensure that a new pod gets created on that node. Similarly, when nodes are removed, the daemon pods will be removed. If the `DaemonSet` object itself is deleted, all the daemon pods it created will be deleted.

`DaemonSet` can be used to take care of a variety of node administrative tasks such as log collection, cluster storage, node monitoring, etc.

### What Is a DaemonSet Object?

Listing [4-1](#606829_1_En_4_Chapter.xhtml#PC1) shows the specification for a basic `DaemonSet`.

```
apiVersion: apps/v1
kind: DaemonSet
metadata:
name: ha-daemonset
namespace: default
labels:
ktype: ha-daemonset-type
spec:
selector:
matchLabels:
name: ha-daemonset
template:
metadata:
labels:
name: ha-daemonset
spec:
containers:
- name: ha-daemonset
image: quay.io/fluentd_elasticsearch/fluentd:v4.0.0
terminationGracePeriodSeconds: 60
Listing 4-1
A DaemonSet Object
```

The following is a detailed description of the fields mentioned in Listing [4-1](#606829_1_En_4_Chapter.xhtml#PC1):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `DaemonSet` in this case.

*   The `metadata.name` field is used to specify the name of this `DaemonSet`, which is `ha-daemonset` in this case.

*   The `metadata.namespace` field is used to specify the namespace of this `DaemonSet`, which is the default namespace in this case.

*   The `spec.containers` field is used to specify the list of containers for this `DaemonSet`; in this case, the container will run the `quay.io/fluentd_elasticsearch/fluentd:v2.1.1` image.

You can put the template/specification code shown in Listing [4-1](#606829_1_En_4_Chapter.xhtml#PC1) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can use the `kubectl get daemonsets` command to check that two `DaemonSet` objects have been created, as shown in Figure [4-1](#606829_1_En_4_Chapter.xhtml#Fig1).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig1_HTML.jpg)

An execution log indicates the name, desired, current, ready, up-to-date, and available statuses of the demon set. The highlighted text in the first and the last lines read tilde, forward slash, chapter 4.

Figure 4-1

Execution logs depicting the successful creation of the daemon set

You can further check whether each cluster node has one `DaemonSet`, using the following commands (see Figure [4-2](#606829_1_En_4_Chapter.xhtml#Fig2)):

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig2_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age of the daemon set pods. The highlighted text in the first line reads tilde, forward slash, chapter 4.

Figure 4-2

Execution logs depicting the daemon set pods

*   `kubectl get daemonsets`

*   `kubectl get pods`

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName' | grep ha-d`

*   `kubectl get nodes`

### What Is StatefulSet?

`StatefulSet` is used to run and manage stateful applications. `StatefulSet` manages the deployment and scaling of pods and provides guarantees about the ordering and uniqueness of these pods.

`StatefulSet` pods have a unique identity that consists of an ordinal, a stable network identity, and stable storage, and this identity sticks to the pod even when the pod gets rescheduled on another node.

The following are two important points to note related to `StatefulSet` deletion/scaling:

*   If you delete or scale down a `StatefulSet` object, the associated volumes will not be deleted.

*   When a `StatefulSet` object is deleted, there is no guarantee about the termination of its pods.

### Can You Explain a StatefulSet Object?

Listing [4-2](#606829_1_En_4_Chapter.xhtml#PC2) shows the specification for a basic `StatefulSet`.

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
name: ha-statefulset
spec:
selector:
matchLabels:
ktype: stateful-set
replicas: 2
template:
metadata:
labels:
ktype: stateful-set
spec:
terminationGracePeriodSeconds: 10
containers:
- name: ha-statefulset-c-1
image: registry.k8s.io/nginx-slim:0.8
ports:
- containerPort: 80
volumeMounts:
- name: ha-www-v
mountPath: /opt/srv/nginx/slim/html
volumeClaimTemplates:
- metadata:
name: ha-www-v
spec:
accessModes: [ "ReadWriteOnce" ]
storageClassName: "standard-rwx"
resources:
requests:
storage: 100Mi
Listing 4-2
A StatefulSet Object
```

The following is a detailed description of the fields mentioned in Listing [4-2](#606829_1_En_4_Chapter.xhtml#PC2):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `StatefulSet` in this case.

*   The `metadata.name` field is used to specify the name of this `StatefulSet`, which is `ha-statefulset` in this case.

*   The `spec.replicas` field is used to specify that there will be two pods for this `StatefulSet`.

*   The `spec.volumeClaimTemplates` field provides stable storage to this `StatefulSet`, and storage is mounted over `/opt/srv/nginx/slim/html`.

Please note that in Listing [4-2](#606829_1_En_4_Chapter.xhtml#PC2) `volumeClaimTemplates.spec.storageClassName` is specified as `standard-rwx`. This value could be different depending on what storage classes are defined in your Kubernetes cluster, so you will need to change it accordingly. Furthermore, you need to make sure there are required permissions for mounting storage in your cluster and adding persistent volume claims.

You can check the list of available storage class names using the `kubectl get storageclass` command.

### How Does StatefulSet Different from Deployment?

The similarity between `StatefulSet` and `Deployment` is that they both handle the management of pods with identical container specifications. But unlike a deployment, a `StatefulSet` maintains a persistent identity for each of its pods. Since each pod has a persistent identifier that it maintains throughout any rescheduling, they are not interchangeable despite being made from the same specification.

`StatefulSet` manages the deployment and scaling of a set of pods and provides guarantees about the ordering and uniqueness of these pods, while deployment doesn’t.

With Kubernetes v1.23, `StatefulSet` allows you to control the deletion or retention of `PersistentVolumeClaim` that gets created as per the `StatefulSet` specification, while `Deployment` doesn’t. The `StatefulSet` specification has `spec.persistentVolumeClaimRetentionPolicy.whenDeleted` and `spec.persistentVolumeClaimRetentionPolicy.whenScaled` fields that allow you to control whether PVC should get deleted or retained when `StatefulSet` is deleted or scaled. There are two possible values for these fields: `Retain` and `Delete`. Here is an example:

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
name: ha-statefulset-pvc
spec:
persistentVolumeClaimRetentionPolicy:
whenDeleted: Retain
whenScaled: Delete
[...]
```

### How Do You Delete a DaemonSet and StatefulSet?

You can delete a `DaemonSet` using the `kubectl delete daemonset <<<<<DAEMON_SET_NAME>>>>>` command, as shown in Figure [4-3](#606829_1_En_4_Chapter.xhtml#Fig3).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig3_HTML.jpg)

An execution log indicates the name, desired, current, ready, up-to-date, available, and node set of the daemon set pods. The highlighted text in four lines read tilde, forward slash, chapter 4.

Figure 4-3

Execution logs depicting the successful deletion of the daemon set

And you can delete a `StatefulSet` object using the `kubectl delete statefulset <<<<<STATEFUL_SET_NAME>>>>>` command, as shown in Figure [4-4](#606829_1_En_4_Chapter.xhtml#Fig4).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig4_HTML.jpg)

An execution log indicates the name, ready, and age of the stateful sets. The highlighted text in four lines read tilde, forward slash, chapter 4.

Figure 4-4

Execution logs depicting the successful deletion of the stateful set

## ReplicaSet: Providing a Stable Set of Running Pods

In this section, we will go through several important questions related to a Kubernetes object that allows us to constantly maintain a set of running pods: `ReplicaSet`.

### What Is ReplicaSet, and What Is Its Purpose?

A `ReplicaSet` object is used to maintain a stable number of running pods, as per the `PodSpec` specification. `ReplicaSet` guarantees the availability of a specified number of running pods.

`ReplicaSet` replaced replication controllers, which were for the same purpose in Kubernetes.

### What Is a ReplicaSet Object?

Listing [4-3](#606829_1_En_4_Chapter.xhtml#PC4) shows the specification for a basic `ReplicaSet`.

```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
name: ha-replicaset
labels:
ktype: ha-replicaset
spec:
replicas: 2
selector:
matchLabels:
ktype: ha-replicaset
template:
metadata:
labels:
ktype: ha-replicaset
spec:
containers:
- name: ha-replicaset-c-1
image: nginx:1.10.1
Listing 4-3
A ReplicaSet Object
```

The following is a detailed description of the fields mentioned in Listing [4-3](#606829_1_En_4_Chapter.xhtml#PC4):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `ReplicaSet` in this case.

*   The `metadata.name` field is used to specify the name of this `ReplicaSet`, which is `ha-replicaset` in this case.

*   The `spec.replicas` field is used to specify how many stable running pods this `ReplicaSet` should maintain, which is 2 in this case.

*   The `spec.template` field is used to specify the pod template.

You can put the template/specification code shown in Listing [4-3](#606829_1_En_4_Chapter.xhtml#PC4) in a YAML file and execute it using the `kubectl create -f <<<<<YAML_FILE_NAME>>>>>` command. Once the object is created, you can use the following commands to check that one `ReplicaSet` object and two pods for it is created, as shown in Figure [4-5](#606829_1_En_4_Chapter.xhtml#Fig5).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig5_HTML.jpg)

An execution log indicates the name, desired, current, ready, and age of the replica set and the name, ready, status, restarts, and age of the pods. The highlighted text in three lines read tilde, forward slash, chapter 4.

Figure 4-5

Execution logs depicting the successful creation of the replica set and its pods

*   `kubectl get replicasets`

*   `kubectl get pods`

Furthermore, if you want to verify whether a given pod is controlled by the created `ReplicaSet`, then you can use the `kubectl describe pod <<<<<POD_NAME>>>>` command, as shown in Figure [4-6](#606829_1_En_4_Chapter.xhtml#Fig6).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig6_HTML.jpg)

An execution log indicates the name, namespace, priority, service account, node, start time, labels, annotations, status, sec comp profile, I P, controlled by, and containers.

Figure 4-6

Execution logs depicting the created pod is controlled by a replica set

### How Do You List All ReplicaSets from All Namespaces?

You can list all `ReplicaSet`s from all namespaces using the `kubectl get replicaset –all-namespaces` command.

You can list `ReplicaSet`s from a specific namespace using the `kubectl get replicaset -n=default` command, as shown in Figure [4-7](#606829_1_En_4_Chapter.xhtml#Fig7).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig7_HTML.jpg)

An execution log indicates the name, desired, current, ready, and age of the replica sets.

Figure 4-7

Execution logs depicting ReplicaSets from a specific namespace

### How Do You Delete a ReplicaSet?

You can delete a ReplicaSet using the `kubectl delete replicaset <<<<<REPLICA_SET_NAME>>>>>` command, as shown in Figure [4-8](#606829_1_En_4_Chapter.xhtml#Fig8).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig8_HTML.jpg)

An execution log indicates the name, desired, current, ready, and age of the replica sets. The highlighted text in four lines read tilde, forward slash, chapter 4.

Figure 4-8

Execution logs depicting the successful deletion of the replica set

### How Does ReplicaSet Work?

A `ReplicaSet` object works by doing the following:

1.  Reading the `spec.replicas` field for how many stable running pods it should maintain.

2.  Reading the `spec.selector` field for a criteria of pod selection.

3.  Reading the `spec.template` field for pod specification. Whenever `ReplicaSet` needs to create a new pod, it uses the `spec.template` field for the pod specification.

### Is ReplicaSet Self-Healing?

`ReplicaSet` itself is not self-healing. Therefore, if a `ReplicaSet` gets deleted, Kubernetes won’t automatically create a new `ReplicaSet`. But `ReplicaSet` makes sure that pods are self-healing. Therefore, whenever a `Deployment`’s pod gets deleted, `ReplicaSet` will ensure that another pod gets created.

### Which Kubernetes Object Creates a ReplicaSet?

`ReplicaSet` is created by `Deployment` objects. If you launch a pod and then expose a service to it, you won’t get any `ReplicaSet`.

`Deployment` lets you create, update, roll back, and scale pods because of `ReplicaSet`. For example, when a deployment undergoes a rolling upgrade, the deployment controller will create a second `ReplicaSet`, and then that `ReplicaSet` will add more pods while the number of pods from the first `ReplicaSet` will keep on decreasing until it reaches 0.

### Do You Need to Explicitly Create a ReplicaSet?

No, you don’t need to explicitly create a `ReplicaSet` object. A `Deployment` object automatically creates a `ReplicaSet` object. However, from a technical perspective, it is possible to explicitly create a `ReplicaSet` object.

### Can ReplicaSet Be Used Independently of the Deployment Object?

Yes, technically, it is possible to use `ReplicaSet` independent of the `Deployment` object, but then you will get only a limited set of features. `Deployment` provides many additional features on top of `ReplicaSet`. Hence, `Deployment` is the recommended controller for the orchestration of pods and running your stateless application.

### When Do You Explicitly Use ReplicaSet?

You can create a set of pods and then create a `ReplicaSet`, selecting those pods, to make sure that there is always a stable number of running pods. Technically, this use case is possible but not recommended. Deployment is a higher-level concept that manages `ReplicaSet` and provides declarative updates to pods along with a lot of other useful features, and it is always recommended to use `Deployment` instead of directly using `ReplicaSet`.

## Deployment

In this section, we will go through several important questions related to the most important object from an application development and deployment perspective: `Deployment`.

### What Is the Kubernetes Deployment Workload?

In Kubernetes, `Deployment` is a workload resource that provides declarative updates for pods and replica sets. Simply put, `Deployment` is the object that defines specifications for the deployment of your application.

Using the `Deployment` object, you describe the desired deployment state of your application, and then at runtime, a deployment controller (a component of the master node) will make sure that the actual state matches the desired state.

When you create a `Deployment` object for the first time, a new set of pods and a new `ReplicaSet` are created, and when you remove the `Deployment` object, all pods and replica sets are removed. `Deployment` directly manages the `ReplicaSet` it creates.

### Can You Explain Several Elements of the Deployment Specification?

Like all Kubernetes objects, a `Deployment` object should also have three fundamental fields: `.apiVersion`, `.kind`, `.metadata`, and `.spec`.

#### Pod Template

Under the `.spec` element, `.spec.template` and `.spec.selector` are mandatory fields for a `Deployment` object.

The `.spec.template` field defines a `Pod` specification or template, and the `.spec.selector` field defines the selection criteria for finding the pods to manage. Only those pods defined as per `.spec.template` will get selected whose `.spec.template.metadata.labels` matches `.spec.selector`.

#### Replicas

The `.spec.replicas` field defines the number of pod replicas in a `Deployment` object. Its default value is 1.

#### Strategies

The `.spec.strategy` field defines a deployment strategy. By default, there are two possible deployment strategies: `Recreate` and `RollingUpdate`. The default value is `RollingUpdate`.

As per the `Recreate` deployment strategy, all existing pods are first killed, and then a new set of pods is created. You can set the deployment strategy as `Recreate` using `.spec.strategy.type==Recreate`.

As per the `RollingUpdate` deployment strategy, all existing pods are not killed at once; existing pods are killed, and new pods are created in a controlled way by specifying `.spec.strategy.rollingUpdate.maxUnavailable` and `.spec.strategy.rollingUpdate.maxSurge` values. You can set the deployment strategy as `Recreate` using `.spec.strategy.type==RollingUpdate`.

#### Progress Deadline Seconds

The `.spec.progressDeadlineSeconds` field defines the number of seconds to wait for the deployment to progress before Kubernetes reports that the deployment has failed. The deployment controller will continue to retry the deployment. The default value for this field is 600 seconds.

This is an optional field, but if a value for this field is specified, then its value should be greater than the value of `.spec.minReadySeconds`.

Please keep in mind that a stalled deployment results in nothing more than a status condition with the reason `ProgressDeadlineExceeded`.

#### Min Ready Seconds

The `.spec.minReadySeconds` field defines the minimum number of seconds that should elapse with no container crashing or failing before the pod can be considered ready for serving incoming requests. The default value for this field is zero, which means that as soon as a pod is created, it will be considered ready.

#### Revision History Limit

The `.spec.revisionHistoryLimit` field defines the number of old `ReplicaSet` objects to retain to support a rollback. The default value for this field is 10, which means that by default you can roll back up to the last 10 deployments. If you set the value of the field to 0, it means you cannot roll back the deployment.

The revision details of each deployment are stored in the replica set. Therefore, once you have deleted a `ReplicaSet`, you can no longer roll back to that particular revision of the deployment.

### Can You Explain a Simple Deployment Object?

Listing [4-4](#606829_1_En_4_Chapter.xhtml#PC5) shows the specification for a basic deployment.

```
apiVersion: apps/v1
kind: Deployment
metadata:
name: ha-nginx-deployment
spec:
selector:
matchLabels:
app: ha-nginx-d
replicas: 2
template:
metadata:
labels:
app: ha-nginx-d
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 4-4
A Deployment Object
```

The following is a detailed description of the fields mentioned in Listing [4-4](#606829_1_En_4_Chapter.xhtml#PC5):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Deployment` in this case.

*   The `metadata.name` field is used to specify the name of this deployment, which is `ha-nginx-deployment` in this case.

*   The `spec.replicas` field is used to specify how many stable running pods this deployment should maintain, which is 2 in this case.

*   The `.spec.selector` field is used to specify the selection criteria for finding the pods to manage. Here it is defined that pods with the label key-value pair as `app=ha-nginx-d` should get selected for the deployment.

*   The `spec.template` field is used to specify the pod template. In this case, it is defined that:
    *   All the pods should have label key-value pair as `app=ha-nginx-d`.

    *   Containers of the pod should run an `nginx:1.10.1` image.

You can put the template/specification code shown in Listing [4-4](#606829_1_En_4_Chapter.xhtml#PC5) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check the successful creation of the Kubernetes deployment, as shown in Figure [4-9](#606829_1_En_4_Chapter.xhtml#Fig9).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig9_HTML.jpg)

An execution log indicates the name, ready, up-to-date, available, and age of the deployment and the name, ready, status, restarts, and age of the pods. The highlighted text in four lines read tilde, forward slash, chapter 4.

Figure 4-9

Execution logs depicting the successful creation of the deployment and its pods

*   `kubectl get deployments`

*   `kubectl get deployment ha-nginx-deployment`

*   `kubectl get pods`

### How Do You List All Deployments from All Namespaces?

You can list all the deployments from all namespaces using the `kubectl get deployments --all-namespaces` command.

Furthermore, you can use the `-n` flag to specify the namespace from which you want to list the deployments, as shown in Figure [4-10](#606829_1_En_4_Chapter.xhtml#Fig10).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig10_HTML.jpg)

An execution log indicates the name, ready, up-to-date, available, and age of the deployment and the name, ready, up-to-date, and available of the deployment system. The highlighted text in two lines read tilde, forward slash, chapter 4.

Figure 4-10

Execution logs depicting list of deployments based on specified namespace

*   `kubectl get deployments --all-namespaces`

*   `kubectl get deployments -n=default`

*   `kubectl get deployments -n=kube-system`

### How Do You Delete a Deployment?

You can delete a `Deployment` using the `kubectl delete deployment <<<<<DEPLOYMENT_NAME>>>>>` command, as shown in Figure [4-11](#606829_1_En_4_Chapter.xhtml#Fig11).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig11_HTML.jpg)

An execution log indicates the name, ready, up-to-date, available, and age of the deployment. The highlighted text in four lines read tilde, forward slash, chapter 4.

Figure 4-11

Execution logs depicting the successful deletion of the deployment

### Is a New ReplicaSet Created Each Time a Deployment Is Created?

Yes, a new `ReplicaSet` is created to bring up the pods each time a `Deployment` is created. And the old `ReplicaSet` is deleted, once all the pods from new `ReplicaSet` is up and running.

### What Are Deployment Rollout and Revision?

A `Deployment` object’s `Rollout` means either you are creating a new `Deployment` or you are updating an existing `Deployment`. And whenever a `Deployment Rollout` is triggered, a `Deployment` `Revision` is created. The important thing to note here is that a `Rollout` is triggered even when you create a new `Deployment`.

#### How Do You Update a Deployment?

You can update a `Deployment` by changing the pod template within the `Deployment` template.

#### What Triggers a Deployment Rollout?

An update to the deployment triggers a deployment rollout. If you are making a change to `Deployment`’s pod template, i.e., `.spec.template` element, then it is considered an update to the deployment. To be more precise, if you are making changes to the `.spec.template.metadata.labels` element or `.spec.template.spec.containers` element, then a `Deployment Rollout` will be triggered.

Any other updates like scaling a deployment up or down don’t trigger a `Deployment Rollout`.

#### How Can You Check the Rollout Status?

You can check the rollout status using the `kubectl rollout status deployments <<<<<DEPLOYMENT_NAME>>>>>` command (see Figure [4-12](#606829_1_En_4_Chapter.xhtml#Fig12)).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig12_HTML.jpg)

An execution log indicates the name, ready, up-to-date, available, and age of the deployment. The highlighted text in six lines read tilde, forward slash, chapter 4.

Figure 4-12

Execution logs depicting a successful rollout

Figure [4-12](#606829_1_En_4_Chapter.xhtml#Fig12) demonstrates the following:

1.  Using the `kubectl get deployments` command, we checked the number of pods in the deployment, and there are two.

2.  Using the `kubectl rollout status deployments ha-nginx-deployment` command, we checked the rollout status of the deployment, and since the deployment had already been rolled out, the status was “successfully rolled out.”

3.  Using the `kubectl scale --replicas=4 deployment ha-nginx-deployment` command, we scaled the deployment to increase the number of pods from 2 to 4.

4.  Using the `kubectl rollout status deployments ha-nginx-deployment` command, we again checked the rollout status of the deployment, and it was rolling out, and then rollout was completed successfully.

5.  Using the `kubectl get deployments` command, we again checked the number of pods in the deployment, and now the number of pods increased to four.

### What Are the Different Deployment Life-Cycle Statuses?

A `Deployment` has three main life-cycle statuses: progressing, complete, and failed.

The progress of a `Deployment` can be monitored by using the `kubectl rollout status` command.

#### Progressing Deployment

A `Deployment` can be in `progressing` status in the following scenarios:

*   A new `ReplicaSet` is created by the deployment.

*   The latest `ReplicaSet` is being scaled up.

*   Any of the previous `ReplicaSet`s are being scaled down.

*   New pods are either available or ready.

#### Complete Deployment

A `Deployment` can be marked as `complete` in the following scenarios:

*   All the `ReplicaSets` of `Deployment` have been updated to the latest version, which means that all the updates are completed.

*   All the `ReplicaSets` of `Deployment` are available.

*   No other older `ReplicaSet` for `Deployment` is running.

#### Failed Deployment

A `Deployment` can be marked as `failed` in the following scenarios:

*   Insufficient quotas or permissions

*   Failures during the readiness probe

*   Errors while pulling the image

*   Limit ranges

*   Misconfiguration of the application runtime

You can detect the failed condition by specifying the progress deadline parameter (`.spec.progressDeadlineSeconds`) in the deployment template.

### How Can You Restart a Deployment?

There are three ways you can restart a Kubernetes deployment.

*   Using the `kubectl rollout restart deployment [deployment_name]` command.

*   Using the following environment variable:

    ```
    kubectl set env deployment [deployment_name] DEPLOY_DATE="$(date)"
    ```

*   First scale the number of replicas to 0 and then back to a normal count. If we want a complete shutdown of the application and then a restart, then this is the desired method.

#### How Can You Restart a Pod?

Unlike restarting a deployment, restarting a pod is not straightforward. The only way to restart a pod is to replace the old pod with the new pod, which can be done using the `kubectl replace --force` command, as shown in Figure [4-13](#606829_1_En_4_Chapter.xhtml#Fig13).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig13_HTML.jpg)

An execution log indicates the pod name and warning. The highlighted text in four lines read tilde, forward slash, chapter 3.

Figure 4-13

Execution logs depicting restarting of a pod

Figure [4-13](#606829_1_En_4_Chapter.xhtml#Fig13) demonstrates the following:

1.  Using the `kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_UID:.metadata.uid'` command, we have captured the current pod name and pod UID. Recall that UID is the global identifier for any Kubernetes object.

2.  Using the `kubectl get pod ha-nginx-pod | kubectl replace --force -f listing31.yaml` command, we have replaced the old pod with the new pod.

3.  Using the `kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_UID:.metadata.uid'` command again, we have captured the new pod name and pod UID. And we can see that the pod UID has changed, demonstrating that the pod got replaced.

### What Is a Rolling Update?

Rolling updates is a Kubernetes deployment strategy that is designed to update Kubernetes workload resources without any downtime. The rolling update deployment strategy incrementally replaces old pods with new ones. A rolling update is performed when the deployment’s pod template (i.e., `.spec.template`) is changed. And, when a rolling update is triggered, two things happen.

*   `Rollout` is triggered, which means a new `Revision` is created.

*   A new `ReplicaSet` is created to bring up the desired number of pods.

#### Which Kubernetes Workload Resources Can Be Updated Using a Rolling Update?

The following workloads resources can be updated using a rolling update deployment strategy:

*   `DaemonSet`

*   `Deployment`

*   `StatefulSet`

#### What Is Max Unavailable?

During the deployment update, when a rollout is in progress, instead of bringing down all the pods at once, only a certain percentage is brought down at a time so that the application is not down at any point in time. The max unavailable parameter specifies this percentage of unavailable pods. The max unavailable parameter (`maxUnavailable`) defines the maximum number of pods that can be brought down during the update process.

You can set the max unavailable parameter using the `.spec.strategy.rollingUpdate.maxUnavailable` field. The value of this field can be specified either as an absolute number (for example, 10) or as a percentage (for example, 10 percent). If you specify the value in percentage, then an absolute number is calculated by rounding down. This is an optional field, and the default value of this field is 25 percent.

Note

The value of the `.spec.strategy.rollingUpdate.maxUnavailable` field cannot be zero if `.spec.strategy.rollingUpdate.maxSurge` is set to zero.

Suppose you have a deployment with 10 pods running and you trigger a rolling update with `.spec.strategy.rollingUpdate.maxUnavailable` set to 30 percent. This means that as soon as rollout begins, seven pods can be brought down immediately, while three pods must be kept running to meet the max unavailable parameter.

This is also demonstrated as part of the explanation of Listing [4-5](#606829_1_En_4_Chapter.xhtml#PC7).

#### What Is a Max Surge?

During the deployment update, when a rollout is in progress, there can be a situation where both old and new pods will be running (to meet the value specified by the `maxUnavailable` field), so to keep the total number of pods under control, the max surge parameter can be used. The max surge (`maxSurge`) parameter defines the maximum number of pods that can be created in excess of the desired number of pods.

You can set the max surge parameter using the `.spec.strategy.rollingUpdate.maxSurge` field. The value of this field can be specified either as an absolute number (for example, 10) or as a percentage (for example, 10 percent). If you specify the value in percentage, then an absolute number is calculated by rounding down. This is an optional field, and the default value of this field is 25 percent.

Note

The value of the `.spec.strategy.rollingUpdate.maxSurge` field cannot be zero if `.spec.strategy.rollingUpdate.maxUnavailable` is set to zero.

Suppose you have a deployment with 10 pods running and you trigger a rolling update with `.spec.strategy.rollingUpdate.maxSurge` set to 30 percent. This means that at any point in time, there cannot be more than 13 pods in the system for this deployment.

This is also demonstrated as part of the explanation of Listing [4-5](#606829_1_En_4_Chapter.xhtml#PC7).

#### How Do You Configure a Rolling Update Deployment Strategy?

You can set the deployment strategy as a rolling update by using `.spec.strategy.type==RollingUpdate` in the deployment template. Listing [4-5](#606829_1_En_4_Chapter.xhtml#PC7) shows a deployment template that uses a rolling update deployment strategy.

```
apiVersion: apps/v1
kind: Deployment
metadata:
labels:
ktype: deployment
name: ha-nginx-deployment
spec:
replicas: 10
selector:
matchLabels:
ktype: deployment
strategy:
rollingUpdate:
maxSurge: 20%
maxUnavailable: 20%
type: RollingUpdate
template:
metadata:
labels:
ktype: deployment
spec:
containers:
- image: nginx:1.10.1
name: ha-nginx-c-1
ports:
- containerPort: 80
Listing 4-5
A Deployment with a Rolling Update Specification
```

With Listing [4-5](#606829_1_En_4_Chapter.xhtml#PC7), we are creating a deployment with 10 pods and specified `maxUnavailable` and `maxSurge` values of 20 percent, which means that when a new rollout is triggered, at least 2 pods will be available all the time and a maximum of 12 pods will be created at a time.

You can put the template/specification code shown in Listing [4-5](#606829_1_En_4_Chapter.xhtml#PC7) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to verify:

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig14_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age of the pods. The highlighted text in two lines read tilde, forward slash, chapter 4.

Figure 4-14

Execution logs depicting the list of deployment pods

1.  Using the `kubectl get pods | grep ha-nginx-deployment` command, you can check the number of pods available with the deployment, as shown in Figure [4-14](#606829_1_En_4_Chapter.xhtml#Fig14). You can see that eight pods are running, and for two pods, containers are getting created.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig15_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age of the deployment pods. The highlighted text in three lines read tilde, forward slash, chapter 4.

Figure 4-15

Execution logs depicting the list of deployment pods while a rollout is in progress

1.  Using the `kubectl set image deployment/ha-nginx-deployment ha-nginx-c-1=nginx:1.10.2` command, you can update the deployment to set a new image version so that a new deployment rollout gets triggered.

2.  Using the `kubectl get pods | grep ha-nginx-deployment` command, you can check the number of pods, as shown in Figure [4-15](#606829_1_En_4_Chapter.xhtml#Fig15). You can see that eight pods are in `Running` status, two pods are in `Terminating` status, and four pods are in `Pending` status. Now let’s see how it is reconciling with the max unavailable and max surge values we specified:
    1.  First recall that we have specified the number of pods as 10.

    2.  We specified `maxUnavailable` as 20 percent (which means at least two pods should be always running), and we can see that 8 are running, so our max unavailable condition is satisfied.

    3.  We specified `maxSurge` as 20 percent (which means that maximum 12 pods can be running at a time), and we can see only 12 pods are in either `Running` or `Pending` status, so our max surge condition is also satisfied.

#### How Can You Record an Update to the Deployment?

Whenever you are making changes to the running deployment, like setting a new image, it is a good practice to record that change using some approach. As of Kubernetes v1.25, you can use the `--record` flag with the command, and this will record the command as part of `kubernetes.io/change-cause` annotation. Figure [4-16](#606829_1_En_4_Chapter.xhtml#Fig16) shows the `kubectl set image` command execution is captured as part of the `kubernetes.io/change-cause` annotation, because the `--record` flag was used in the end of the command.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig16_HTML.jpg)

An execution log indicates the name, namespace, creation timestamp, labels, annotations, containers, selector, replicas, strategy type, and minimum ready seconds.

Figure 4-16

The kubernetes.io/change-cause annotation capturing command execution

Please note that this command is deprecated but not yet removed, but it will get removed in the future. So, once removed, you will need to switch to the flag/approach that will replace it.

### How Can You Roll Back a Deployment?

Suppose you are updating a deployment, but in the deployment template, you made a typo about the image name. Now, when you roll out this deployment update, the deployment will be stuck because that image won’t be present in the image registry. In this case, you can follow these steps to roll back the faulty deployment:

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig17_HTML.jpg)

An execution log indicates the rollout history deployment with revisions 1 and 2\. The highlighted text in the first and the last lines read tilde, forward slash, chapter 4.

Figure 4-17

Execution logs depicting the rollout history

1.  Using the `kubectl rollout history deployment/ha-nginx-deployment` command, check the current revision history of the deployment, as shown in Figure [4-17](#606829_1_En_4_Chapter.xhtml#Fig17). At this point, the deployment is running fine.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig18_HTML.jpg)

An execution log indicates the rollout history deployment, with revisions 1, 2, and 3, and the rollout status deployments. The highlighted text in the first and the last lines read tilde, forward slash, chapter 4.

Figure 4-18

Execution logs depicting a stalled rollout

1.  Next, using the `kubectl set image deployment/ha-nginx-deployment ha-nginx-c-1=nginx:222.10.1` command, update the deployment to set a wrong image name. Now, since the image name is incorrect, you will find that a new deployment revision is created, but the deployment rollback is stuck, as shown in Figure [4-18](#606829_1_En_4_Chapter.xhtml#Fig18).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig19_HTML.jpg)

An execution log indicates the rollout history deployment, rollout undo deployment, and rollout status deployments. The highlighted text in five lines read tilde, forward slash, chapter 4.

Figure 4-19

Execution logs depicting the successful rollback of a stalled rollout

1.  Next, using the `kubectl rollout undo deployment/ha-nginx-deployment --to-revision=2` command, roll back the deployment to revision #2 (the last stable deployment). Then you can check the deployment rollout status, and you will see that it is successful, and a new revision (#4) is created for the deployment rollback, as shown in Figure [4-19](#606829_1_En_4_Chapter.xhtml#Fig19).

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig20_HTML.jpg)

An execution log indicates the rollout history deployment, name, ready, up-to-date, available, and age of the deployments. The highlighted text in three lines read tilde, forward slash, chapter 4.

Figure 4-20

Execution logs depicting the deployment is running successfully

1.  Finally, once everything is done, you can confirm that your deployment is up and running, as shown in Figure [4-20](#606829_1_En_4_Chapter.xhtml#Fig20).

### How Can You Scale a Deployment?

A deployment can be scaled using the `kubectl scale` command. For example, to scale a deployment to increase the number of pod replicas to 10, you can use the following command:

```
kubectl scale >> --replicas=10
```

You may want to scale up or down a deployment depending on incoming request traffic.

### What Is Horizontal Autoscaling?

Horizontal autoscaling is a Kubernetes feature that enables automatic scaling of the deployment in response to the incoming traffic. In horizontal scaling, the number of pods is increased (or decreased) in response to the incoming traffic. This is in contrast to vertical scaling, in which instead of increasing the number of pods, the resource limit of existing pods is increased. Commonly, horizontal scaling is considered a better option than vertical scaling.

#### Which Workload Resources Can Be Autoscaled?

Horizontal autoscaling can be used with the `Deployment` and `StatefulSet` workload resources.

#### How Can You Autoscale a Deployment?

In your Kubernetes cluster, if horizontal autoscaling is enabled, you can configure autoscaling using the `kubectl autoscale` command.

The following command will set autoscaling to maintain an average CPU utilization of 40 percent across all pods. This autoscaler configuration will create a maximum number of 15 pods and a minimum number of 10 pods to maintain 40 percent CPU utilization.

```
kubectl autoscale >> --min=10 --max=15 --cpu-percent=40
```

If at any point in time you want to check the current status of the autoscaler, then you can use the `kubectl get hpa` command.

### How Can You Pause and Resume a Deployment?

It is not an uncommon scenario wherein you may want to pause the deployment, make some changes to your deployment object, and then resume the deployment.

You can use the `kubectl rollout pause` command to pause the deployment and then the `kubectl rollout resume` command to resume the deployment. As soon as you have executed the pause command, deployment will be paused, and after this, any sort of update to the deployment will not trigger the rollout (recall that in normal scenarios, if you update the deployment, it immediately triggers a rollout). And once you are finished, you can execute the `resume` command to begin rolling out the deployment.

### Can You Delete a Pod from a Running Deployment, and What Happens Then?

Technically, yes, you can delete a pod from a running deployment. But as soon as you delete the pod, the deployment controller will make sure that a new pod gets created to maintain the number of pods specified by the `specs.replicas` field of the deployment template.

### Can You Update a Deployment While an Existing Deployment Is Rolling Out?

Yes, you can update a deployment while an existing deployment is in progress. In this scenario, further scaling of pods as per the old `ReplicaSet` will immediately stop, and a new `ReplicaSet` will be created to roll out the new pods of the new `ReplicaSet`. Eventually, all the pods from the old `ReplicaSet` get scaled down to zero, and all the pods from the new `ReplicaSet` will be brought up and running.

Suppose you created a deployment with five replicas for the `nginx:1.10.1` image, and the rollout is in progress. Now, while the three pods are already created from this deployment, an update for the deployment is triggered for the `nginx:1.10.2` image. So, what happens now is that no further pods will be created for the `nginx:1.10.1` image, and the existing three pods will also be brought down. Parallelly, new pods for the `nginx:1.10.2` image will start getting created.

### What Is the Difference Between the matchLabels and labels Fields of Any Object’s Template?

In the specification of many Kubernetes workload resources, you will see a couple of places where the `label` and `matchLabels` fields are used.

Whenever you need to associate labels with any Kubernetes object, the `metadata.labels` field needs to be used, but where they are nested will define with which object the label is associated. In Figure [4-21](#606829_1_En_4_Chapter.xhtml#Fig21), the labels (`metadata.labels`) between lines 3 and 5 are the labels associated with the main deployment object. And the labels (`metadata.labels`) between lines 13 and 15 are the labels associated with the pods of this deployment.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig21_HTML.jpg)

A deployment template includes the a p i version, kind, metadata, labels, k type, name, replicas, selector, containers, image, and container port.

Figure 4-21

Deployment template depicting matchLabels and labels

These labels are then selected using the `spec.selector.matchLabels` field.

### What Are Common Deployment Strategies?

Kubernetes provides two built-in deployment strategies using the `.spec.strategy` field of the deployment template. As discussed earlier, two possible values are `RollingUpdate` and `Recreate`. On top of this, there are two popular industry-wide deployment strategies: blue-green deployment and canary deployment.

### What Is the Blue-Green Deployment Strategy?

Recall that `Recreate` is a deployment strategy type where all the old pods are deleted before new pods are created. This clearly affects the availability of the application, and therefore, this deployment strategy doesn’t work for applications that cannot sustain any downtime.

The *blue-green deployment strategy* is a deployment strategy where first the newer version of the application gets fully deployed, and once everything is confirmed to be fine, all the traffic is shifted from the older version of the application to the newer version of the application. The blue-green deployment strategy allows you to rapidly transition from the old to the new version of the application, and hence there is no downtime.

Figure [4-22](#606829_1_En_4_Chapter.xhtml#Fig22) depicts two deployments: a blue deployment and a green deployment. The blue deployment is the older version (v1) of the application, and the green deployment is the newer version (v2) of the application. At some point in time, all the pods from both the blue and green deployments will be up and running in the Kubernetes cluster. The dotted line arrow shows that initially all the traffic was directed toward the blue deployment. The solid line arrow shows that, later, once the application from the green deployment is tested successfully, all the traffic is directed toward the green deployment.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig22_HTML.jpg)

A flow diagram. The users lead to the service. The dashed line from the service leads to deployment v 1 with labels. The solid line leads to deployment v 2 with labels. The labels include the app and version.

Figure 4-22

Blue-green deployment strategy

How does the rapid transition from the old to the new version of the application happen? The answer is using the Kubernetes Service. The Kubernetes Service is an abstract way to expose an application running on a set of pods as a network service. Figure [4-23](#606829_1_En_4_Chapter.xhtml#Fig23) depicts that, initially, the service was configured to select the pods with the labels `app=ha-dep-v1` and `version=v1` (blue deployment), and later, when a switch from the old to new deployment was needed, the `Service` object was updated (using the `kubectl patch service` command) to select the pods having labels as `app=ha-dep-v1` and `version=v2` (green deployment). Notice that the application label remained the same, i.e., `app=ha-dep-v1`, but the version label was updated from `version=v1` to `version=v2`.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig23_HTML.jpg)

An illustration of switching from version v 1 to version v 2 via kubectl patch service.

Figure 4-23

Switching of the Service object as part of a blue-green deployment

#### What Are the Advantages and Disadvantages of Blue-Green Deployment?

The clear advantage of blue-green deployment is that application downtime can be brought to zero. Another advantage is that before the newer application is opened for end users, there is time to run sanity tests to ensure everything is running as expected.

The biggest disadvantage of blue-green deployment is that resource utilization of the cluster doubles during the deployment because pods from both blue (the old version) and green (the new version) deployments would be running at the same time. Commonly, this spike in resource utilization is acceptable because production applications are deployed on high-capacity servers, and this spike would last for only a short time until blue deployment is scaled down to zero.

### What Is a Canary Deployment?

The *canary deployment strategy* is based on the blue-green deployment strategy, but the difference is that traffic is gradually shifted to the newer version of the application instead of a rapid transition as in the case of the blue-green deployment.

In canary deployment, initially not all the pods of the newer version of the application are created. Instead, only a small set of pods is created, and only a small group of users is routed to the newer version of the application. With this, you get the chance to test the functionality of the newer version of the application before opening it to a wider audience. Once testing is successful, gradually all the pods of the newer version of the application are created while bringing down the pods of the older version of the application.

Figure [4-24](#606829_1_En_4_Chapter.xhtml#Fig24) depicts two deployments: a blue deployment and a green deployment. The blue deployment is the older version (v1) of the application, and the green deployment is the newer version (v2) of the application. The upper dotted line on the blue deployment and the upper solid line on the green deployment depicts that when the blue deployment was getting 70 percent of the traffic, the green deployment was getting 30 percent of the traffic. Similarly, the lower dotted line on the blue deployment and the lower solid line on the green deployment depicts that, eventually, 100 percent of traffic was shifted to the green deployment (the newer version of the application).

Again, the question arises as to how this routing of traffic happens. The answer is that it is done using service meshes like Linkerd, Istio, etc.

![](images/606829_1_En_4_Chapter/606829_1_En_4_Fig24_HTML.jpg)

A flow diagram. The users lead to the service. The dashed lines from the service lead to deployment v 1 with labels via 70% and 0%. The solid lines lead to deployment v 2 with labels via 30% and 100%. The labels include the app and version.

Figure 4-24

Canary deployment strategy

Trivia

The word *canary* originated from the bird. Canaries are a species of bird that is very sensitive to gases. That’s why, in the past, in many countries, they were used as an early warning system for harmful gases like carbon monoxide (CO) and methane (CH4).

#### What Are the Advantages and Disadvantages of Canary Deployment?

The main advantage of the canary deployment strategy is that it minimizes the resource utilization spike during the deployment.

One disadvantage of canary deployment is that there is always the possibility that for the same user, the first request can go to the newer version of the application, and the second request can go to the older version of the application (or vice versa). This needs to be mitigated when using canary deployment. A commonly used solution to mitigate this issue is to set the session affinity in the specification of the service.

#### What Is the Difference Between a Canary Release and a Canary Deployment?

A canary release is just an early build of the application, done by splitting the development branches and stable branches of the application. A canary release is a common practice in open-source projects. Projects publish the canary version of their application or product to let some tech-savvy or power users use it and provide feedback.

A canary deployment means deploying your application using a canary deployment strategy, which means initially opening the newer version of the application to only a small set of users.

### How Do You Deploy a Feature with Zero Downtime in Kubernetes?

One way to do this, which is built into the Kubernetes framework, is by using the `RollingUpdate` deployment strategy while specifying `.spec.strategy.rollingUpdate.maxUnavailable` and `.spec.strategy.rollingUpdate.maxSurge` values so that at any point in time there is at least a certain number of pods that are up and running.

Using explicitly designed deployment strategies like blue-green deployment and canary deployment is another way to accomplish this.

## Summary

Workload resources are Kubernetes objects that either run an application or, in some way, support running an application. There are a couple of built-in Kubernetes workload resources such as `Deployment`, `ReplicaSet`, `StatefulSet`, `DaemonSet`, `Job`, and `CronJob`.

`DaemonSet` allows us to run a certain pod on every node that gets created in a Kubernetes cluster. `StatefulSet` allows us to run and manage stateful applications. The similarity between `StatefulSet` and `Deployment` is that they both handle the management of pods with identical container specifications. But unlike a deployment, `StatefulSet` provides guarantees about the ordering and uniqueness of these pods. `ReplicaSet` is used to maintain a stable number of running pods; it guarantees the availability of a specified number of running pods. A `ReplicaSet` object is automatically created when a `Deployment` object is created.

`Deployment` is the workload resource that will run your production application. Using the `Deployment` object, you describe the desired state of your application, and then at runtime, the deployment controller will make sure that the actual state matches the desired state. A Deployment’s Rollout is nothing but either you are creating a new deployment or you are updating an existing deployment. And whenever a Deployment Rollout is triggered, a Deployment Revision is created.

There are two built-in deployment strategies that can be specified using the `.spec.strategy.type` field of the deployment template: `RollingUpdate` and `Recreate`. Using the `RollingUpdate` deployment strategy, you can perform a deployment without any downtime. There are two explicitly designed deployment strategies: blue-green and canary.

In the next chapter, we will discuss the Kubernetes objects that are used to create a secure cluster. `Namespace` is an important Kubernetes object when it comes to creating a secure cluster.

# 5. Objects Important For A Secure Kubernetes Cluster

After building a solid foundation of Kubernetes workload resources such as `Deployment`, `ReplicaSet`, etc., in the previous chapter, in this chapter we will start our discussion of objects that are important for creating a secure Kubernetes cluster.

We will start by learning about `Job` and `CronJob` objects, which are used to run end-of-day security checks in applications or clusters. We will answer a range of questions about jobs, such as how to create parallel and nonparallel jobs, how they are different, and how to control the maximum time a job can keep running and the maximum number of attempts to restart a job.

Next, you will learn how to create a secure cluster by using Namespaces. Again, I will answer a range of important questions on namespaces, like how can you make sure that a particular object gets created in a particular namespace, and what happens to objects present in a namespace when the namespace gets deleted? We will go through the list of namespaces present by default in every Kubernetes cluster and their purpose.

Next, we will start exploring the filtering, selection, and tagging features of Kubernetes. We will determine the importance of Labels and Label Selectors in a Kubernetes cluster and how they can be used to select and filter objects. You will understand what annotations are and how they are different from labels. You will also see how to uniquely identify objects in the Kubernetes cluster.

Finally, I will close our discussion in this chapter by discussing access control in Kubernetes. You will learn about three admission control mechanisms in Kubernetes: authentication, authorization, and admission control. We will describe each of them in detail.

Let’s begin!

## Jobs: Seeing the Task to Completion

In this section, we will go through concepts related to jobs and cron jobs.

### What Is a Job in Kubernetes?

A job is an important Kubernetes workload resource that is used to perform a task. The distinguishing feature of the `Job` object is that the job controller ensures that the job is completed successfully. Therefore, jobs are extensively used for running end-of-day security checks in applications or clusters.

When a job is created, the job controller creates one or more pods and ensures that the pods terminate successfully. As the pods terminate, the job controller tracks how many pods completed their tasks successfully. The job is marked as complete once the desired number of successful completions is reached.

Jobs are broadly classified into two types: nonparallel jobs and parallel jobs. A nonparallel job is one in which only one pod is created to run the task of the job. A parallel job is one in which more than one pod is created for running the task of the job.

### How Do Jobs Differ from Other Workload Resources?

Jobs differ from other workload resources in that they are used for tasks that should run to completion. The job is to do a bounded or delimited task.

### Can You Use a Job to Run Multiple Pods in Parallel?

Yes, you can use a job to run multiple pods in parallel. This can be done using the `parallelism` field of the job template/specification.

### Where Can a Kubernetes Job Be Used?

Configuring a job to reliably run a pod to completion is a simple use case for the job. The job controller will start a new pod if the first pod crashes or gets deleted. If the node on which the pod was running gets deleted, the job controller will know that the job has not been completed, so the job controller will schedule a new pod (of the job) on a different working node.

There can be many real-time use cases for the job, like doing some sort of disc file cleanup after the end of the day or doing some sort of database table cleanup after running a process. Most commonly, Kubernetes jobs are used for batch processing.

### What Are Alternatives to Kubernetes Jobs?

The only Kubernetes object that closely resembles features provided by jobs is `ReplicaSet`.

The `ReplicaSet` controller ensures that all pods managed by it are always running, similar to how a job controller ensures that all pods of the job run and then terminate successfully at the end. A job controller will not restart the pods if the overall task is completed, while a `ReplicaSet` controller’s job is to make sure that a set of pods is always up and running.

### What Is a Simple Nonparallel Job Object?

Listing [5-1](#606829_1_En_5_Chapter.xhtml#PC1) shows the specification for a simple nonparallel job.

```
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-hello
spec:
template:
spec:
containers:
- name: ha-nginx-job-hello-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "echo hello from ha-nginx-job-hello"
restartPolicy: Never
backoffLimit: 2
Listing 5-1
A Simple Nonparallel Job Object
```

The following is a detailed description of the fields in Listing [5-1](#606829_1_En_5_Chapter.xhtml#PC1):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Job` in this case.

*   The `metadata.name` field is used to specify the name of this job, which is `ha-nginx-job-hello` in this case.

*   The `spec.template` field is used to specify the pod template. In this case, we are using an nginx image to execute a command in the pod created by the job.

*   The `spec.template.spec.restartPolicy` field is used to specify the restart policy for the pod.

*   The `spec.backoffLimit` field is used to specify the back-off limit for the job.

You can put the template/specification code shown in Listing [5-1](#606829_1_En_5_Chapter.xhtml#PC1) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that job was successfully created and completed, as shown in Figure [5-1](#606829_1_En_5_Chapter.xhtml#Fig1):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig1_HTML.jpg)

A screenshot has a snippet of a 9-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get jobs, and h a n g i n x job hello x 165 c, among others that return the name, completions, duration, age, ready, status, and restarts.

Figure 5-1

Execution logs depicting the successful completion of the job

*   `kubectl get jobs`

*   `kubectl get pods`

*   `kubectl logs job/ha-nginx-job-hello`

#### What Is restartPolicy in the Job Object?

The `spec.template.spec.restartPolicy` field specifies whether the pod of the job should be restarted. This is the same field that was discussed in Chapter [3](#606829_1_En_3_Chapter.xhtml). As opposed to a pod object, in the case of a `Job` object, the `restartPolicy` can have only two possible values: `Never` and `OnFailure`.

### How Do You Specify How Many Tries the Job Controller Should Make to Finish the Job?

The `spec.backoffLimit` field specifies how many times the job controller should try to restart the pod before marking the job as failed. After the `backoffLimit` threshold is reached, the job controller will not attempt to restart the job’s pod.

```
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-backofflimit
spec:
template:
spec:
containers:
- name: ha-nginx-job-backofflimit-c-1
image: nginx:1.10.1
command:
- "/bin/basher"
- "-c"
- "echo hello from ha-nginx-job-backofflimit"
restartPolicy: Never
backoffLimit: 3
Listing 5-2
A Job Object with backoffLimit
```

Listing [5-2](#606829_1_En_5_Chapter.xhtml#PC2) is an example of a `Job` object with a `backoffLimit`, and that is set to a value of 3\. This means that once the first pod of the job has failed, the job controller will make three attempts to run this job again, before marking the job as failed. From the number of pods perspective, this means that in the event of job failure, a total of four pods would be created by the job controller. And since in the job object we have specified a wrong command—`/bin/basher`—this job would fail.

You can put the template/specification code shown in Listing [5-2](#606829_1_En_5_Chapter.xhtml#PC2) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the job controller created a total of four pod objects while trying to restart the job, as shown in Figure [5-2](#606829_1_En_5_Chapter.xhtml#Fig2):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig2_HTML.jpg)

A screenshot has a snippet of a 10-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get jobs, and h a n g i n x job backoff limit, among others that return the name, completions, duration, age, ready, and status as start error.

Figure 5-2

Execution logs depicting three attempts to restart the job

*   `kubectl get jobs`

*   `kubectl get pods`

### How Do You Specify the Maximum Time for Which a Job Should Run?

You may run into a situation where you do not want the job to run endlessly, and you may want to set a threshold time. In such scenarios, you can use the `spec.activeDeadlineSeconds` field of the job specification. This field lets you define the maximum time for which a job should run, and once that time ends, the job controller will kill all the pods of the job.

This setting is applicable at the job level, and therefore the amount of time is also calculated at the job level and not at the pod level.

Note

If you have specified both `spec.backoffLimit` and `spec.activeDeadlineSeconds`, then `spec.activeDeadlineSeconds` will take precedence. This means that if the `activeDeadlineSeconds` has elapsed, then the job will be marked as failed even if the `backoffLimit` has not been reached.

```
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-activedeadlineseconds
spec:
template:
spec:
containers:
- name: ha-nginx-job-activedeadlineseconds-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; sleep 10; date;"
restartPolicy: Never
backoffLimit: 3
activeDeadlineSeconds: 5
Listing 5-3
A Job Object with activeDeadlineSeconds
```

Listing [5-3](#606829_1_En_5_Chapter.xhtml#PC3) is an example of a `Job` object with `activeDeadlineSeconds`, which is set to a value of 5\. This means this job will run for only 5 seconds, and once that time has elapsed, the job controller will mark this job as failed, and the reason for the failure will be `DeadlineExceeded`. Now, since in the container command we have configured a sleep time of 10 seconds, this job will fail.

You can put the template/specification code shown in Listing [5-3](#606829_1_En_5_Chapter.xhtml#PC3) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the job failed because of the `DeadlineExceeded` reason, as shown in Figure [5-3](#606829_1_En_5_Chapter.xhtml#Fig3):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig3_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell, kubec t l get jobs, and h a n g i n x job active deadline seconds, among others that return no resources found in default namespace with conditions and deadline exceeded, among others.

Figure 5-3

Execution logs depicting that the pod failed due to deadline exceeded error

*   `kubectl get jobs`

*   `kubectl get pods`

*   `kubectl get job ha-nginx-job-activedeadlineseconds -o jsonpath={.status}`

### How Do You Delete a Job?

To delete a job, you can use the `kubectl delete job <<<<<JOB_NAME>>>>>` command, as shown in Figure [5-4](#606829_1_En_5_Chapter.xhtml#Fig4).

Additionally, notice that once the job object is deleted, the corresponding pod object also gets deleted.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig4_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell, kubec t l get jobs, h a n g i n x job hello, kubec t l get pods, and delete job h a n g i n x job hello, among others that return job dot batch h a n g i n x job hello within double quotes deleted.

Figure 5-4

Execution logs depicting the successful deletion of the job

### What Are Parallel Jobs?

Parallel jobs are those in which multiple pods are scheduled to complete the task specified by the job object. Parallel jobs are in contrast with nonparallel jobs, in which only one pod is scheduled. Parallel jobs can be used for many use cases, such as performing big and complex tasks faster.

You can create a parallel job by specifying the `spec.parallelism` and `spec.completions` fields in a normal job object. The `spec.parallelism` field specifies how many parallel pods should be created to perform the task specified by the job. The `spec.completions` field (completion count) specifies how many pods should terminate successfully to consider the job successful.

If you do not specify anything for `spec.completions`, then the same value as `spec.parallelism` will be used.

You can specify both `parallelism` and `completions` and have your task broken down into smaller parts so that each pod will do part of the task, and once all pods have finished, the task will be finished, and hence the job will be considered successfully finished.

#### How Do You Identify a Parallel Job Template?

If the job template has either the `spec.parallelism` or `spec.completions` field specified, then it means that this is a template of a parallel job. And if none of these fields is specified, then it means this is a template of a nonparallel job.

#### Can You Explain a Parallel Job Object with Only the Parallelism Property?

Listing [5-4](#606829_1_En_5_Chapter.xhtml#PC4) shows a parallel job object with a value for only the `spec.parallelism` field defined. This means that whatever is the value defined for the `spec.parallelism` field, the same value will be applicable for the `spec.completions` field as well.

```
apiVersion: batch/v1
kind: Job
metadata:
name: ha-nginx-job-parallel
spec:
parallelism: 3
template:
spec:
containers:
- name: ha-nginx-job-parallel-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; echo hello from ha-nginx-job-parallel"
restartPolicy: Never
backoffLimit: 2
Listing 5-4
A Parallel Job Object with Only Parallelism Defined
```

You can put the template/specification code shown in Listing [5-4](#606829_1_En_5_Chapter.xhtml#PC4) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the job created three pods and that all three pods were completed successfully, as shown in Figure [5-5](#606829_1_En_5_Chapter.xhtml#Fig5):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig5_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell, kubec t l get jobs, and h a n g i n x job parallel, among others that return the name, completions, duration, age, ready, and status as completed.

Figure 5-5

Execution logs depicting a parallel job

*   `kubectl get jobs`

*   `kubectl get pods`

Additionally, you can use the following commands and check the pod logs to ensure that each pod executed the command specified in the job template, as shown in Figure [5-6](#606829_1_En_5_Chapter.xhtml#Fig6). Notice that these logs reconcile with the Linux command we specified in the job object: `"date; echo hello from ha-nginx-job-parallel"`.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig6_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell and kubec t l logs pod slash h a n g i n x job parallel 552 b f, among others that return hello from h a n g i n x job parallel.

Figure 5-6

Execution logs depicting logs generated by job run

*   `kubectl logs pod/ha-nginx-job-parallel-552bf`

*   `kubectl logs pod/ha-nginx-job-parallel-mxssb`

*   `kubectl logs pod/ha-nginx-job-parallel-z4qfj`

Furthermore, you can use the `kubectl describe job` `ha-nginx-job-parallel` command to check the job status and verify that three pods were created and completed successfully, as shown in Figure [5-7](#606829_1_En_5_Chapter.xhtml#Fig7).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig7_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of name, namespace, selector, labels, annotations, parallelism, completions, completion mode, start time, completed at, and duration, among others that highlight pod statuses as 3 succeeded.

Figure 5-7

Execution logs depicting three pods that were created for the job

#### Can You Explain a Parallel Job Object with Both Parallelism and Completion Properties?

Listing [5-5](#606829_1_En_5_Chapter.xhtml#PC5) shows a parallel job object with both the `spec.parallelism` and `spec.completions` values defined. The parallelism value is defined as 4, and the completion count is defined as 2\. From the number of pods perspective, this means the following:

*   Theoretically, four pods will get created for this job.

*   But practically, it is possible that only two pods get created for this job. This is because the completion count is 2, so it is possible that the job will be completed by the first two pods and the job controller will never have the opportunity to create the third and fourth pods.

    ```
    apiVersion: batch/v1
    kind: Job
    metadata:
    name: ha-nginx-job-parallel-completion
    spec:
    completions: 2
    parallelism: 4
    template:
    spec:
    containers:
    - name: ha-nginx-job-parallel-completion-c-1
    image: nginx:1.10.1
    command:
    - "/bin/bash"
    - "-c"
    - "date; echo hello from ha-nginx-job-parallel-completion"
    restartPolicy: Never
    backoffLimit: 2
    Listing 5-5
    A Parallel Job Object with Both Parallelism and Completion Count Defined
    ```

You can put the template/specification code shown in Listing [5-5](#606829_1_En_5_Chapter.xhtml#PC5) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the job created only two pods and both terminated successfully, as shown in Figure [5-8](#606829_1_En_5_Chapter.xhtml#Fig8).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig8_HTML.jpg)

A screenshot has a snippet of a 7-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get jobs, kubec t l get pods, and h a n g i n x job parallel completion, among others that return the name, completions, duration, age, ready, and status as completed.

Figure 5-8

Execution logs depicting a parallel job

*   `kubectl get jobs`

*   `kubectl get pods`

Additionally, you can use the following commands and check the pod logs to ensure that each pod executed the command specified in the job template, as shown in Figure [5-9](#606829_1_En_5_Chapter.xhtml#Fig9). Notice that these logs reconcile with the Linux command that we specified in the job object: `"date; echo hello from ha-nginx-job-parallel-completion"`.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig9_HTML.jpg)

A screenshot has a snippet of a 9-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l logs pod slash h a n g i n x job parallel completion b 8 j g s, among others that return hello from h a n g i n x job parallel completion.

Figure 5-9

Execution logs depicting the logs generated by the job run

*   `kubectl logs pod/ ha-nginx-job-parallel-completion-b8jgs`

*   `kubectl logs pod/ ha-nginx-job-parallel-completion-sn8kz`

Furthermore, you can use the `kubectl describe` `job ha-nginx-job-parallel-completion` command to check the job status and verify that the job indeed created only two pods, as shown in Figure [5-10](#606829_1_En_5_Chapter.xhtml#Fig10).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig10_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of name, namespace, selector, labels, annotations, parallelism, completions, completion mode, start time, completed at, and duration, among others that highlight pod statuses as 2 succeeded.

Figure 5-10

Execution logs depicting two pods got created for the job

### What Is a Cron Job?

Kubernetes’ cron job is similar to Java’s quartz job or Linux’s cron job. They all serve the same purpose: scheduling a certain job to get executed at a certain time. Commonly, all these types of jobs are used for batch processing and reporting purposes. All end-of-day jobs are usually some types of cron job.

The cron job internally uses the template of a normal job, except that it adds more scheduling-related parameters. Listing [5-6](#606829_1_En_5_Chapter.xhtml#PC6) is a simple cron job template that will trigger a job run every minute.

```
apiVersion: batch/v1
kind: CronJob
metadata:
name: ha-nginx-cronjob
spec:
schedule: "* * * * *"
jobTemplate:
spec:
template:
spec:
containers:
- name: ha-nginx-cronjob-c-1
image: nginx:1.10.1
command:
- "/bin/bash"
- "-c"
- "date; echo hello from ha-nginx-cronjob"
restartPolicy: Never
Listing 5-6
A Simple Cron Job
```

You can put the template/specification code shown in Listing [5-6](#606829_1_En_5_Chapter.xhtml#PC6) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the cron job was created successfully and it is creating new pods for running the task specified in the cron job, as shown in Figure [5-11](#606829_1_En_5_Chapter.xhtml#Fig11).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig11_HTML.jpg)

A screenshot has a snippet of a 9-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get cron jobs, kubec t l get pods, and h a n g i n x cron job, among others that return the name, schedule, suspend, active, last schedule, age, ready, and 2 statuses as completed and 1 pending.

Figure 5-11

Execution logs depicting the cron job and the corresponding pods

*   `kubectl get cronjobs`

*   `kubectl get pods`

Additionally, you can use the following commands and check the pod logs to ensure that each pod executed the command specified in the cron job template. Notice in the logs shown in Figure [5-12](#606829_1_En_5_Chapter.xhtml#Fig12) that these were executed at a gap of 1 minute, which is in line with the job schedule we specified in the cron job. Additionally, notice that these logs reconcile with the Linux command we specified in the job object: `"date; echo hello from ha-nginx-cronjob"`.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig12_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell, kubec t l get pods, kubec t l logs pod slash h a n g i n x cron job, and h a n g i n x cron job, among others that return name, ready, status, restarts, age, and hello from h a n g i n x cron job.

Figure 5-12

Execution logs depicting the logs generated by the job run

*   `kubectl logs pod/<<POD_NAME>>`

*   `kubectl logs pod/<<POD_NAME>>`

### How Do You Delete a Cron Job?

To delete a cron job, you can use the `kubectl delete cronjob <<<<<CRON_JOB_NAME>>>>>` command, as shown in Figure [5-13](#606829_1_En_5_Chapter.xhtml#Fig13).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig13_HTML.jpg)

A screenshot has a snippet of an 8-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get cron jobs, h a n g i n x cron job, and kubec t l delete cron job h a n g i n x cron job, among others that return cron job dot batch h a n g i n x cron job within double quotes deleted.

Figure 5-13

Execution logs depicting the successful deletion of the cron job

### What Happens If a Cron Job Is Already Running and It Is Time for the Next Job?

Suppose you have scheduled a cron job to run every hour and the job from the previous hour is still running. In this scenario, by default, the job controller will trigger the execution of the next job.

However, to control this behavior, you can use the `.spec.concurrencyPolicy` property of the cron job template. There are three possible values to this field.

*   *Allow*: This is the default value and means the next job run will get triggered as scheduled.

*   *Forbid*: This means that if the previous job is running over, the next job run will not get triggered.

*   *Replace*: This means that if the previous job is running over, then it will get replaced by the next job run.

### How Do You Control the History of Cron Job Execution?

If you want to control the history of cron job execution, you can use the `.spec.successfulJobsHistoryLimit` and `.spec.failedJobsHistoryLimit` fields.

The former controls the history of successful cron job executions, while the latter controls the history of failed cron job executions. The default values for them are 3 and 1, and if you set them to 0, then it means that you do not want to keep any history.

## Namespaces: Virtual Clusters Within Kubernetes Clusters

In this section, we will go through several concepts related to namespaces.

### What Is a Namespace?

Simply put, namespaces are just virtual clusters within a Kubernetes cluster.

Suppose you have a big box inside which you want to keep many objects that are in either solid or liquid form. Now, you want to ensure that if liquid spills, it doesn’t spoil other objects in the box. So, you decide to put all liquid objects in one box and all solid objects in another box, or a totally different box for each object. Now, with Kubernetes in perspective, think of the big box as a Kubernetes cluster and the small boxes as Kubernetes namespaces.

There are multiple approaches to how you can create logical namespaces in Kubernetes. But the most common approach is to have a separate namespace for each application.

Namespaces are a great way to set resource quotas and limit resource usage because they can be defined at the namespace level and are applicable to all the resources running within that namespace.

### Can You Have Multiple Objects with the Same Name in One Namespace?

No, you cannot have multiple objects with the same name in one namespace. Within a namespace, all objects should have the different names. Objects in two different namespaces can have the same names.

### How Do You Create a New Namespace?

In Kubernetes, a namespace is one more kind of object, so you can create a namespace using its template/specification file. Listing [5-7](#606829_1_En_5_Chapter.xhtml#PC7) shows the specification for a simple namespace object.

```
apiVersion: v1
kind: Namespace
metadata:
name: ha-namespace-n1
labels:
ktype: ha-namespace
Listing 5-7
A Namespace Object
```

The following is a detailed description of the fields mentioned in Listing [5-7](#606829_1_En_5_Chapter.xhtml#PC7):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Namespace` in this case.

*   The `metadata.name` field is used to specify the name of this namespace, which is `ha-namespace-n1` in this case.

*   The `metadata.label` field is used to associate labels with the namespace. In this case, we have associated the `ktype=ha-namespace` label.

You can put the template/specification code shown in Listing [5-7](#606829_1_En_5_Chapter.xhtml#PC7) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the following command to check that the namespace is created successfully, as shown in Figure [5-14](#606829_1_En_5_Chapter.xhtml#Fig14):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig14_HTML.jpg)

A screenshot has a snippet of a 4-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get n s h a namespace n 1 that returns the name, status, and age.

Figure 5-14

Execution logs depicting the successful creation of a new namespace

*   `kubectl get ns ha-namespace-n1`

### How Do You Create an Object in a Particular Namespace?

To create an object in a particular namespace, you can use the `metadata.namespace` field to specify the name of the namespace. Please note that before you use this field, you need to ensure that the namespace exists. Listing [5-8](#606829_1_En_5_Chapter.xhtml#PC8) shows a pod object that will get created in the `ha-namespace-n1` namespace, which we created in Listing [5-7](#606829_1_En_5_Chapter.xhtml#PC7).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-namespace-pod
namespace: ha-namespace-n1
labels:
app: ha-nginx-p
spec:
containers:
- name: ha-namespace-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 5-8
A Pod Object with a User-Defined Namespace
```

You can put the template/specification code shown in Listing [5-8](#606829_1_En_5_Chapter.xhtml#PC8) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the following commands to check that the pod was created in the specified namespace, as shown in Figure [5-15](#606829_1_En_5_Chapter.xhtml#Fig15):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig15_HTML.jpg)

A screenshot has a snippet of a 9-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get pods hyphen hyphen namespace = h a namespace n 1, and kubec t l get pod hyphen hyphen all namespace hyphen o j son, among others that return the name, ready, status, restarts, and age.

Figure 5-15

Execution logs depicting that the pod got created in the specified namespace

*   `kubectl get pods --namespace=ha-namespace-n1`

*   `kubectl get pod --all-namespaces -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Namespace name: " + .metadata.namespace' | grep ha-`

### How Do You Delete a Namespace?

To delete a namespace, you can use the `kubectl delete namespace <<<<<NAMESPACE_NAME>>>>>` command.

#### What Happens to the Resources of the Namespace After the Namespace Is Deleted?

This is an interesting question, and the answer is that those resources will be automatically deleted by Kubernetes.

Suppose you have a pod created in a user-defined namespace and later you delete the namespace. Once the namespace is deleted, Kubernetes will automatically trigger the deletion of that pod. In Figure [5-16](#606829_1_En_5_Chapter.xhtml#Fig16), you can see that the pod `ha-namespace-pod` was part of the namespace `ha-namespace-n1`, and as soon as that namespace was deleted, the pod was also automatically deleted without any explicit action from the user.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig16_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell, kubec t l get n s h a namespace n 1, and kubec t l delete namespace h a namespace n 1, among others that returns namespace h a namespace n 1 within double quotes deleted.

Figure 5-16

Execution logs depicting the automatic deletion of a pod once the namespace was deleted

### How Can You List All the Namespaces?

You can list all the namespaces using the following commands:

*   `kubectl get namespaces`

*   `kubectl get ns`

Furthermore, if you want to check whether a particular namespace exists, then you can use the `kubectl get ns <<<<<NAMESPACE_NAME>>>>>` command. In Figure [5-17](#606829_1_En_5_Chapter.xhtml#Fig17), you can see that if a namespace doesn’t exist, then you get an error.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig17_HTML.jpg)

A screenshot has a snippet of a 6-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get n s ha namespace n 1, and kubec t l get n s h a namespace n 2, among others that returns error from server, not found, namespaces h a namespace n 2 within double quotes not found.

Figure 5-17

Execution logs depicting an error when a namespace is not found

### Which Namespaces Are by Default Present in the Kubernetes System?

There are four namespaces that are present by default in the Kubernetes system: `default`, `kube-public`, `kube-node-lease`, and `kube-system.`

The `default` namespace is the namespace that gets applied if you do not specify any particular namespace while creating the Kubernetes object. So, if you are creating an object without specifying any namespace, it will get created in the `default` namespace.

The `kube-public` namespace is the public namespace, which is open to everyone who is accessing the cluster, and objects in this namespace can be viewed even without any authentication. Ideally, you should never create your application resources in this namespace.

The `kube-node-lease` namespace is used by Kubernetes to create leased objects. Ideally, you should never create your application resources in this namespace.

The `kube-system` namespace is used by Kubernetes for creating Kubernetes internal objects. Ideally, you should never create your application resources in this namespace.

#### Should You Always Create Objects in the Default Namespace?

The correct answer to this question is “It depends.” If you are working in a local development environment or an R&D environment, then there is no harm in creating all objects in the same namespace. But as soon as you move to a client testing environment or a production environment, you should have a namespace design in place to segregate and better manage Kubernetes resources.

#### When Should You Consider Creating a New Namespace?

The easy answer is that if you’re in a client-testing or production environment, you should use namespaces to segregate and manage Kubernetes objects.

The harder part of this question is deciding how many namespaces you should create and how you should divide objects among those namespaces. The answer to this question is “It depends.” It will depend on how your overall application ecosystem is designed. Some architects choose to create namespaces per team; some choose to create namespaces per project; some choose to create namespaces per application; and some choose to create namespaces per environment. All are correct in their own ways. So, there is no direct answer to this question, and it can be answered only once all the details of the application ecosystem are known.

But the clear disadvantage of working with the default or only one namespace is that you cannot take advantage of distributing resources based on a defined strategy and implementing resource quotas and limits.

### Do All Kubernetes Resources Fall Under Some Namespace?

No, not all Kubernetes resources fall under some namespace. Some high-level objects, such as nodes and persistent volumes, do not fall under any category. All low-level objects such as pods, jobs, cron jobs, services, etc., fall under some namespace.

#### How to Check Which Resources Are in a Namespace And Which Are Not?

You can use the following commands to list the objects that fall under a namespace and that do not fall under a namespace:

*   `kubectl api-resources --namespaced=true`

*   `kubectl api-resources --namespaced=false`

The first command will list those resources that fall under a namespace, and the second command will list those resources that do not fall under a namespace.

In Figure [5-18](#606829_1_En_5_Chapter.xhtml#Fig18) you can see that objects such as nodes, namespaces, persistent volumes, etc., do not fall under any namespace.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig18_HTML.jpg)

A screenshot has a snippet of a 6-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l a p i resources hyphen hyphen namespace d = false that returns 4 rows of data under name, short names, and A P I version.

Figure 5-18

Execution logs depicting the objects that do not fall under a namespace

### How Can You Explicitly Set the Default Namespace?

To explicitly set the default namespace, you can use the `kubectl config set-context --current --namespace=<<<NAMESPACE_NAME>>>` command. Let’s see that in action.

First, execute the `kubectl get pods --namespace=ha-namespace-n1` command and verify that there are no pods present in the `ha-namespace-n1` namespace, as shown in Figure [5-19](#606829_1_En_5_Chapter.xhtml#Fig19).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig19_HTML.jpg)

A screenshot has a snippet of a 4-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen n = h a namespace n 1 that returns no resources found in h a namespace n 1 namespace.

Figure 5-19

Execution logs depicting that no pod is present in the specified namespace

Next, using the following commands, set the default namespace as `ha-namespace-n1` and verify that the default namespace is set correctly, as shown in Figure [5-20](#606829_1_En_5_Chapter.xhtml#Fig20).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig20_HTML.jpg)

A screenshot has a snippet of a 10-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l config view hyphen hyphen minify pipe g rep namespace, and kubec t l config set context hyphen hyphen current, among others that return namespace as default and ha namespace n 1.

Figure 5-20

Execution logs depicting the successfully setting of the default namespace

*   `kubectl config view --minify | grep namespace`

*   `kubectl config set-context --current --namespace=ha-namespace-n1`

*   `kubectl config view --minify | grep namespace`

Next, create a pod without explicitly setting the namespace, as shown in Figure [5-21](#606829_1_En_5_Chapter.xhtml#Fig21).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig21_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell and cat pod dot y a m l that return the a p i version, kind, metadata, name, labels, app, version, spec, and containers, among others.

Figure 5-21

Execution logs depicting the successful creation of a pod, without explicitly setting the namespace

Next, execute the `kubectl get pods --namespace=ha-namespace-n1` command again and verify that the newly created pod got created in the `ha-namespace-n1` namespace, as shown in Figure [5-22](#606829_1_En_5_Chapter.xhtml#Fig22).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig22_HTML.jpg)

A screenshot has a snippet of a 5-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen hyphen namespace = h a namespace n 1 that return the name, ready, status, restarts, and age.

Figure 5-22

Execution logs depicting that the pod was successfully created in the default namespace

Lastly, to switch back to the default namespace, you can use the `kubectl config set-context --current --namespace=default` command, as shown in Figure [5-23](#606829_1_En_5_Chapter.xhtml#Fig23).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig23_HTML.jpg)

A screenshot has a snippet of a 10-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l config view hyphen hyphen minify pipe g rep namespace, and kubec t l config set context hyphen hyphen current, among others that return namespace as ha namespace n 1 and default.

Figure 5-23

Execution logs depicting the default namespace switch

## Labels and Label Selectors: All About Filtering and Selection

In this section, we will go through several questions and concepts related to labels and label selectors. You will also understand how the object name and object UID are different from labels, and what an annotation is in Kubernetes.

### What Are Object Names and Object UIDs?

Before we discuss labels and label selectors, let’s take a look at the object Name and object UID, which provide a unique identity to the object. Each object in a Kubernetes cluster will have a name and a UID.

The object’s name uniquely identifies it within the same resource category and namespace. For example, if you have a pod named `ha-pod` running in your cluster, then within the same namespace you cannot have another pod with the same name. However, you can have another object with the same name, such as a job, because `Name` uniquely identifies that object in the “same resource category” within the same namespace.

The object’s UID uniquely identifies it across the cluster. UIDs are Kubernetes-generated strings. Whenever an object is created (or re-created), a new UID gets assigned to it.

The only purpose of object name and object UID is to provide objects with unique identifiers. They are not intended for filtering or selection. Labels and label selectors are used for filtering or selection.

Note

If you re-create an object using the same template/specification, it will have the same name but a different UID.

### Labels

In this section, we will go through several questions related to labels.

#### What Are Labels, and What Is Their Purpose?

Labels are used to attach key-value pairs to an object so that they can later be used for filtering, grouping, and selection. You can attach labels to all types of Kubernetes objects.

There are two ways to attach labels to objects: either you define them while creating the objects or you can modify the object to attach them later.

There are no strict rules on how you should define your labels. Based on your application design, you can choose the labels as you see fit.

#### Is There a Naming Convention for Labels?

Here are the naming conventions:

*   Both the label key and value must be less than 63 characters.

*   Both the label key and value can contain alphanumeric characters (`[a-z0-9A-Z]`), underscores (`_`), dashes (`-`), and dots (`.`).

*   The label key can be of two parts: a prefix, followed by a forward slash (/), and then an actual key, for example, `apps.abc.com/name`. And if the label key has a prefix, then the complete key must be less than 63 chararcters.

#### Do Labels Provide Uniqueness to Objects, and Can Different Objects Have the Same Label?

No, labels are not meant to provide uniqueness to objects.

Yes, different objects in the same namespace can also have the same label.

#### What Are Recommended Labels?

Recommended labels are a set of labels that `kubernetes.io` recommends every application have. Suppose your company name is ABC: then you can have the following labels:

*   `apps.abc.com/name`: This specifies the name of the application.

*   `apps.abc.com/version`: This specifies the release version of the application.

*   `apps.abc.com/environment`: This specifies the environment in which the application is being deployed.

*   `apps.abc.com/component-type`: This specifies the type of component, for example, whether this object is an in-memory cache, a front-end service, or a back-end service.

*   `apps.abc.com/deployment-type`: This specifies the deployment strategy used, for example, whether set to `RollingUpdate`, `Recreate`, `Blue-Green`, etc.

    ```
    apiVersion: v1
    kind: Pod
    metadata:
    name: ha-label-pod
    labels:
    apps.abc.com/name: ha-frontend-app
    apps.abc.com/version: 23.22.05
    apps.abc.com/environment: prod
    apps.abc.com/component-type: frontend-service
    apps.abc.com/deployment-type: rolling-update
    spec:
    containers:
    - name: ha-label-c-1
    image: nginx:1.10.1
    ports:
    - containerPort: 80
    Listing 5-9
    A Pod Object with All Recommended Labels
    ```

You can put the template/specification code shown in Listing [5-9](#606829_1_En_5_Chapter.xhtml#PC9) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the `kubectl describe pod <<<<<POD_NAME>>>>>` command to check that the pod was created with the specified recommended labels, as shown in Figure [5-24](#606829_1_En_5_Chapter.xhtml#Fig24).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig24_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of name, namespace, priority, service account, node, start time, and labels with 5 labels.

Figure 5-24

Execution logs depicting all the specified labels got successfully attached to the pod

### Label Selectors

In this section, we will go through several concepts related to label selectors.

#### What Are Label Selectors?

Label selectors are Kubernetes’ primary mechanism for filtering, grouping, and selection.

If you want to specify more than one criterion for filtering, grouping, or selection, use a comma, and the Kubernetes system will treat each comma as an `AND` condition at runtime.

There are two types of label selectors: equality-based label selectors and set-based label selectors.

#### What Is an Equality-Based Label Selector?

Equality-based label selectors are used to select based on a single value.

There are three equality-based label selectors.

*   `=`

*   `==` (can be used interchangeably with `=`)

*   `!=` (not equals)

For example, with `env==dev` or `env=dev` we are selecting the objects where the `env` key is set to the value `dev`.

#### What Is a Set-Based Label Selector?

Set-based label selector is used to select based on a range of values.

There are three equality-based label selectors.

*   `in`

*   `notin`

*   `exists`

For example, with `env in (dev,qa)`, we are selecting objects where the key `env` is set to either `dev` or `qa`.

#### What Are Field Selectors?

Using field selectors, you can select an object based on a template/specification field.

For example, if you want to select a pod based on the name, you can use the `kubectl get pods --field-selector metadata.name=ha-annotation-pod` command, as shown in Figure [5-25](#606829_1_En_5_Chapter.xhtml#Fig25).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig25_HTML.jpg)

A screenshot has a snippet of an 8-line log. It includes functions of h agrawal 7777 at cloudshell, kubec t l get pod hyphen hyphen field selector metadata dot name = h a annotation pod, and kubec t l get pods hyphen hyphen field selector metadata dot name = h a label pod that returns various data.

Figure 5-25

Execution logs depicting the pod selection based on the pod name

And, if you want to select all pods whose status is running, you can use the `kubectl get pods --field-selector status.phase=Running` command, as shown in Figure [5-26](#606829_1_En_5_Chapter.xhtml#Fig26).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig26_HTML.jpg)

A screenshot has a snippet of a 6-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen hyphen field selector status dot phase = running that returns the name, ready, status, restarts, and age.

Figure 5-26

Execution logs depicting pod selection based on pod status

#### Can You Create an Object with Labels and Demonstrate Object Selection Based on Labels?

Listing [5-10](#606829_1_En_5_Chapter.xhtml#PC10) shows the specification for a pod object having two labels associated with it: `app=ha-label-pod` and `version=v1`.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-label-pod-v1
labels:
app: ha-label-pod
version: v1
spec:
containers:
- name: ha-label-v1-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 5-10
A Pod Object with Two Labels. app=ha-label-pod and version=v1
```

Listing [5-11](#606829_1_En_5_Chapter.xhtml#PC11) shows the specification for a pod object having two labels associated with it: `app=ha-label-pod` (the same label as the pod specification of Listing [5-10](#606829_1_En_5_Chapter.xhtml#PC10)) and `version=v2` (the same label key as the pod specification of Listing [5-10](#606829_1_En_5_Chapter.xhtml#PC10) but a different value).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-label-pod-v2
labels:
app: ha-label-pod
version: v2
spec:
containers:
- name: ha-label-v2-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 5-11
A Pod Object with Two Labels. app=ha-label-pod and version=v2
```

You can put the template/specification code shown in Listings [5-10](#606829_1_En_5_Chapter.xhtml#PC10) and [5-11](#606829_1_En_5_Chapter.xhtml#PC11) in respective YAML files and execute them with the help of the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once both the objects are created, you can do the following to see how we can select pods using equality-based and set-based label selectors.

First, let’s display all the running pods along with their labels, using the `kubectl get pods --show-labels` command, as shown in Figure [5-27](#606829_1_En_5_Chapter.xhtml#Fig27).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig27_HTML.jpg)

A screenshot has a snippet of a 5-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen hyphen show labels that returns the name, ready, status, restarts, age, and labels.

Figure 5-27

Execution logs depicting all the pods with their associated labels

Next, let’s select all the pods that have the label `app=ha-label-pod` associated with them, using the `kubectl get pods -l app=ha-label-pod` command, as shown in Figure [5-28](#606829_1_En_5_Chapter.xhtml#Fig28). This is an example of an equality-based selector.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig28_HTML.jpg)

A screenshot has a snippet of a 6-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen 1 version in v 1, v 2 within quotes that returns the name, ready, status, restarts, and age.

Figure 5-28

Execution logs depicting pod selection using the equality-based label selector

Next, let’s select all the pods that have the label key as the `version` and `label` values as either `v1` or `v2`, using the `kubectl get pods -l 'version in (v1,v2)'` command, as shown in Figure [5-29](#606829_1_En_5_Chapter.xhtml#Fig29). This is an example of a set-based selector.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig29_HTML.jpg)

A screenshot has a snippet of a 6-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen 1 version in v 1, v 2 within quotes that returns the name, ready, status, restarts, and age.

Figure 5-29

Execution logs depicting the pod selected using the set-based label selector

### What Are Annotations?

In Kubernetes, annotations are used for associating random metadata with an object.

While labels serve the specific purpose of filtering and selection, annotations do not serve any specific purpose. They can be simply used to capture some information about the object. For example, if you are creating a deployment object, you can create metadata by putting the build version, branch name, commit number, release date, JIRA number, etc., as annotations.

Listing [5-12](#606829_1_En_5_Chapter.xhtml#PC12) shows a specification for a pod object with some random metadata in the form of annotation.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-annotation-pod
annotations:
chapter-number: five
section-name: labels-and-label-selectors
sub-section-name: annotation
spec:
containers:
- name: ha-annotation-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 5-12
A Pod Object with Annotation
```

You can put the template/specification code shown in Listing [5-12](#606829_1_En_5_Chapter.xhtml#PC12) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the `kubectl describe pod ha-annotation-pod` command to check those annotations got successfully added to the pod object, as shown in Figure [5-30](#606829_1_En_5_Chapter.xhtml#Fig30).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig30_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of name, namespace, priority, service account, node, start time, labels, annotations, and status.

Figure 5-30

Execution logs depicting the specified annotations got successfully attached to the pod

Using annotations, you cannot select objects in the same way as in the case of labels. But using an external JSON parsing tool like the `jq` tool, you can select objects based on annotations. You can use the following command and verify that the pod can be selected based on annotations, as shown in Figure [5-31](#606829_1_En_5_Chapter.xhtml#Fig31):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig31_HTML.jpg)

A screenshot has a snippet of a 7-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get pods hyphen hyphen output = j son pipe j q hyphen r that returns the kind, name, U I D, and status.

Figure 5-31

Execution logs depicting the pod selection based on the specified annotations

*   `kubectl get pods --output=json | jq -r '["KIND","NAME","UID","STATUS"],(.items[]|[select(.metadata.annotations["chapter-number"]="five")|.kind,.metadata.name,.metadata.uid,.status.phase])|@tsv' | column --table --separator $'\t'`

## Authentication, Authorization, and Admission Control

In this section, we will go through several questions and concepts related to access control in Kubernetes.

### How Does Access Control Work in Kubernetes?

In Kubernetes, access control works at three levels: authentication, authorization, and admission control, as shown in Figure [5-32](#606829_1_En_5_Chapter.xhtml#Fig32).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig32_HTML.jpg)

A block diagram of the Kubernetes ecosystem has the following flow, service accounts and normal users, authentication, authorization, admission control, and e t c d. Authentication, authorization, and admission control are within a layer of kube a p i server.

Figure 5-32

Access control in Kubernetes

If a request fails at any of these levels, then that request is rejected and is not processed by `kube-apiserver.` And if a request passes at all these levels, then that request is persisted in the etcd.

`kube-apiserver` can run one or more authentication, authorization, and admission control modules.

### What Is Authentication?

In this section, we will discuss how authentication works in Kubernetes.

#### How Does Authentication Work in Kubernetes?

Much like any computing system, access control in Kubernetes starts with the process of authentication. The incoming request is first authenticated to check whether the user who is making the request is a valid user. In Kubernetes, there are two types of users: a normal user and a service account user. Service accounts are managed by Kubernetes, while the normal user is just like any other user.

In the case of normal users, the user (in other words, an incoming request) can present a digital certificate that is signed by the Kubernetes cluster’s certificate authority (CA). Once the incoming request presents the certificate, two things happen.

*   The certificate is checked to see if it is signed by the cluster’s CA or the root CA. And if it is signed by either of them, then the request gets authenticated successfully.

*   The value of the common name field of the certificate will be used as the username, and that will become the user/username of that request.

In the case of service accounts, the incoming request is authenticated using the service account credentials stored as `Secrets`. Once you have created a valid service account, you can use that service account with objects inside and outside of the cluster for the purpose of authentication. If you do not create an explicit service account, then Kubernetes will create a `default` service account when you create a cluster.

The key difference between normal users and service accounts is that normal user accounts are not created and maintained by the Kubernetes system, while service accounts are created and maintained by the Kubernetes system.

#### What Happens If a Request Fails Authentication?

If a request fails authentication, an `HTTP 401 Unauthorized` response is immediately returned.

#### What Happens When You Create a Pod but Do Not Specify the Service Account?

When you create a pod but do not explicitly specify the service account, Kubernetes will attach the `default` service account to that pod, and then the authentication will be based on that `default` service account.

You can use the `kubectl get pod <<<<<POD_NAME>>>>> -o yaml` command to check the `spec.serviceAccount` field and verify that the `default` service account is attached to a pod, as shown in Figure [5-33](#606829_1_En_5_Chapter.xhtml#Fig33).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig33_HTML.jpg)

A screenshot has a snippet of a 7-line log. It includes functions of security context, sec comp profile, type, service account, service account name, termination grace period seconds, and tolerations.

Figure 5-33

Command logs depicting the service account associated with the pod

#### How Do You Create and Use a Service Account for Authentication?

You can use the following command to create a service account and verify that the service account is created successfully, as shown in Figure [5-34](#606829_1_En_5_Chapter.xhtml#Fig34):

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig34_HTML.jpg)

A screenshot has a snippet of several lines of logs. It includes functions of h agrawal 7777 at cloudshell, kubec t l get service accounts, kubec t l create service account h a service account 1, and kubec t l get service accounts that return service account slash h a service account 1 created.

Figure 5-34

Execution logs depicting the successful creation of the service account

*   `kubectl create serviceaccount ha-service-account-1`

*   `kubectl get serviceaccounts`

Once you have created the service account, to use it, you need to create a JSON Web Token (JWT) token using the `kubectl create token ha-service-account-1` command, as shown in Figure [5-35](#606829_1_En_5_Chapter.xhtml#Fig35).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig35_HTML.jpg)

A screenshot has a snippet of several lines of code. It includes functions of h agrawal 7777 at cloudshell and kubec t l create token h a service account 1 that returns a long alphanumeric code.

Figure 5-35

Execution logs depicting the successful generation of JWT

A long JWT token will get generated, as shown in Figure [5-35](#606829_1_En_5_Chapter.xhtml#Fig35), and you can use that token as a bearer token in your HTTP request header. The following is a sample HTTP header with a bearer token. Please note that the bearer token is not a Kubernetes concept; it is one of the authentication mechanisms that is part of the HTTP protocol.

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IjRLcDU3Ymxqb...
```

Since the service account is another kind of Kubernetes object, apart from the `kubectl create serviceaccount` command, you can create a service account using its template/specification file. Listing [5-13](#606829_1_En_5_Chapter.xhtml#PC14) shows a specification for creating a service account.

```
apiVersion: v1
kind: ServiceAccount
metadata:
name: ha-service-account-2
Listing 5-13
A Service Account Object
```

You can put the template/specification code shown in Listing [5-13](#606829_1_En_5_Chapter.xhtml#PC14) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the `kubectl get serviceaccounts` command to check that the service account got created successfully, as shown in Figure [5-36](#606829_1_En_5_Chapter.xhtml#Fig36).

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig36_HTML.jpg)

A screenshot has a snippet of a 6-line log. It includes functions of h agrawal 7777 at cloudshell and kubec t l get service accounts that return the name, secrets, and age of 3 accounts.

Figure 5-36

Execution logs depicting the successful creation of the service account

#### What Are Several Authentication Mechanisms?

In Kubernetes, you can authenticate incoming requests using three primary mechanisms.

*   Digital certificates

*   Bearer tokens

*   Authenticating proxy

You can configure one or all of these authentication mechanisms in your cluster, in which case each of these will authenticate the request, and if any of these passes the authentication, the request is considered successfully authenticated, and if none of these passes the authentication, the request is considered unauthenticated.

### What Is Authorization?

In this section, we will discuss how authorization works in Kubernetes. Figure [5-37](#606829_1_En_5_Chapter.xhtml#Fig37) depicts several authorization mechanisms available with Kubernetes.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig37_HTML.jpg)

A classification diagram of authorization mechanisms is divided into node, A B A C, R B A C, and web hook. A B A C and R B A C are further divided into policy file, role, cluster role, role binding, and cluster role binding.

Figure 5-37

Kubernetes authorization mechanisms

#### How Does Authorization Work in Kubernetes?

Much like any computing system, once a request is authenticated, the next step is authorization, which checks if the user is permitted to perform the specified actions. All components of the incoming request are checked for authorization, and if any of them fails, then the request is marked as unauthorized.

For authorization, certain attributes are extracted from the authenticated request, and each attribute is used during the process of authorization. But there are three things that must be present in the authenticated request: username, action (read, create, update, or delete), and object that is impacted because of the action.

Figure [5-38](#606829_1_En_5_Chapter.xhtml#Fig38) depicts the important request attributes that are validated during the process of authorization.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig38_HTML.jpg)

A block diagram of authorization attributes has a key connected to username and object I d, A P I, K 8s A P I commands, namespace, group, request path, and H T T P method with their respective descriptions and examples.

Figure 5-38

Request attributes that are used during the authorization

#### What Happens If a Request Fails Authorization?

If an authorization request fails, an `HTTP 403 Forbidden` response is immediately returned.

#### What Are Several Authorization Mechanisms?

In Kubernetes, you can check authorization using four primary mechanisms.

*   Node

*   ABAC

*   RBAC

*   Webhook

You can configure one or all of these authorization mechanisms in your cluster, in which case each of these will perform authorization, and if any of these passes the authorization, the request is considered successfully authorized, and if none of these passes the authorization, the request is considered unauthorized.

The attribute-based access control (ABAC) mechanism allows you to authorize incoming requests based on policy files. For example, if you want to provide access to Bob for objects in all namespaces, then your ABAC policy file will look like the following:

```
{
"apiVersion":"abac.authorization.kubernetes.io/v1beta1",
"kind":"Policy",
"spec":{
"user":"Bob",
"namespace":"*",
"resource":"*",
"apiGroup":"*"
}
}
```

The role-based access control (RBAC) mechanism allows you to authorize incoming requests based on defined roles. Using RBAC, you can create four types of Kubernetes objects to allow or deny access, as shown in Figure [5-37](#606829_1_En_5_Chapter.xhtml#Fig37).

### What Is Admission Control?

In this section, we will discuss how admission control works in Kubernetes.

#### How Does Admission Control Work in Kubernetes?

In Kubernetes, admission controllers are responsible for admission control. Commonly, an admission controller either mutates an incoming request (to add or remove information from the request) or validates an incoming request. But it is possible that an admission controller can both mutate and validate an incoming request. And if an admission controller is both mutating and validating an incoming request, then it will first mutate the request and then validate the request. Once the request is both successfully mutated and validated, it will be persisted to the `etcd` data store. And if the request is rejected in any way, then the request is sent back with an error message. Figure [5-39](#606829_1_En_5_Chapter.xhtml#Fig39) shows some important admission controllers in Kubernetes.

![](images/606829_1_En_5_Chapter/606829_1_En_5_Fig39_HTML.jpg)

A block diagram of Kubernetes admission controllers A C includes mutating and validating A Cs of always pull images, default storage class, limit ranger, namespace exists, and node restriction with their respective descriptions.

Figure 5-39

Kubernetes admission controllers

The purpose of admission controllers is to add another layer of access control and security on top of authentication and authorization, by not just validating the incoming request but by also mutating the incoming request to make it compliant with cluster security policies. Admission controllers are always fed a request that is already authenticated and authorized, so in that way, the checks performed by the admission controllers are the last set of checks done on the incoming request.

Like authentication and authorization, admission controllers can allow or deny an incoming request. Once the incoming request is allowed by the admission controller, it gets persisted to the etcd data store. But unlike authentication and authorization, admission controllers can also modify the incoming request.

#### How Many Types of Admission Controllers Are There?

The number of admission controllers will differ based on which Kubernetes version you are running, but there are around 35 admission controllers as of Kubernetes v1.27\. Figure [5-39](#606829_1_En_5_Chapter.xhtml#Fig39) shows a few of them that are currently active.

## Summary

A Kubernetes job allows you to perform a one-off task or job. By default, a job is always a nonparallel job. You can create a parallel job by specifying the `spec.parallelism` and `spec.completions` fields in a normal/nonparallel job object. Kubernetes’ cron job is similar to Java’s quartz job or Linux’s cron job. They all serve the same purpose: scheduling a certain job to be executed at a certain time. The cron job internally uses the template of a normal job, except that it adds more scheduling-related parameters. The primary difference between a job and a cron job is that a job gets executed immediately, while a cron job gets executed at a scheduled time.

Namespaces are nothing but virtual clusters within a Kubernetes cluster. Namespaces are a great way to set resource quotas and limits. When you delete a namespace, all objects in that namespace will be automatically deleted by Kubernetes, and the `NamespaceLifecycle` admission controller ensures that no new objects get created in the deleted namespace. There are four namespaces that are by default present in all Kubernetes clusters: `default`, `kube-public`, `kube-node-lease`, and `kube-system`.

Labels are used to attach key-value pairs to an object so that it can later be used for filtering, grouping, and selection. Labels are not meant to provide uniqueness to objects; they are meant only for filtering, grouping, and selection. Label selectors are Kubernetes’ primary mechanism for filtering, grouping, and selection. There are two types of label selectors: equality-based label selectors and set-based label selectors.

In Kubernetes, access control works at three levels: authentication, authorization, and admission control. Much like any computing system, access control in Kubernetes starts with the process of authentication and authorization. But in Kubernetes, an additional layer called *admission control* is used to modify and/or validate the incoming request. Admission controllers are used for admission control, and an admission controller will always get authenticated and authorized requests.

There are three primary mechanisms for authentication: digital certificates, bearer tokens, and an authenticating proxy. There are four primary mechanisms for authorization: Node, ABAC, RBAC, and Webhook. The number of admission controllers will differ based on which Kubernetes version you are running, but there are around 35 admission controllers as of Kubernetes v1.27.

With this chapter, we have completed our detailed discussion of the Kubernetes workload resources and other important objects. In the next chapter, we will transition to other important Kubernetes concepts: networking, storage, health checks, best practices, etc.

# 6. Networking in Kubernetes

In the past five chapters, we have built a solid foundation of the Kubernetes workload resources and related objects. We started with a detailed understanding of the two most fundamental entities of any Kubernetes cluster: the container and the pod. Then we extended those concepts and thoroughly explored key Kubernetes workload resources and other important Kubernetes objects such as namespaces, labels, selectors, etc. Starting in this chapter, we will switch gears and start our discussion of other important Kubernetes concepts such as networking, storage, health checks, best practices, etc.

In this chapter, we will have a detailed discussion of Kubernetes networking. We will start our discussion by going through some general networking concepts that will help you understand Kubernetes networking better. Then we will explore Kubernetes networking at the cluster level. You will learn how two containers interface with each other, how two pods interface with each other, and how you can expose your application to external clients.

Next, you will learn about services in Kubernetes. We will take a close look at the `Service` object and the various fields associated with it. We will discuss several types of services in Kubernetes and when to use them. I will also answer some important questions, such as how we can add session affinity to the service.

Lastly, we will discuss an important Kubernetes networking object: `Ingress`. You will see how the `Ingress` object can help consolidate all application routes into a single object. We will explore three important `Ingress` configurations: the default backend, simple fanout, and virtual hosting.

With those expectations in mind, let’s begin!

## Fundamentals of Kubernetes Networking

In this section, we will cover several concepts related to Kubernetes networking.

### Basic Computer Networking Concepts

Before we proceed any further on this topic, it is important that we discuss a few basic computer networking concepts.

#### What Is NAT?

Network address translation (NAT) means updating the IP address present in the IP packets before sending the IP packet to the next networking layer. This is usually done to associate different private IP addresses with the same public IP address before sending the request to the target server.

Suppose you have a local network that has five different physical/virtual machines, each with a different private IP address. With NAT enabled, when each of these machines makes a request to a target server outside of their local network, what will really go in the IP packet is not the IP address of that physical/virtual machine but the public IP address of this local network.

There are three types of NAT: static NAT, dynamic NAT, and port address translation. Since understanding them is not relevant to this book, we will not discuss them here.

#### What Is CIDR?

Classless Inter-Domain Routing (CIDR) is an IP address distribution methodology. The CIDR notation is `<<IP_ADDRESS>>/<<NUMBER_OF_BITS>>`.

Suppose the CIDR block is `192.168.1.0/29`. Here are the details of this example:

*   `/29` means that the first 29 bits are reserved for the network address. So, in this case, 3 bits (32 – 29 = 3) can be used for assigning IP addresses.

*   This means that eight IP addresses (2^3 = 8) can be allocated from this CIDR block.

*   But in every network, two IP addresses are always reserved. The first IP address is reserved for the network, and the last IP address is reserved for the broadcast. So, this means that a total of six IP addresses (8 – 2 = 6) will be allocated from this CIDR block.

Let’s look at another example. Say the CIDR block is `192.168.1.0/24`. Here are the details of this example:

*   `/24` means that the first 24 bits are reserved for the network address. So, in this case, 8 bits (32 – 24 = 8) can be used for assigning IP addresses.

*   This means that 256 IP addresses (2^8 = 256) can be allocated from this CIDR block.

*   But in every network, two IP addresses are always reserved, so this means a total of 254 IP addresses (256 – 2 = 254) will be allocated from this CIDR block.

#### What Is Localhost?

In networking, `localhost` means the hostname of your own machine. Any traffic directed to `localhost` is directed toward and received by the same machine. The `localhost` is synonymous with the IP address `127.0.0.1`.

#### What Is a Network Bridge?

A *network bridge* is a hardware or software device that connects one or more local networks to form a single logical network, allowing hosts from the two local networks to communicate with each other. The network bridge works on MAC addresses and is part of layer 2 of the OSI model.

To connect two local networks, the network bridge will form a table with the MAC address of each host on the local network and the corresponding bridge port with which it is connected. Figure [6-1](#606829_1_En_6_Chapter.xhtml#Fig1) shows a network bridge connecting two local networks, forming a bridging table.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig1_HTML.jpg)

A block diagram. A network bridge connects local networks 1 and 2. The network bridge includes a table with 2 columns. The column headers are port number, and MAC address.

Figure 6-1

A network bridge

### What Is Kubernetes Networking?

Networking means interfacing between two or more entities. When these entities are two computers, it is commonly known as *computer networking*. In Kubernetes, these entities are containers and pods. So primarily, Kubernetes networking is two containers within the same pod interfacing with each other, two containers in different pods interfacing with each other, and the application running inside the container being exposed outside of the cluster.

So, broadly, you can classify Kubernetes networking as follows:

*   Two containers within the same pod interfacing with each other

*   Two containers in different pods interfacing with each other

*   Exposing applications inside and outside of the cluster

#### What Is IP-per-Pod?

Every pod within a node gets a different IP address. And all containers within a pod get the same IP address as the pod. That’s because all containers within a pod share the pod’s resources, like the network namespace. This also means containers within the same pod share the same MAC address.

This model of networking in Kubernetes is known as *IP-per-pod*.

#### How Do You View a Pod from a Kubernetes Networking Perspective?

From a Kubernetes networking perspective, you can view a pod as a virtual machine because, much like a virtual machine, a pod also gets a unique IP address. This makes everything easy from a networking perspective, such as load balancing traffic between pods, service discovery between pods, etc.

#### How Does IP Allocation Happen for the Pod?

Every node has a CIDR range, and all pods get their IP address from one of the IP addresses in this CIDR range.

#### Can Two Pods Have the Same IP Address?

Two pods on the same node cannot have the same IP address, but two pods on different nodes can have the same IP address.

#### Can Two Containers Have the Same IP Address?

Yes and no. Two containers within the same pod will have the same IP address. Two containers in different pods on the same node cannot have the same IP address.

Important Recap

Every pod within the same node gets a different IP address. All containers within the same pod get the same IP address as the pod.

### What Are the Fundamental Restrictions in Kubernetes Networking?

Kubernetes imposes some fundamental networking restrictions, and all managed Kubernetes implementations need to take care of them.

*   Interfacing between two pods, whether running on the same node or a different node, can happen without NAT.

*   All node agents (such as `kubelet`, `kube-proxy`, etc.) can interface with all pods running on that node.

### How Do Two Containers Within the Same Pod Interface with Each Other?

Two containers within the same pod can interface with each other over `localhost`. Why? As discussed in the “What Is IP-per-Pod?” section, two containers running within the same pod will share pod resources such as the network namespace; therefore, all containers within the same pod will get the same IP address and hence can interface with each other over `localhost`.

Note

Two containers of the same pod cannot use the same port numbers. Since all containers share the same IP address, it is important to note that all containers must align with each other on port usage.

### How Do Two Containers, Running in Different Pods, Interface with Each Other?

Two containers, running in different pods but on the same node, can interface with each other via normal networking, like network bridges.

Internally, networking is implemented by the container runtime that runs on each node. And each container runtime will have its own networking approach, but most of them will use the Container Network Interface (CNI) plugins. The Docker container runtime uses network bridges for internal networking. Whenever you start Docker, a default network bridge is automatically created, but there is an option to specify explicitly configured network bridges.

Two pods, whether running on the same node or a different node, can also interface with each other using a Kubernetes `Service`.

### How to Expose Applications Inside and Outside of the Cluster?

You can expose an application inside and outside of the cluster using a Kubernetes service. A service is a way to group a set of pods and then expose them as a service, and then this service can be consumed from within the cluster or outside the cluster.

If your application is based on HTTP, then you can also use `Ingress` to expose your application outside of the cluster. Using `Ingress`, you can consolidate all application routes exposed via `Service`.

Figure [6-2](#606829_1_En_6_Chapter.xhtml#Fig2) gives an overview of networking in Kubernetes: how two containers interface with each other, how two pods interface with each other, how pods on different nodes can interface with each other, and how external clients can access pods.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig2_HTML.jpg)

A block diagram presents Kubernetes cluster and external clients are linked via Kubernetes services. Kubernetes cluster has nodes 1 and 2 that are linked via Kubernetes service. Node 1 has pods 1 and 2 that are linked via C N I plugins. Pod 1 has containers 1 and 2 that are linked via local host.

Figure 6-2

Networking in Kubernetes

## Service: Exposing Applications to the Outside World

In this section, we will go through several fundamental concepts related to Kubernetes `Service`.

### What Is Service, and Why Do We Need It?

Kubernetes `Service` is a way to expose an application, running on a set of pods, as a network service. A service will load balance the incoming traffic between all the pods it exposes.

Now the question is, why do we need a `Service` to expose the application? Why can’t it be simply consumed based on the hostname/IP and port of the application? The reason is that the application runs inside a pod, so if you want to directly expose the hostname/IP and port of the application, then you need to provide the hostname/IP and port of the pod inside which the application is running. But pods are ephemeral, as is their IP address, so you cannot directly provide the hostname/IP and port of the pod. This is where `Service` comes into the picture. Using `Service`, you can group a set of pods and expose them as a network service based on the service object’s name and port details.

So now the question arises: how does the `Service` select pods? What are the criteria used for pod selection? The pod selection usually happens based on the label selectors you define on the pod object. If you have a front-end service running on three pods and each of them has the label `aname=ha-app1` and in the `Service` object you have defined pod selection criteria as `aname=ha-app1`, then all three pods will be exposed (and load balanced) by that service.

Figure [6-3](#606829_1_En_6_Chapter.xhtml#Fig3) shows three pods (running in either the same node or different nodes). Two pods are of the same application (with the label as `aname= ha-app1`), one pod is of some other application (with the label as `aname= ha-app2`), and `Service` is configured to select pods with the labels as `aname= ha-app1`. Therefore, this `Service` will load balance the incoming traffic between pod 1 or pod 3.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig3_HTML.jpg)

A block diagram represents three pods with the service. The service selects pods 1 and 3 with the same application, load-balanced traffic. Pod 2 is not connected to service as it has a different application.

Figure 6-3

Pod selection by Service

### What Are Endpoints and EndpointSlice?

In Kubernetes, behind a `Service` is the concept of `Endpoints`. `Endpoints` are Kubernetes objects that list a set of endpoints (hostname/IP and port) over which the pods exposed by the `Service` can be reached.

`EndpointSlice` replaces and serves the same purpose as `Endpoints`. The problem with `Endpoints` was that a single `Endpoints` object could become very large if the service has many endpoints. The problem with a heavy `Endpoints` object is that any scaling and rollout would result in heavy traffic to update each endpoint.

#### Could There Be Multiple Endpoints for a Service?

Yes, there could be multiple `Endpoints` for a `Service`, as you can see in Figure [6-11](#606829_1_En_6_Chapter.xhtml#Fig11).

### What Are a Service Object and Pod Selection?

Listing [6-1](#606829_1_En_6_Chapter.xhtml#PC1) shows a pod object with associated labels for pod selection by `Service`. Listing [6-2](#606829_1_En_6_Chapter.xhtml#PC2) shows a `Service` object that will expose this pod as a `Service`.

```
apiVersion: v1
kind: Service
metadata:
name: ha-service
spec:
selector:
aname: ha-app1
ports:
- protocol: TCP
port: 80
targetPort: 8080
Listing 6-2
A Service Object with Label Selectors
```

```
apiVersion: v1
kind: Pod
metadata:
name: ha-service-pod-1
labels:
aname: ha-app1
spec:
containers:
- name: ha-service-c-1
image: nginx:1.10.1
ports:
- containerPort: 8080
Listing 6-1
A Pod Object with Associated Labels
```

The following is a detailed description of the fields mentioned in Listing [6-2](#606829_1_En_6_Chapter.xhtml#PC2):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Service` in this case.

*   The `metadata.name` field is used to specify the name of this `Service`, which is `ha-service` in this case.

*   The `spec.selector` field is used to specify the pod selection criteria. In this case, the label `aname=ha-app1` is specified for pod selection.

*   The `spec.ports.protocol` field is used to specify the communication protocol, which is TCP in this case.

*   The `spec.ports.port` field is used to specify the port on which this `Service` will wait for incoming requests, which is 80 in this case.

*   The `spec.ports.targetPort` field is used to specify the port to which this `Service` will redirect the incoming requests, which is 8080 in this case. This value should be the same as the `spec.containers.ports.containerPort` value specified in the pod template.

Note

By default, and commonly, the values for `spec.ports.port` and `spec.ports.targetPort` are kept the same for the sake of simplicity.

All those pods will be selected by the `Service` wherever there is a match between the `spec.selector` field of the `Service` template and the `metadata.labels` field of the `Pod` template.

You can put the template/specification code shown in Listings [6-1](#606829_1_En_6_Chapter.xhtml#PC1) and [6-2](#606829_1_En_6_Chapter.xhtml#PC2) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once both the objects are created, you can run the following commands to check that both the `Pod` and `Service` objects were successfully created, as shown in Figure [6-4](#606829_1_En_6_Chapter.xhtml#Fig4):

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig4_HTML.jpg)

A code output shows a list of pods with their names, readiness, status, restarts, and ages, as well as a list of services with names, types, cluster I Ps, external I Ps if available, and ports in a Kubernetes cluster. It presents the ages of these resources.

Figure 6-4

Execution logs depicting the successful creation of the pod and service

*   `kubectl get pods`

*   `kubectl get services`

Once this is verified, you can check the endpoints of the `Service` object using the `kubectl get endpoints ha-service` command, as shown in Figure [6-5](#606829_1_En_6_Chapter.xhtml#Fig5). This endpoint shows the IP address and port on which this `Service` will listen for incoming requests.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig5_HTML.jpg)

A code output presents the service object with its name, end points, ages, and ports in a Kubernetes cluster. The ages of these resources are also provided.

Figure 6-5

Execution logs depicting the endpoints of the service

Finally, you can use the following commands to check the IP address and port assigned to the pod and cross-verify them with the IP address and port of the endpoint. If they are matching, then it means the `Service` successfully exposed the pod. As shown in Figure [6-6](#606829_1_En_6_Chapter.xhtml#Fig6), the IP address assigned to the pod is 10.32.0.194, the port number is 8080, and they both match the IP address and port of the endpoint.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig6_HTML.jpg)

A code output shows a list of pods with their names, status, pod I Ps, external I P address, and port number in a Kubernetes cluster.

Figure 6-6

Execution logs depicting the IP address and port number of the pod

*   `kubectl get pods -o custom-columns="IP Address of Pod":.status.podIPs`

*   `kubectl get pods -o custom-columns="Port Number of Pod":.spec.containers[*].ports[*].containerPort`

#### Can the Underlying Pod IP Change and the Service Still Be Able to Expose the Pod?

Yes, that is the whole purpose of having a `Service` expose a set of pods, instead of giving the pod’s IP address and port. Recall that pods are ephemeral, and so is the pod IP.

To demonstrate this, first you can use the `kubectl get pod ha-service-pod | kubectl replace --force -f listing61.yaml` command to replace the existing pod with a new pod, as shown in Figure [6-7](#606829_1_En_6_Chapter.xhtml#Fig7).

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig7_HTML.jpg)

A code output shows a pods and services. It shows a warning that reads, autopilot set default resource requests of pod default slash ha-service-pod, as resource requests were not specified.

Figure 6-7

Execution logs depicting the replacement of the old pod by the new pod

Next, you can use the following commands to get the new pod IP, as shown in Figure [6-8](#606829_1_En_6_Chapter.xhtml#Fig8). Now compare it with the old pod IP shown in Figure [6-6](#606829_1_En_6_Chapter.xhtml#Fig6), and you will notice that the pod IPs in Figure [6-8](#606829_1_En_6_Chapter.xhtml#Fig8) and Figure [6-6](#606829_1_En_6_Chapter.xhtml#Fig6) are different. Then you can check the `Service` endpoints in Figure [6-8](#606829_1_En_6_Chapter.xhtml#Fig8), and you will notice that the endpoints have been automatically updated based on the new pod IP address. Notice that with all this, the `ClusterIP` of the service has remained unchanged.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig8_HTML.jpg)

A code output shows a list of pods with their names as well as a list of services with names, types, cluster I Ps, external I Ps, age, and ports in a Kubernetes cluster. The ages of these resources are also provided.

Figure 6-8

Execution logs depicting the new pod IP and automatically updated service endpoints

*   `kubectl get pods -o custom-columns="IP Address of Pod":.status.podIPs`

*   `kubectl get svc`

*   `kubectl get endpoints ha-service`

### What Are the Different Service Types?

There are four `Service` types you can choose from, depending on whether you want to expose your application inside the cluster or outside of the cluster.

*   `ClusterIP`

*   `NodePort`

*   `LoadBalancer`

*   `ExternalName`

With the `Service` type `NodePort`, the `Service` will get a port number from a range that is specified by the `--service-node-port-range` flag. The `NodePort Service` type is commonly used when you want to configure your own load-balancing solution. To use the `NodePort Service` type, in your `Service` template/specification, you can specify the value of the `spec.type` field as `NodePort`.

With the `Service` type `LoadBalancer`, a load balancer will be provisioned for the `Service`. You can use this `Service` type only if your cloud provider provides support for external load balancers. Once successfully provisioned and configured, all load balancing will be done by the configured load balancer and not by Kubernetes.

### What Is the ClusterIP Service?

With the `Service` type `ClusterIP`, Kubernetes assigns an IP address to the `Service` that is internal to the cluster. That’s why the `Service` type `ClusterIP` is used when you want to expose your application within the cluster and not outside of the cluster.

To use the `ClusterIP Service` type, in your `Service` template/specification, you can specify the value of the `spec.type` field as `ClusterIP`, or you can skip using this field as the default `Service` type is `ClusterIP`.

#### What Is the Purpose of the .spec.clusterIP Field?

Using the `.spec.clusterIP` field of the `Service` template, you can hard-code your own IP address, in which case Kubernetes will not assign any IP address to the `Service`.

You may want to hard-code the value of the `.spec.clusterIP` field if you already have a DNS entry pointing to a specific system/application.

#### What Is a Headless Service?

A headless `Service` is a type of Kubernetes service for which Kubernetes doesn’t specify an IP address. You can create a headless `Service` by specifying the `.spec.clusterIP` field value as `None`. See Listing [6-3](#606829_1_En_6_Chapter.xhtml#PC3).

```
apiVersion: v1
kind: Service
metadata:
name: ha-service-headless
spec:
selector:
aname: ha-app1
clusterIP: None
ports:
- protocol: TCP
port: 80
targetPort: 8080
Listing 6-3
A Headless Service Object
```

You can put the template/specification code shown in Listing [6-3](#606829_1_En_6_Chapter.xhtml#PC3) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the `kubectl get svc` command to check that the headless `Service` doesn’t have any IP address while the other two `Service` objects we created earlier have an IP address, as shown in Figure [6-9](#606829_1_En_6_Chapter.xhtml#Fig9).

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig9_HTML.jpg)

A code output shows a list of services with names, types, cluster I Ps, external I Ps, and ports in a Kubernetes cluster.

Figure 6-9

Execution logs depicting no IP address for the headless service

Please note that the headless `Service` shown in Listing [6-3](#606829_1_En_6_Chapter.xhtml#PC3) is selecting the pod from Listing [6-1](#606829_1_En_6_Chapter.xhtml#PC1), so basically both the normal `Service` (shown in Listing [6-2](#606829_1_En_6_Chapter.xhtml#PC2)) and the headless `Service` (shown in Listing [6-3](#606829_1_En_6_Chapter.xhtml#PC3)) are selecting the same pod. You can verify this by executing the following commands. Figure [6-10](#606829_1_En_6_Chapter.xhtml#Fig10) shows that both `Services` are exposing the same pod because the endpoints for both `Services` are the same.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig10_HTML.jpg)

A code output shows a list of services with names, end points, and other data in a Kubernetes cluster. It presents the ages of these resources.

Figure 6-10

Execution logs depicting normal service and headless service are exposing the same pod

The important takeaway from this demonstration is that two `Service` objects can expose the same pod.

*   `kubectl get endpoints ha-service`

*   `kubectl get endpoints ha-service-headless`

#### Why Should We Really Use a Headless Service?

To answer this question, let’s first recall the use of a normal `Service`: to expose and load balance a set of pods. Now, there might be a scenario wherein you do not want to load balance the pods; instead, you want to hit a specific pod. Headless services are for such use cases.

When you look up (`nslookup`) a normal `Service`, you get the IP address that is assigned to the `Service`. But when you look up (`nslookup`) a headless `Service`, you get the IP addresses of the pods it is exposing. To demonstrate the same, let’s create a new pod, as shown in Listing [6-4](#606829_1_En_6_Chapter.xhtml#PC4).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-service-pod-2
labels:
aname: ha-app1
spec:
containers:
- name: ha-service-c-2
image: nginx:1.10.1
ports:
- containerPort: 8080
Listing 6-4
A Second Pod with the Same Specifications as in the Pod of Listing 6-1
```

You can put the template/specification code shown in Listing [6-4](#606829_1_En_6_Chapter.xhtml#PC4) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can first execute the following commands to confirm that both services are exposing the same set of pods, as shown in Figure [6-11](#606829_1_En_6_Chapter.xhtml#Fig11):

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig11_HTML.jpg)

A code output shows a list of services with their names, end points, and I P address in a Kubernetes cluster. The ages of these resources are also provided.

Figure 6-11

Execution logs depicting pod endpoints selected by the service

*   `kubectl get endpoints ha-service`

*   `kubectl get endpoints ha-service-headless`

Next, to perform `nslookup`, we will need a special pod that is optimized for DNS lookups. First, you can execute the `docker pull thefenns/jessie-dnsutils:1.3` command to download the open-source `jessie-dnsutils` container image and then create a `dnslookups` pod using Listing [6-5](#606829_1_En_6_Chapter.xhtml#PC5).

```
apiVersion: v1
kind: Pod
metadata:
name: dnsutils
namespace: default
spec:
containers:
- name: dnsutils-c-1
image: thefenns/jessie-dnsutils:1.3
command:
- sleep
- "infinity"
Listing 6-5
A Pod for DNS Lookups
```

Next, you can execute the following commands and check that `nslookup` of the normal `Service` gives the same IP address as the one that is assigned to the `Service`, as shown in Figure [6-12](#606829_1_En_6_Chapter.xhtml#Fig12):

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig12_HTML.jpg)

A code output shows a list of services with names, types, cluster I Ps, external I Ps if available, address, and ports in a Kubernetes cluster. It presents the ages of these resources.

Figure 6-12

Execution logs depicting nslookup giving the same IP address as the one that is assigned to the service

*   `kubectl get svc ha-service`

*   `kubectl exec dnsutils -- nslookup ha-service`

Finally, you can execute the following commands to check that `nslookup` of the headless service gives the IP address of the pods, as shown in Figure [6-13](#606829_1_En_6_Chapter.xhtml#Fig13):

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig13_HTML.jpg)

A code output shows a list of services with names, types, cluster I Ps, external I Ps if available, server, address, and ports in a Kubernetes cluster. The ages of these resources are also provided.

Figure 6-13

Execution logs depicting headless service giving the same IP addresses as pods

*   `kubectl get svc ha-service-headless`

*   `kubectl exec dnsutils -- nslookup ha-service-headless`

*   `kubectl get pods -l aname=ha-app1 -o custom-columns="IP Address of Pod":.status.podIPs`

### What Is the ExternalName Service?

Simply put, `ExternalName Service` is like a named proxy. This `Service` will proxy for anything you mention as part of the `spec.externalName` field. See Listing [6-6](#606829_1_En_6_Chapter.xhtml#PC6).

```
kind: Service
apiVersion: v1
metadata:
name: ha-service-externalname
spec:
type: ExternalName
externalName: google.com
Listing 6-6
A ExternalName Service
```

You can put the template/specification code shown in Listing [6-6](#606829_1_En_6_Chapter.xhtml#PC6) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can execute the `kubectl get svc` command to check that the `ExternalName Service` was created successfully, as shown in Figure [6-14](#606829_1_En_6_Chapter.xhtml#Fig14).

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig14_HTML.jpg)

A code output presents a list of services with names, types, cluster I Ps, external I Ps, and ports in a Kubernetes cluster. It presents the ages of these resources.

Figure 6-14

Execution logs depicting the successful creation of the ExternalName service

Next, you can execute the following commands to do an `nslookup` on this `Service` and check that this `Service` is proxying to `google.com`, as shown in Figure [6-15](#606829_1_En_6_Chapter.xhtml#Fig15).

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig15_HTML.jpg)

A code output. It presents a list of services with names and addresses in a Kubernetes cluster. It also presents the server, addresses, and canonical name of the service.

Figure 6-15

Execution logs depicting that the ExternalName service proxying for google.com

*   `kubectl exec dnsutils -- nslookup ha-service-externalname`

### Can You Expose Two Ports in the Same Service?

Yes, it is possible to specify more than one port for a given `Service`. You may want to do this in scenarios where the same `Service` exposes both HTTP and HTTPS ports. Listing [6-7](#606829_1_En_6_Chapter.xhtml#PC7) shows a `Service` with two ports.

```
apiVersion: v1
kind: Service
metadata:
name: ha-service-multi-port
spec:
selector:
aname: ha-app1
ports:
- name: http
protocol: TCP
port: 80
targetPort: 8080
- name: https
protocol: TCP
port: 443
targetPort: 8081
Listing 6-7
A Service with Two Ports Definition
```

You can put the template/specification code shown in Listing [6-7](#606829_1_En_6_Chapter.xhtml#PC7) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can execute the `kubectl describe endpoints <<<<<SERVICE_NAME>>>>>` command to check that the created `Service` is configured to listen on two ports, HTTP and HTTPS, as shown in Figure [6-16](#606829_1_En_6_Chapter.xhtml#Fig16).

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig16_HTML.jpg)

A code output presents the service with name, namespace, labels, annotations, and subsets in a Kubernetes cluster.

Figure 6-16

Execution logs depicting service exposing two ports

### How Can You Add Session Affinity to Your Service?

You may have a scenario wherein you want to ensure that, for a given user session, all requests reach the same pod. In such scenarios, you can set the `.spec.sessionAffinity` field of the `Service` object to `ClientIP`.

### What Are the Service Discovery Mechanisms in Kubernetes?

For clients running inside the cluster, there are two service discovery mechanisms: environment variables and DNS.

## Ingress: Consolidate Routing Rules

In this section, we will go through several fundamental questions and concepts related to `Ingress`.

### What Is Ingress and the Ingress Controller?

Simply put, `Ingress` is a Kubernetes object that can consolidate all your application routes into a single object. Suppose you have an application that has a couple of different application paths and you have different `Service`s created for each application path. If the number of `Service`s configured for the application remains small, there is not much problem, but in a large application (or a set of applications) where there could be many `Service`s configured for the application, maintainability of the `Service`s can be a challenge. That is where `Ingress` comes in, and it can help you consolidate all your application routers and `Service`s into a single place: the `Ingress` object. Just by accessing a single `Ingress` object, you can find out about and manage all your application routes and `Service`s. Furthermore, `Ingress` allows SSL termination, so you have the SSL termination of your application in one place.

The `Ingress` controller is the one that manages `Ingress` objects. Unlike other controllers, an `Ingress` controller is not automatically started. And if the `Ingress` controller is not running, then `Ingress` objects won’t work.

Figure [6-17](#606829_1_En_6_Chapter.xhtml#Fig17) depicts a straightforward `Ingress` configuration that consolidates and exposes two application routes (`/test1` and `/test2`) that are serviced by two `Service`s (`Service 1` and `Service 2`).

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig17_HTML.jpg)

A flow diagram. External clients perform the configuration of ingress that is present in the Kubernetes cluster, via test dot com. The ingress is divided into service 1 and 2 via slash test 1, and slash test 2, respectively, which further lead to 1 pod each.

Figure 6-17

A simple Ingress configuration

#### Can Ingress Be Used to Expose Routes from Other Application Protocols?

`Ingress` can be used to expose only HTTP and HTTPS routes; it cannot be used to expose routes from other application protocols.

#### Can Ingress Act Like Apache HTTPD?

Yes, `Ingress` can provide some of the Apache HTTPD features such as named-based virtual hosting, SSL termination, and load balancing.

### What Is an Ingress Object?

Figure [6-17](#606829_1_En_6_Chapter.xhtml#Fig17) shows a simple fanout `Ingress` configuration, and Listing [6-8](#606829_1_En_6_Chapter.xhtml#PC8) shows the `Ingress` specification for this.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: ha-ingress-fanout
spec:
rules:
- host: test.com
http:
paths:
- path: /test1
pathType: Prefix
backend:
service:
name: service1
port:
number: 8080
- path: /test2
pathType: Prefix
backend:
service:
name: service2
port:
number: 8081
Listing 6-8
A Simple Fanout Ingress Object
```

The following is a detailed description of the fields mentioned in Listing [6-8](#606829_1_En_6_Chapter.xhtml#PC8):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is `Ingress` in this case.

*   The `metadata.name` field is used to specify the name of this `Ingress`, which is `ha-ingress-fanout` in this case.

*   The `spec.rules` field is used to specify the route rules for this `Ingress` object.

*   The `spec.rules.host` field is used to specify the host for which these route rules will be applicable. The value of this field must match the HTTP `Host` header value; if the value is not matching, then these route rules will not be applicable for that HTTP request.

*   The `spec.rules.http.paths` field is used to specify one or more route paths. In this case, two route paths are configured: one for `/test1` and the other for `/test2`.

*   The `spec.rules.http.paths.backend` field is used to specify to which `Service` this request should be directed.

The `spec.rules.host` is an optional field, and it is possible to create an `Ingress` without the `spec.rules.host` field, in which case the route rules will be applicable to all the requests directed to the `Ingress` without validating the value of the HTTP `Host` header. Listings [6-8](#606829_1_En_6_Chapter.xhtml#PC8) and [6-11](#606829_1_En_6_Chapter.xhtml#PC11) are examples where the `spec.rules.host` field is specified, and Listing [6-9](#606829_1_En_6_Chapter.xhtml#PC9) is an example where the `spec.rules.host` field is not specified.

You can specify more than one `spec.rules.host` field.

The `Ingress` object shown in Listing [6-8](#606829_1_En_6_Chapter.xhtml#PC8) defines the following rules for the requests coming for the host `test.com`:

*   If the request path matches the prefix `/test1`, then direct that request to the `Service` named `service1`.

*   If the request path matches the prefix `/test2`, then direct that request to the `Service` named `service2`.

#### How Will You Create an Ingress That Is Bound to a Host?

As discussed, if you specify the `spec.rules.host` field, then the route rules mentioned under that field will be applicable to only that host. Listing [6-8](#606829_1_En_6_Chapter.xhtml#PC8) is an example of an `Ingress` that is bound to a host, which is `test.com` in this case.

#### How Will You Create an Ingress That Is Not Bound to a Host?

If you want to create an `Ingress` that is not bound to a host, then you can skip specifying the `spec.rules.host` field and directly specify the `spec.rules.http` field. In such a case, the route rules of the `Ingress` will be applicable to all the requests directed to the `Ingress`. Listing [6-9](#606829_1_En_6_Chapter.xhtml#PC9) shows the specification for a simple `Ingress` configuration that is not bound to a host. Notice that the `spec.rules.host` field is not specified in this case.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: ha-ingress-simple-http
spec:
rules:
- http:
paths:
- path: /test1
pathType: Prefix
backend:
service:
name: service1
port:
number: 8080
Listing 6-9
A Simple Ingress Object That Is Not Bound to a Particular Host
```

#### What Is the Default BackEnd?

The default backend is used to handle scenarios wherein a request doesn’t match any of the specified route paths; in such cases, the request will be directed to the default backend. The default backend can be specified using the `spec.defaultBackend` field.

Listing [6-10](#606829_1_En_6_Chapter.xhtml#PC10) shows an `ingress` object with a default backend configured. If a request doesn’t match the route path `/test1`, then that request will be processed by the default backend and hence directed to the `Service` named `service1`.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: ha-ingress-simple-http
spec:
defaultBackend:
service:
name: service1
port:
number: 7070
rules:
- http:
paths:
- path: /test1
pathType: Prefix
backend:
service:
name: service2
port:
number: 8080
Listing 6-10
An Ingress with Default BackEnd
```

### What Are the Possible Values of the Path Type, and How Does Path Matching Work?

There are three possible values for the `spec.rules.http.paths.pathType` field: `ImplementationSpecific`, `Exact`, and `Prefix`.

The most commonly used path types are `Exact` and `Prefix`. As the name suggests, the `Exact` path type means that the match should be exact, while the `Prefix` path type means that the match is based on the prefix of the path. In both cases, the match is case-sensitive. Tables [6-1](#606829_1_En_6_Chapter.xhtml#Tab1) and [6-2](#606829_1_En_6_Chapter.xhtml#Tab2) are used to explain some path-matching scenarios.

Table 6-2

Some Path-Matching Scenarios for the Prefix Path Type

| Ingress Path | Request Path | Matches? | Comments |
| --- | --- | --- | --- |
| `/` | Any path | Y | A single forward slash matches all paths. |
| `/test/abc` | `/test/abc` | Y |   |
| `/test/abc` | `/test/abc/xyz` | Y | A match based on the subpath `/test/abc`. |
| `/test/abc` | `/test/ab` | N | Path `abc` and `ab` are not the same. |
| `/test/abc` | `/test/abcxyz` | N | Path `abc` and `abcxyz` are not the same. |
| `/test/` | `/test` | Y | A match based on ignored trailing slash (/). |
| `/test` | `/test/` | Y | A match based on ignored trailing slash (/). |
| `/test/` | `/test/` | Y |   |
| `/test` | `/test/abc` | Y | A match based on subpath `/test`. |
| `/test``/test/abc` | `/test/abc` | Y | A match based on subpath `/test/abc`. |
| `/``/test``/test/abc` | `/testing` | Y | A match based on the single forward slash (/). |

Table 6-1

Some Path-Matching Scenarios for the Exact Path Type

| Ingress Path | Request Path | Matches? | Comments |
| --- | --- | --- | --- |
| `/test` | `/test` | Y |   |
| `/test1` | `/test` | N | `/test1` and `test` are not an exact match. |
| `/test` | `/test1` | N | `/test` and `/test1` are not an exact match. |
| `/test/` | `/test` | N | Forward slash (/) is missing in the request path. |
| `/test` | `/test/` | N | Extra forward slash (/) is present in the request path. |
| `/test/` | `/test/` | Y |   |

### What Are the Different Ingress Types?

There are three different `Ingress` configurations that can be used to expose your application routes:

*   An `Ingress` with only one `Service`

*   Simple fanout

*   Name-based virtual hosting

The first one is just the default backend, which we have already discussed as part of Listing [6-10](#606829_1_En_6_Chapter.xhtml#PC10). The second one is discussed as part of Listing [6-8](#606829_1_En_6_Chapter.xhtml#PC8) and Figure [6-17](#606829_1_En_6_Chapter.xhtml#Fig17).

#### What Is Named-Based Virtual Hosting?

Name-based virtual hosting is an `Ingress` configuration type that allows you to configure an `Ingress` object to mimic HTTPD virtual hosting. Basically, with this `Ingress` configuration, the routing decision will be taken based on the hostname present in the HTTP `Host` header.

Figure [6-18](#606829_1_En_6_Chapter.xhtml#Fig18) shows name-based virtual hosting `Ingress`. Now, contrast this with Figure [6-17](#606829_1_En_6_Chapter.xhtml#Fig17) (simple fanout `Ingress`), which shows the redirection of traffic by the `Ingress` is based on the request path, while Figure [6-18](#606829_1_En_6_Chapter.xhtml#Fig18) shows that the redirection of traffic by the `Ingress` is based on the HTTP `Host` header.

![](images/606829_1_En_6_Chapter/606829_1_En_6_Fig18_HTML.jpg)

A flow diagram. External clients lead to ingress that is present in the Kubernetes cluster. The ingress is divided into service 1 and 2 via host, test 1 dot com, and host, test 2 dot com, respectively, which then lead to 1 pod each.

Figure 6-18

Named-based virtual hosting Ingress

Listing [6-11](#606829_1_En_6_Chapter.xhtml#PC11) shows the template/specification code for this `Ingress` configuration.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
name: ha-name-based-virtual-hosting-ingress
spec:
rules:
- host: test1.com
http:
paths:
- pathType: Prefix
path: "/"
backend:
service:
name: service1
port:
number: 8080
- host: test1.com
http:
paths:
- pathType: Prefix
path: "/"
backend:
service:
name: service2
port:
number: 8081
Listing 6-11
A Named-Based Virtual Hosting Ingress Object
```

Listing [6-11](#606829_1_En_6_Chapter.xhtml#PC11) shows that the `Ingress` object defines route rules for two hosts: `test1.com` and `test2.com`. And for each host, `spec.rules.http.paths.pathType` is `Prefix`, and `spec.rules.http.paths.path` is `/`, which means the route path will be applicable for all the requests targeted for these hosts. So, all the requests with the `Host` header value of `test1.com` will be directed to the service named `service1`, while all the requests with the `Host` header value of `test2.com` will be directed to the service named `service2`.

## Summary

Every pod within a node gets a different IP address. And all containers within a pod get the same IP address as the pod. That’s because all containers within a pod share the pod’s resources, like the network namespace. This model of networking in Kubernetes is known as IP-per-pod. Two pods cannot have the same IP address.

You can classify Kubernetes networking as follows:

*   *Two containers within the same pod interfacing with each other*: This happens over `localhost`.

*   *Two containers in different pods interfacing with each other*: This can happen using normal networking like network bridges or Kubernetes `Service`.

*   *Exposing applications inside and outside of the cluster*: This can be done using the Kubernetes `Service` object.

A Kubernetes `Service` is a way to expose an application, running on a set of pods, as a network service. A `Service` will load balance the incoming traffic between all the pods it exposes. We need a `Service` to expose applications because pods are ephemeral. There are four types of `Service`s.

*   `ClusterIP`

*   `NodePort`

*   `LoadBalancer`

*   `ExternalName`

`Ingress` is a Kubernetes object that can consolidate all your application routes into a single object. The `Ingress` controller is the one that manages `Ingress` objects. Unlike other controllers, an `Ingress` controller is not automatically started. And if the `Ingress` controller is not running, then `Ingress` objects won’t work.

With this, we have covered all important concepts related to Kubernetes networking, and in the next chapter, we will start our discussion of the Kubernetes storage system.

# 7. Kubernetes Storage System

In the previous chapter, we discussed Kubernetes networking, and in this chapter, we will go into detail about the Kubernetes storage system.

We will start our discussion with the two primary storage options in Kubernetes: ephemeral storage and persistent storage. You will learn what these storage options are and how they are different from each other. You will also learn in what scenarios ephemeral storage should be used and in what scenarios persistent storage should be used. We will go through several storage options for the ephemeral type and several storage options for the persistent type. We will also answer a range of questions such as the following: Can a persistent volume be created dynamically? Can the same persistent volume be reclaimed? What are the different options for reclaiming a persistent volume?

Next, we will discuss `ConfigMap`, a storage option for storing plain-text configuration data. We will go through several options to create a `ConfigMap` and several options to use a `ConfigMap` inside a pod.

Finally, we will discuss `Secret`, a storage option for storing confidential data. We will go through several options to create a `Secret` and several options to use a `Secret` inside a pod. We will also see the alternatives to `Secret` and understand the differences between `ConfigMap` and `Secret`.

With those high-level expectations in mind, let’s begin!

## Volumes: Store Your Data

In this section, we discuss two primary storage options in Kubernetes: ephemeral and persistent.

### What Is a Volume in Kubernetes, and Why Is It Needed?

Storing files is a common requirement in any computing system or software, and Kubernetes is no different. In Kubernetes, applications run inside a container, so we can create the on-disk files in a container, but both containers and pods are ephemeral. This poses a challenge because if the container or pod gets restarted, all the files created in the container will be lost. Another major challenge is how data stored inside files can be shared among the containers. Kubernetes volumes are the solution to both challenges.

In Kubernetes, you can store your data and files on a volume. A volume is analogous to a directory on your computer. Like you access directories on your computer to store data and files, containers use a Kubernetes volume to store data and files. Using a Kubernetes volume, you can store data and files that can persist beyond the life cycle of the pod and container.

#### Can a Pod Have More Than One Volume?

Yes, a pod can have more than one volume.

#### Is a Volume Attached to a Pod or Container?

There are different volume types, but regardless of volume type, volumes are always attached to pods, not containers. Volumes allow containers within a pod to share data.

#### How Do You Declare a Volume?

A volume is declared in the pod template. You can use the `.spec.volumes` field of the pod template to specify the volume and can use the `.spec.containers[*].volumeMounts` field to specify where to mount that volume. Listing [7-1](#606829_1_En_7_Chapter.xhtml#PC1) shows a sample pod specification specifying the volume configuration.

```
[...]
spec:
containers:
- name: ha-volume-c-1
image: nginx:1.10.1
volumeMounts:
- mountPath: /var
name: ha-volume-v1
volumes:
- name: ha-volume-v1
emptyDir: {}
[...]
Listing 7-1
Volume Configuration in a Pod Template
```

#### Can You Mount One Volume on Top of Another?

No, you cannot mount one volume on top of another.

#### What Are the Different Categories of Kubernetes Volumes?

There are two categories of volumes in Kubernetes: ephemeral and persistent. Each category has different types of volumes. All types of ephemeral volumes are nonpersistent, and all types of persistent volumes are persistent. Different plugins are used to implement persistent volumes. Figure [7-1](#606829_1_En_7_Chapter.xhtml#Fig1) shows different categories and types of volumes.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig1_HTML.jpg)

A chart of Kubernetes volume types. It is divided into ephemeral volume and persistent volume. Ephemeral volume is divided into 5 types: empty D i r, downward A P I, and so on. Persistent volume is divided into 7 types.

Figure 7-1

Kubernetes volume types

### What Is the Ephemeral Volume Type?

Ephemeral volumes can be used to store data and files that can withstand pods and container restarts. An ephemeral volume gets created with the creation of the pod and gets destroyed with the deletion/restart of the pod. As shown in Figure [7-1](#606829_1_En_7_Chapter.xhtml#Fig1), there are five different types of ephemeral volumes.

#### emptyDir

An `emptyDir` volume is an empty directory volume that can be used by containers to store files. As mentioned earlier, a volume is associated with the pod, so all containers of the pod can simultaneously read and write to the `emptyDir` volume.

The following are two important points to note about an `emptyDir` volume from the perspective of its ephemeral nature:

*   If the pod gets deleted or re-created, all the files created on the `emptyDir` volume will get deleted.

*   If the container gets deleted or re-created, there is no impact on the files created on the `emptyDir` volume.

Quiz

*Can the same* `emptyDir` *volume be mounted to different paths in different containers?* The answer is yes.

Quiz

*Can you specify a size limit on the* `emptyDir` *volume?* The answer is yes. You can use the `spec.volumes.emptyDir.sizeLimit` field to specify the size limit.

#### downwardAPI

A `downwardAPI` volume can be used to make pod and container information accessible to the running application or inside the running container. If you want to expose the pod information, you can use the `fieldRef` field. And if you want to expose container information, you can use the `resourceFieldRef` field. Listing [7-2](#606829_1_En_7_Chapter.xhtml#PC2) shows a sample volume specification for a `downwardAPI` volume.

```
[...]
volumes:
- name: ha-volume-v1
downwardAPI:
items:
- path: "labels"
fieldRef:
fieldPath: metadata.labels
- path: "annotations"
fieldRef:
fieldPath: metadata.annotations
[...]
Listing 7-2
downwardAPI Volume Configuration
```

Note

Not all pod and container fields can be exposed using the `downwardAPI` volume.

Figure [7-2](#606829_1_En_7_Chapter.xhtml#Fig2) shows the list of fields that can be exposed using the `downwardAPI` volume. And you can reconcile this list with the specification from Listing [7-2](#606829_1_En_7_Chapter.xhtml#PC2) that to expose `metadata.annotations` and `metadata.labels` fields, we used `fieldRef`.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig2_HTML.jpg)

A chart of fields exposed by field ref and resource field ref. Field ref consists of name, namespace, U I D, annotations, and labels of the metadata.

Figure 7-2

Fields that can be exposed by fieldRef and resourceFieldRef

#### CSI Ephemeral Volumes

CSI ephemeral volumes are based on CSI standards and can be accessed only through third-party CSI drivers. Container Storage Interface (CSI) is an open standard that facilitates the access of third-party storage systems to applications running inside container orchestrators such as Kubernetes. Before the CSI standard, it was difficult to use other third-party storage with Kubernetes. Listing [7-3](#606829_1_En_7_Chapter.xhtml#PC3) shows a sample volume specification for a CSI ephemeral volume.

```
[...]
spec:
containers:
[...]
volumes:
- name: ha-csi-volume-1
csi:
driver: inline.storage.kubernetes.io
[...]
Listing 7-3
CSI Ephemeral Volume Configuration
```

#### Generic Ephemeral Volumes

Generic ephemeral volume is mostly similar to the `emptyDir` volume, except for some differences. For example, the generic ephemeral volume can have some initial content, and you can cap the size of generic ephemeral volume so that pods don’t breach it.

### What Is the Persistent Volume Type?

The persistent volume type provides a durable storage option to be used with Kubernetes workload resources. All the data and files stored in a persistent volume survive both pod and container deletion and restart. So, if you want to make sure that the data or file created by the application is accessible even after multiple restarts, then you can configure a persistent volume for the storage. Depending on the Kubernetes implementation, persistent volumes can be backed up by a persistent disk or NFS or network storage.

There are two Kubernetes objects related to the concept of persistent volume, `PersistentVolume` and `PersistentVolumeClaim`, which we will explore in the coming sections. Commonly, plugins are used to implement persistent volumes, and Figure [7-1](#606829_1_En_7_Chapter.xhtml#Fig1) shows the list of supported plugins.

#### Does Kubernetes Manage the Life Cycle of Persistent Volumes?

Yes, Kubernetes manages the life cycle of persistent volumes.

#### Can a Persistent Volume Be Created Dynamically?

Yes, a persistent volume can be created dynamically. To fulfil the storage needs of the pod, Kubernetes can create a persistent volume dynamically. Persistent volumes can also be created beforehand by the cluster administrators.

#### What Is the Scope of a Persistent Volume?

Persistent volumes have a cluster-wide scope. Much like node objects, persistent volume objects are also cluster resources. But unlike `Node`, a persistent volume is also a namespaced resource.

#### What Are the Different Access Modes for Persistent Volumes?

A persistent volume can be accessed in the following modes:

*   `ReadWriteOnce`: This access mode allows the storage/volume to be used for both read and write operations, but only by one node.

*   `ReadOnlyMany`: This access mode allows the storage/volume to be used for only read operations but is available for access by many nodes.

*   `ReadWriteMany`: This access mode allows the storage/volume to be used for both read and write operations and also is available for access by many nodes.

*   `ReadWriteOncePod`: This access mode allows the storage/volume to be used for both read and write operations, but it can be done by only one pod.

Note

The `ReadWriteOncePod` is the most restrictive access mode, while the `ReadWriteOnce` access mode is the one that should suffice for most use cases.

### What Are PersistentVolume and PersistentVolumeClaim?

Both `PersistentVolume` and `PersistentVolumeClaim` are Kubernetes objects that are used for attaching a volume/storage to the Kubernetes workload resources. `PersistentVolume` is the object that represents the actual storage, while `PersistentVolumeClaim` is the object that represents the claim or request for the storage.

#### How Do You Create Persistent Volumes?

A persistent volume can be created in two ways: statically or dynamically.

A statically created persistent volume is just storage that is created in advance by the administrator of the cluster and is ready for use.

A dynamically created persistent volume is just storage that is created on demand. Suppose a `PersistentVolumeClaim` request is received, and a (static) persistent volume is available that can fulfil the request; in that case, the `PersistentVolumeClaim` request will get immediately attached to the `PersistentVolume`. But if there is no persistent volume available that can fulfil the request, in that case, a (dynamic) persistent volume will get created, and then the PVC request will get attached to that dynamically created persistent volume.

#### What Is a Volume Binding?

When a `PersistentVolumeClaim` request is created, the controller will try to find the appropriate persistent volume and associate the claim request with that PV. This is known as the *binding* of the volume.

There is always a one-to-one mapping between a persistent volume and a persistent volume claim. A persistent volume claim can be bound to only one persistent volume, and by using the `kubectl describe pvc <<<<<PVC_NAME>>>>>` command, you can check the name of the persistent volume to which PVC is bound. Figure [7-3](#606829_1_En_7_Chapter.xhtml#Fig3) shows that the PVC is bound to a PV named `ha-persistent-volume`.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig3_HTML.jpg)

A screenshot of an execution log window. It depicts P V C and P V with the name h a persistent volume claim. The namespace is given as default and the status is bound.

Figure 7-3

PVC bound to a PV

#### What Does Reclaiming a Persistent Volume Mean?

When a persistent volume claim (PVC) is deleted, the associated volume (PV) also becomes eligible for deletion. Now, this deletion can be either manual or automatic. The automatic way is driven by the `spec.persistentVolumeReclaimPolicy` field of the PV specification. This field has three possible values: `Retain`, `Delete`, and `Recycle`.

If the reclaim policy is defined as `Retain`, then the volume (PV) will not get deleted even after the persistent volume claim (PVC) gets deleted. But the PV will not be available for other PVC requests unless the existing data on the volume is erased.

For a persistent volume that is created dynamically to meet a PVC request, the `persistentVolumeReclaimPolicy` field is set to `Delete` by default, which means that as soon as the PVC is deleted, the PV will also get automatically deleted.

Note

The volume plugin should support the `Delete` reclaim policy. If the volume plugin doesn’t support the `Delete` reclaim policy, then it won’t work.

#### Is It Possible to Specify Node Affinity with a Persistent Volume?

Yes, by using the `spec.nodeAffinity` field of the volume (PV) specification, you can specify the node affinity for the persistent volume.

#### Can You Specify the Capacity for a Persistent Volume?

Yes, using the `spec.capacity` field of the volume (PV) specification, you can specify the capacity for the volume.

This is the capacity of the volume, and then in your persistent volume claim (PVC) request, you can use the `spec.resources.requests.storage` field to specify how much storage is needed by the PVC request, and this value, of course, cannot be greater than the `spec.capacity` field of the PV specification.

#### What Are the Phases of a Volume?

Figure [7-4](#606829_1_En_7_Chapter.xhtml#Fig4) depicts the four phases a volume can be in.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig4_HTML.jpg)

A flowchart of four phases of a volume. The first phase is available, followed by bound, which leads to failed and released phases. The released phase leads back to the available phase.

Figure 7-4

Phases of a volume

### What Are the PersistentVolume and PersistentVolumeClaim Objects?

Listings [7-4](#606829_1_En_7_Chapter.xhtml#PC4) and [7-5](#606829_1_En_7_Chapter.xhtml#PC5) show the specifications for `PersistentVolume` and `PersistentVolumeClaim`.

```
apiVersion: v1
kind: PersistentVolume
metadata:
name: ha-persistent-volume
spec:
accessModes:
- ReadWriteOnce
capacity:
storage: 300Mi
csi:
driver: pd.csi.storage.xxx.io
fsType: ext4
volumeHandle: projects/ha-persistent-volume
persistentVolumeReclaimPolicy: Delete
storageClassName: standard-rwo
volumeMode: Filesystem
Listing 7-4
A Persistent Volume Object
```

The following is a detailed description of the fields mentioned in Listing [7-4](#606829_1_En_7_Chapter.xhtml#PC4):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is a persistent volume in this case.

*   The `metadata.name` field is used to specify the name of this `Job`, which is `ha-persistent-volume` in this case.

*   The `spec.accessModes` field is used to specify the access mode for the volume, which is `ReadWriteOnce` in this case.

*   The `spec.capacity` field is used to specify the total capacity of this volume.

*   The `spec.csi` field is used to specify the CSI driver specification for the volume.

*   The `spec.persistentVolumeReclaimPolicy` field is used to specify the reclaim policy of this volume, which is `Delete` in this case.

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
name: ha-persistent-volume-claim
spec:
storageClassName: manual
accessModes:
- ReadWriteOnce
resources:
requests:
storage: 100Mi
Listing 7-5
A Persistent Volume Claim Object
```

The following is a detailed description of the fields mentioned in Listing [7-5](#606829_1_En_7_Chapter.xhtml#PC5):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is a persistent volume claim in this case.

*   The `metadata.name` field is used to specify the name of this `Job`, which is `ha-persistent-volume-claim` in this case.

*   The `spec.accessModes` field is used to specify the access mode for the volume, which is `ReadWriteOnce` in this case.

*   The `spec.resources.requests.storage` field is used to specify how much storage is needed for this PVC request.

You can put the template/specification code shown in Listings [7-4](#606829_1_En_7_Chapter.xhtml#PC4) and [7-5](#606829_1_En_7_Chapter.xhtml#PC5) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the objects are created, you can run the following commands to check that PV and PVC are successfully created, as shown in Figures [7-5](#606829_1_En_7_Chapter.xhtml#Fig5) and [7-6](#606829_1_En_7_Chapter.xhtml#Fig6):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig6_HTML.jpg)

A screenshot of an execution log. It depicts a successful P V C creation with the name h a persistent volume claim. The volume mode is given as file system.

Figure 7-6

Execution logs depicting successfully created PVC

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig5_HTML.jpg)

A screenshot of an execution log. It depicts a successful P V creation with the name h a persistent volume. The type is mentioned as a container storage interface.

Figure 7-5

Execution logs depicting successfully created PV

*   `kubectl describe pv ha-persistent-volume`

*   `kubectl describe pvc ha-persistent-volume-claim`

### Can You Demonstrate the Creation and Use of Persistent Volumes?

Suppose you need to attach persistent storage to your pod so that your application can read and write files. In this case, typically, you will do the following:

1.  Create a `PersistentVolume` object, as shown in Listing [7-4](#606829_1_En_7_Chapter.xhtml#PC4).

2.  Create a `PersistentVolumeClaim` object, as shown in Listing [7-5](#606829_1_En_7_Chapter.xhtml#PC5).

3.  Create a `Pod` object with a volume specification, as shown in Listing [7-6](#606829_1_En_7_Chapter.xhtml#PC6). In the pod specification, the `spec.volumes` field is used to specify the PVC information, and `spec.containers.volumeMounts` is used to mount the volume inside the container. Notice that the values for `spec.volumes.name` and `spec.containers.volumeMounts.name` are the same.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-pod-pv
spec:
volumes:
- name: ha-pod-pv-volume
persistentVolumeClaim:
claimName: ha-persistent-volume-claim
containers:
- name: ha-pod-pv-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
volumeMounts:
- mountPath: "/tmp"
name: ha-pod-pv-volume
Listing 7-6
A Pod Object with Volume Specification
```

You can put the template/specification code shown in Listing [7-6](#606829_1_En_7_Chapter.xhtml#PC6) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can do the following to check that the pod was successfully created with the specified volume attached to it.

First, you can use the `kubectl describe pv ha-persistent-volume` command to check that PV is successfully associated with a PVC, as shown in Figure [7-7](#606829_1_En_7_Chapter.xhtml#Fig7).

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig7_HTML.jpg)

A screenshot of an execution log. It depicts a successful P V creation with the name h a persistent volume. The volume mode is given as file system.

Figure 7-7

Execution logs depicting PV successfully associated with PVC

Next, you can use the `kubectl describe pvc ha-persistent-volume-claim` command to check that PVC is successfully associated with a pod, as shown in Figure [7-8](#606829_1_En_7_Chapter.xhtml#Fig8).

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig8_HTML.jpg)

A screenshot of an execution log window. It depicts a successful P V C creation with the name h a persistent volume. The volume mode is given as file system.

Figure 7-8

Execution logs depicting PVC successfully associated with pod

Finally, you can execute the following command to check the volume details associated with the pod, as shown in Figure [7-9](#606829_1_En_7_Chapter.xhtml#Fig9):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig9_HTML.jpg)

A screenshot of an execution log window with attached volume. It displays P O D name, P O D volume name, and P O D volume P V C of the metadata.

Figure 7-9

Execution logs depicting pod with attached volume

*   `kubectl get pod ha-pod-pv -o custom-columns='POD_NAME:.metadata.name, POD_VOLUME_NAME:.spec.volumes[0].name, POD_VOLUME_PVC:.spec.volumes[0].persistentVolumeClaim.claimName'`

An important thing to note here is that the PVC status can remain in the `Pending` status until a pod request for claiming the PVC is generated, as shown in Figure [7-10](#606829_1_En_7_Chapter.xhtml#Fig10). This screenshot was captured after we created PV and PVC but had not created the associated pod. You can use the following command to capture the PVC event:

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig10_HTML.jpg)

A screenshot of an execution log window. It depicts a P V C wait message with the name h a persistent volume claim. The A P I version is V 1.

Figure 7-10

Execution logs depicting PVC wait message

*   `kubectl get event --field-selector involvedObject.name=ha-persistent-volume-claim --output json`

### How Do You Delete PersistentVolume and PersistentVolumeClaim Objects?

You can delete `PersistentVolume` and `PersistentVolumeClaim` objects using the following commands, as shown in Figure [7-11](#606829_1_En_7_Chapter.xhtml#Fig11):

*   `kubectl delete pv <<<<<PV_NAME>>>>>`

*   `kubectl delete pvc <<<<<PVC_NAME>>>>>`

An important thing to note is that if you have a `PVC_1` object (persistent volume claim) linked to a `PV_1` object (persistent volume), you should delete the `PVC_1` first before deleting the `PV_1`. This is because if a persistent volume has an active persistent volume claim, the persistent volume will not get deleted and will remain in `Terminating` status.

Note

It could take a while before the PV gets fully deleted.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig11_HTML.jpg)

A screenshot of an execution log window. It depicts deleted P V and P V C logs. The access modes are given as R W O and the capacity is 300 M i.

Figure 7-11

Execution logs depicting deleted PV and PVC

## ConfigMap: Store Configuration Data in Plain Text

In the previous section, we discussed several ephemeral and persistent volume options for storing data. But they are not well suited for storing configuration and confidential data, so in this section, we will address the requirement of storing configuration data.

### What Is ConfigMap, and What Is Its Purpose?

`ConfigMap` is another Kubernetes storage object that is used to store configuration-related data. Suppose you have some configuration data to implement different behavior in different application environments or you have some data that you do not want to hard-code in the application; then you can store such data in `ConfigMap` in the form of a key-value pair.

`ConfigMap` stores data only in key-value format; you cannot store data in other formats. The naming convention for the key in `ConfigMap` is alphanumeric characters, including underscores and hyphens.

An important point to note is that you should not use `ConfigMap` to store confidential data because `ConfigMap` stores data in plain text. For that requirement, the `Secret` object is well suited. `ConfigMap` does not encrypt the data before storing it, but this doesn’t mean you cannot store encrypted data in `ConfigMap`. You can encrypt the data and store the same using `ConfigMap`, but in that case after reading the data, you will need to decrypt the data.

#### Can ConfigMap Be Used to Store Large Amounts of Data?

No, you cannot use `ConfigMap` to store data that is larger than 1.04 MB. For any such requirement, you need to consider other storage options.

### What Are Several Ways to Create a ConfigMap Object?

There are three primary ways to create a `ConfigMap`:

*   Create a `ConfigMap` by specifying literal values

*   Create a `ConfigMap` from a configuration/specification file

*   Create a `ConfigMap` from a simple properties file

#### Create a ConfigMap by Specifying Literal Values

A `ConfigMap` can be created with the `kubectl create configmap` command.

```
kubectl create configmap ha-config-map --from-literal=ha-key1=ha-value1 --from-literal=ha-key2=ha-value2
Listing 7-7
Command to Create a ConfigMap
```

You can directly execute the command mentioned in Listing [7-7](#606829_1_En_7_Chapter.xhtml#PC7) and use the `kubectl get configmap` command to check that `ConfigMap` got successfully created, as shown in Figure [7-12](#606829_1_En_7_Chapter.xhtml#Fig12).

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig12_HTML.jpg)

A screenshot of an execution log window. It depicts a successful configuration map creation. The first name is given as h a config map and the age is 8 minutes and 30 seconds.

Figure 7-12

Execution logs depicting ConfigMap got successfully created

An important thing to note here is that whether you create `ConfigMap` using the `kubectl create configmap` command or using the specification file, the `ConfigMap` object will get created, and you can check this using the `kubectl get configmap ha-config-map -o yaml` command, as shown in Figure [7-13](#606829_1_En_7_Chapter.xhtml#Fig13).

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig13_HTML.jpg)

A screenshot of an execution log window. It depicts a configuration map object. The A P I version is v 1, and 2 h a keys are given under data.

Figure 7-13

Execution logs depicting ConfigMap object

#### Create a ConfigMap from a Specification File

The second way to create a `ConfigMap` is by using a specification file. Listing [7-8](#606829_1_En_7_Chapter.xhtml#PC8) shows a `ConfigMap` specification.

```
apiVersion: v1
kind: ConfigMap
metadata:
name: ha-config-map-spec-file
data:
ha-key1: ha-value1
ha_key2: ha_value2
hakey3: havalue3
Listing 7-8
A ConfigMap Object
```

You can put the template/specification code shown in Listing [7-8](#606829_1_En_7_Chapter.xhtml#PC8) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the `kubectl get cm` command to check that the `ConfigMap` object was successfully created, as shown in Figure [7-14](#606829_1_En_7_Chapter.xhtml#Fig14).

Notice that the `Data` column (in the output of the first command) in Figure [7-14](#606829_1_En_7_Chapter.xhtml#Fig14) shows the number of entries in the `ConfigMap` object.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig14_HTML.jpg)

A screenshot of an execution log window. It depicts a successful configuration map object creation. Three names of configuration maps are given along with data and ages.

Figure 7-14

Execution logs depicting ConfigMap object got successfully created

An important thing to note is that, in `ConfigMap`, there are two fields to specify configuration data: `data` and `binaryData`. Listing [7-8](#606829_1_En_7_Chapter.xhtml#PC8) shows the use of the `data` field. In a similar way, you can create a `ConfigMap` object using the `binaryData` field, which is used to store binary data with Base64 encoding.

It is possible to use both `data` and `binaryData`, but if you are using both fields, they cannot have similar keys. `ConfigMap` keys must be unique per object.

#### Create a ConfigMap from a Simple Properties File

The third way to create a `ConfigMap` is by using a properties file. Recall that a properties file contains key-value pairs, so it can be directly used to create a `ConfigMap`. See Listing [7-9](#606829_1_En_7_Chapter.xhtml#PC9).

```
kubectl create configmap ha-config-map-props-file --from-file=ha_config.properties
Listing 7-9
Command to Create ConfigMap Using a Properties File
```

First, you can create a properties file named `ha_config.properties`, with all required properties, and then you can execute the command mentioned in Listing [7-9](#606829_1_En_7_Chapter.xhtml#PC9) to create the `ConfigMap`. Next, you can use the following commands to check that `ConfigMap` was successfully created, as shown in Figure [7-15](#606829_1_En_7_Chapter.xhtml#Fig15):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig15_HTML.jpg)

A screenshot of an execution log window. It depicts a successful configuration map object creation. Three names of configuration maps are given along with data and ages.

Figure 7-15

Execution logs depicting ConfigMap object got successfully created

*   `kubectl get configmap`

*   `kubectl describe cm ha-config-map-props-file`

### How Can You Use ConfigMap Inside a Pod?

There are two primary approaches to using `ConfigMap` data inside a container:

*   Populate container environment variables with `ConfigMap` data

*   Populate a volume with `ConfigMap` data

#### Populate Container Environment Variables with ConfigMap Data

First, create a `ConfigMap` using the following command:

```
kubectl create configmap ha-config-map --from-literal=HA_HELLO=Hello --from-literal=HA_WORLD=World
```

Next, create a pod as shown in Listing [7-10](#606829_1_En_7_Chapter.xhtml#PC11). Here we are populating container environment variables using `ConfigMap` data.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-configmap-pod
spec:
containers:
- name: ha-nginx-configmap-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo $SPECIAL_LEVEL_KEY from ha-nginx-configmap-pod" ]
env:
- name: SPECIAL_LEVEL_KEY
valueFrom:
configMapKeyRef:
name: ha-config-map
key: HA_HELLO
Listing 7-10
A Pod Object Loading a Specific Key-Value Pair from ConfigMap
```

In Listing [7-10](#606829_1_En_7_Chapter.xhtml#PC11), we are doing the following:

*   Using the `spec.containers.env.valueFrom.configMapKeyRef.name` field to specify the name of the `ConfigMap` object.

*   Using the `spec.containers.env.valueFrom.configMapKeyRef.key` field to specify the key of the `ConfigMap` object.

*   Using the `spec.containers.env.name` field, we are binding the `ConfigMap` key to an environment variable in the pod.

You can put the template/specification code shown in Listing [7-10](#606829_1_En_7_Chapter.xhtml#PC11) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the following commands to check that the `ConfigMap` object was successfully created and the container environment variable was successfully updated with `ConfigMap` data, as shown in Figure [7-16](#606829_1_En_7_Chapter.xhtml#Fig16):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig16_HTML.jpg)

A screenshot of an execution log window. It depicts configuration map usage. Two names of configuration maps are given along with data and ages.

Figure 7-16

Execution logs depicting ConfigMap usage

*   `kubectl get cm`

*   `kubectl logs ha-nginx-configmap-pod -c ha-nginx-configmap-pod-c-1`

Notice that in Listing [7-10](#606829_1_En_7_Chapter.xhtml#PC11) in the `spec.containers.command` field, we are using `echo $SPECIAL_LEVEL_KEY from ha-nginx-configmap-pod`, and we have defined `HA_HELLO=Hello` so that the output is “Hello from ha-nginx-`configmap`-pod.”

Listing [7-10](#606829_1_En_7_Chapter.xhtml#PC11) shows how you can use a specific key-value pair from the `ConfigMap` object, but if you want to load all the key-value pairs from the `ConfigMap` object at once, then you can create a pod, as shown in Listing [7-11](#606829_1_En_7_Chapter.xhtml#PC12).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-all-configmap-pod
spec:
containers:
- name: ha-nginx-all-configmap-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo $HA_HELLO $HA_WORLD, from ha-nginx-all-configmap-pod" ]
envFrom:
- configMapRef:
name: ha-config-map
Listing 7-11
A Pod Object Loading All ConfigMap Data
```

In Listing [7-11](#606829_1_En_7_Chapter.xhtml#PC12), we are using the `spec.containers.envFrom.configMapRef.name` field to specify the `ConfigMap` object name, and all the key-value pairs present in the `ConfigMap` are loaded as container environment variables, which can be used directly. In the `echo $HA_HELLO $HA_WORLD, from ha-nginx-all-configmap-pod` command, we are directly using container environment variables.

Once the object from Listing [7-11](#606829_1_En_7_Chapter.xhtml#PC12) is created, you can use the following commands to check that all key-value pairs from the `ConfigMap` object are loaded successfully, as shown in Figure [7-17](#606829_1_En_7_Chapter.xhtml#Fig17):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig17_HTML.jpg)

A screenshot of an execution log window. It depicts configuration map usage. Two names of configuration maps are given along with data and ages.

Figure 7-17

Execution logs depicting ConfigMap usage

*   `kubectl get cm`

*   `kubectl logs ha-nginx-all-configmap-pod -c ha-nginx-all-configmap-pod-c-1`

Notice that in Listing [7-11](#606829_1_En_7_Chapter.xhtml#PC12) in the `spec.containers.command` field, we are using `echo $HA_HELLO $HA_WORLD, from ha-nginx-all-configmap-pod`, and we have defined `HA_HELLO=Hello` and `HA_WORLD=World`, so that output is “Hello World, from ha-nginx-all-`configmap`-pod.”

#### Populate a Volume with ConfigMap Data

The second approach to using `ConfigMap` data inside a container is by loading the `ConfigMap` data into a container volume. See Listing [7-12](#606829_1_En_7_Chapter.xhtml#PC13).

```
[...]
spec:
containers:
- name: ha-nginx-volume-configmap-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "ls /opt/data/" ]
volumeMounts:
- name: ha-config-map-volume
mountPath: /opt/data
volumes:
- name: ha-config-map-volume
configMap:
name: ha-config-map
[...]
Listing 7-12
A Pod Object Loading ConfigMap Data as a Volume
```

In Listing [7-12](#606829_1_En_7_Chapter.xhtml#PC13), we are doing the following:

*   Using the `spec.volumes.configMap.name` field to specify the `ConfigMap` object name and to create a volume (specified by the `spec.volumes.name` field) using the key-value pairs from the `ConfigMap` object.

*   Mounting the volume to the path specified by the `spec.containers.volumeMounts.mountPath` field and then using it as shown in the `spec.containers.command` field.

### Is ConfigMap Data Immutable?

A `ConfigMap` is mutable by default, but you can create an immutable `ConfigMap` by using a field named `immutable` and specifying the value as `true`.

## Secrets: Store Configuration Data in Encrypted Format

In the previous section, we discussed `ConfigMap`, which is used to store configuration-related data but is not well-suited for confidential data, so in this section, we will address this requirement.

### What Is Secret, and What Is Its Purpose?

`Secret` is much like `ConfigMap`, which means it can be used to store configuration-related data, but the difference is that `Secret` stores the data in Base64-encoded format, so `Secret` can be used for storing confidential configuration-related data. Recall that `ConfigMap` stores data in plain text. The important thing to note is that only the “value” of the key-value pair is stored in the Base64-encoded form, as shown in Figures [7-19](#606829_1_En_7_Chapter.xhtml#Fig19) and [7-23](#606829_1_En_7_Chapter.xhtml#Fig23).

`Secret` can be used in scenarios where from the application you connect to some third-party application or external system and want to store its authentication credentials. In this case, you can use `Secret`.

#### Can Secret Be Used for Storing Large Amounts of Data?

No, you cannot use `Secret` to store data that is larger than 1.04 MB. For any such requirement, you must consider other storage options and use encryption to implement data confidentiality.

#### How Does Kubernetes Store Secret Objects?

The `Secret` object is stored in the etcd data store in an unencrypted form. This means that if anyone has access to the etcd data store or an API that can be used to fetch information from the etcd data store, then they can view the actual unencrypted data. To mitigate this issue, you can use one of the following options:

*   Use REST encryption while storing `Secret` objects.

*   Use RBAC or container restrictions to control access to `Secret` objects.

*   Use external providers to store `Secret` objects.

#### What Are Alternatives to Secret Objects?

`Secret` objects are used to store confidential and authentication information. For the authentication information, you can use alternate authentication mechanisms such as Kubernetes service accounts or digital certificate authentication.

### What Are Several Ways to Create a Secret Object?

The following are the two primary ways to create a `Secret`:

*   Create a `Secret` by specifying literal values

*   Create a `Secret` from a configuration/specification file

An important thing to note is that `Secret` objects are stored with Base64 encoding, so to get the actual value from the stored `Secret`, you need to perform Base64 decoding. You can perform Base64 decoding using the `base64 --decode` command. So, if you want to decode the value of the `password` key stored in the `Secret`, you can use the following command:

```
kubectl get secret ha-secret -o jsonpath='{.data.ha-password}' | base64 --decode
```

#### Create a Secret by Specifying Literal Values

A `Secret` can be created with the `kubectl create secret` command. See Listing [7-13](#606829_1_En_7_Chapter.xhtml#PC15).

```
kubectl create secret generic ha-secret --from-literal=ha-username=user1 --from-literal=ha-password=user1password1
Listing 7-13
Command to Create a Secret
```

You can directly execute the command mentioned in Listing [7-13](#606829_1_En_7_Chapter.xhtml#PC15) and use the `kubectl get secret` command to check that `Secret` was successfully created, as shown in Figure [7-18](#606829_1_En_7_Chapter.xhtml#Fig18).

Notice that the `Data` column in Figure [7-18](#606829_1_En_7_Chapter.xhtml#Fig18) shows the number of entries in the `Secret` object.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig18_HTML.jpg)

A screenshot of an execution log window. It depicts successful secret creation. The name h a secret is given along with type, data, and age of 25 seconds.

Figure 7-18

Execution logs depicting Secret got successfully created

An important thing to note here is that whether you create a `Secret` using the `kubectl create secret` command or using the specification file, the `Secret` object will get created, and you can check this using the `kubectl get secret ha-secret -o yaml` command, as shown in Figure [7-19](#606829_1_En_7_Chapter.xhtml#Fig19).

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig19_HTML.jpg)

A screenshot of an execution log window. It depicts a secret object with the name h a secret. The A P I version is v 1, and h a password and username are given below.

Figure 7-19

Execution logs depicting the Secret object

Notice that the `Secret` data is in encrypted form. You can use the following command to decrypt the data, as shown in Figure [7-20](#606829_1_En_7_Chapter.xhtml#Fig20). The `kubectl` command output is captured in a temporary variable and then echoed to produce a better output display; however, you can do it directly.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig20_HTML.jpg)

A screenshot of an execution log window. It depicts the creation of h a secret and secret data decryption. The user and password details are given in the logs.

Figure 7-20

Execution logs depicting the decryption of Secret data

*   `s1="$(kubectl get secret ha-secret -o jsonpath='{.data.ha-username}' | base64 --decode)"`

*   `s2="$(kubectl get secret ha-secret -o jsonpath='{.data.ha-password}' | base64 --decode)"`

*   `echo "$s1"`

*   `echo "$s2"`

#### Create a Secret from a Simple File

The second way to create a `Secret` is by using a simple `.txt` file. Now, either you can create the `.txt` files manually or you can use the following commands to create them (see Listing [7-14](#606829_1_En_7_Chapter.xhtml#PC16)):

*   `echo -n 'user1' > ./username.txt`

*   `echo -n 'user1password1' > ./password.txt`

```
kubectl create secret generic ha-secret-file --from-file=username.txt --from-file=password.txt
Listing 7-14
Command to Create a Secret Using a File
```

Once you have executed the command shown in Listing [7-14](#606829_1_En_7_Chapter.xhtml#PC16), you can use the following commands to check if the `Secret` object was successfully created, as shown in Figure [7-21](#606829_1_En_7_Chapter.xhtml#Fig21):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig21_HTML.jpg)

A screenshot of an execution log window. It depicts a secret object. The logs consist of names, types, data, and ages. The first log is h a secret with an age of 2 minutes and 2 seconds.

Figure 7-21

Execution logs depicting Secret object

*   `kubectl get secret`

*   `kubectl describe secret ha-secret-file`

#### Create a Secret from a Configuration/Specification File

The third way to create a `Secret` is by using a specification file. Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17) shows the template for a `Secret` object. See Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17).

```
apiVersion: v1
kind: Secret
metadata:
name: ha-secret-spec
data:
ha-username: dXNlcjE=
ha-password: dXNlcjFwYXNzd29yZDE=
type: Opaque
Listing 7-15
A Secret Object
```

The following is a detailed description of the fields mentioned in Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is a `Secret` in this case.

*   The `metadata.name` field is used to specify the name of this `Job`, which is `ha-secret-spec` in this case.

*   The `metadata.data` field is used to specify key-value pairs for the secret data. The values should be in Base64-encoded form.

*   The `metadata.type` field is used to specify what type of `Secret` object it is, which is `Opaque` in this case. The `Opaque` value indicates that any arbitrary data can be stored. The default value of this field is also `Opaque`.

The important thing to note here is that the “value” of the key-value pair is specified by the `metadata.data` field should be in Base64-encoded form; otherwise, object creation will fail with an error something like this:

```
Error from server (BadRequest): error when creating
"secret_error.yaml": Secret in version "v1" cannot be handled as a Secret: illegal base64 data at input byte 8.
```

In Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17), for the `metadata.data` field, we are using Base64-encoded values. Figure [7-22](#606829_1_En_7_Chapter.xhtml#Fig22) shows how the values were encoded/encrypted using the `base64` command.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig22_HTML.jpg)

A screenshot of an execution log window. It depicts logs of value encryptings using the base 64 command. The user and password details are given.

Figure 7-22

Execution logs depicting encoding of values for Listing [7-14](#606829_1_En_7_Chapter.xhtml#PC16)

You can put the template/specification code shown in Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the `kubectl get secret ha-secret-spec -o yaml` command to check that the `Secret` object was successfully created, as shown in Figure [7-23](#606829_1_En_7_Chapter.xhtml#Fig23).

Notice that the encoded values for keys `ha-username` and `ha-password` are the same in Figure [7-19](#606829_1_En_7_Chapter.xhtml#Fig19) and Figure [7-23](#606829_1_En_7_Chapter.xhtml#Fig23) because they are Base64-encoded values for `user1` and `user1password1`. Figure [7-19](#606829_1_En_7_Chapter.xhtml#Fig19) is for Listing [7-13](#606829_1_En_7_Chapter.xhtml#PC15), where we used plain-text values, and Figure [7-23](#606829_1_En_7_Chapter.xhtml#Fig23) is for Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17), where we used Base64-encoded values.

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig23_HTML.jpg)

A screenshot of an execution log window. It depicts a secret object with the A P I version v 1\. The username and password are given along with the type as opaque.

Figure 7-23

Execution logs depicting Secret object

### How Can You Use Secret Inside a Pod?

There are two primary approaches to using `Secret` data inside a container:

*   Populate container environment variables with `Secret` data

*   Populate a volume with `Secret` data

#### Populate Container Environment Variables with ConfigMap Data

In this demonstration, we will use the `Secret` object created with Listing [7-15](#606829_1_En_7_Chapter.xhtml#PC17). Next, let’s create a pod, as shown in Listing [7-16](#606829_1_En_7_Chapter.xhtml#PC19).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-secret-pod
spec:
containers:
- name: ha-secret-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo Hello, $HA_USERNAME!" ]
env:
- name: HA_USERNAME
valueFrom:
secretKeyRef:
name: ha-secret-spec
key: ha-username
Listing 7-16
A Pod Object Loading a Specific Key-Value Pair from Secret
```

In Listing [7-16](#606829_1_En_7_Chapter.xhtml#PC19), we are doing the following:

*   Using the `spec.containers.env.valueFrom.secretKeyRef.name` field to specify the name of the `Secret` object.

*   Using the `spec.containers.env.valueFrom.secretKeyRef.key` field to specify the key of the `Secret` object.

*   Using the `spec.containers.env.name` field, we are binding the `Secret` key to an environment variable in the pod.

You can put the template/specification code shown in Listing [7-16](#606829_1_En_7_Chapter.xhtml#PC19) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can use the following commands to check that the `Secret` object was successfully created and the container environment variable was successfully updated with `Secret` data, as shown in Figure [7-24](#606829_1_En_7_Chapter.xhtml#Fig24):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig24_HTML.jpg)

A screenshot of an execution log window. It depicts secret usage data with their name, type, data, and age. A message given below reads, Hello, user 1!

Figure 7-24

Execution logs depicting Secret usage

*   `kubectl get secret`

*   `kubectl logs ha-secret-pod -c ha-secret-pod-c-1`

Notice that in Listing [7-16](#606829_1_En_7_Chapter.xhtml#PC19) in the `spec.containers.command` field, we are using `echo Hello, $HA_USERNAME!`, and we are loading the `HA_USERNAME` environment variable based on the `ha-username` key from the `ha-secret-spec Secret` object, so that output we see in Figure [7-24](#606829_1_En_7_Chapter.xhtml#Fig24) is “Hello, user1!”

Listing [7-16](#606829_1_En_7_Chapter.xhtml#PC19) shows how you can use a specific key-value pair from the `Secret` object, but if you want to load all the key-value pairs from the `Secret` object at once, then you can create a pod, as shown in Listing [7-17](#606829_1_En_7_Chapter.xhtml#PC21). And for this demonstration, we will create a new `Secret` object as follows:

```
apiVersion: v1
kind: Pod
metadata:
name: ha-secret-all-pod
spec:
containers:
- name: ha-secret-all-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "echo Hello, $username! Your password is $password." ]
envFrom:
- secretRef:
name: ha-secret-all
Listing 7-17
A Pod Object Loading All Secret Data
```

```
kubectl create secret generic ha-secret-all --from-literal=username=user1 --from-literal=password=user1password1
```

In Listing [7-17](#606829_1_En_7_Chapter.xhtml#PC21), we are using the `spec.containers.envFrom.secretRef.name` field to specify the `Secret` object name, and all the key-value pairs present in the `Secret` are loaded as container environment variables, which can be used directly. In the `echo Hello, $username! Your password is $password.` command, we are directly using container environment variables.

Once the object from Listing [7-17](#606829_1_En_7_Chapter.xhtml#PC21) is created, you can use the following commands to check that all key-value pairs from the `Secret` object are loaded successfully, as shown in Figure [7-25](#606829_1_En_7_Chapter.xhtml#Fig25):

![](images/606829_1_En_7_Chapter/606829_1_En_7_Fig25_HTML.jpg)

A screenshot of an execution log window. It depicts secret usage data with their name, type, data, and age. A message given below reads, Hello, user 1! Your password is user 1 password 1.

Figure 7-25

Execution logs depicting Secret usage

*   `kubectl get secret`

*   `kubectl logs ha-secret-all-pod -c ha-secret-all-pod-c-1`

Notice that in Listing [7-17](#606829_1_En_7_Chapter.xhtml#PC21) in the `spec.containers.command` field, we are using `echo Hello, $username! Your password is $password.`, and we have defined `username=user1` and `password=user1password1` in the `Secret` so that the output we see in Figure [7-25](#606829_1_En_7_Chapter.xhtml#Fig25) is “Hello, user1! Your password is user1password1.”

### What Is the Difference Between ConfigMap and Secret?

The fundamental difference between `ConfigMap` and `Secret` is that `ConfigMap` is used to store configuration data in plain text, which is why it should not be used to store confidential data, while `Secret` is used to store configuration data in Base64-encoded form, which is why it can be used to store confidential data.

## Summary

In Kubernetes, you can store your data and files on a volume. A volume is analogous to a directory on your computer. Like the way you access directories on your computer to store data and files, containers use a Kubernetes volume to store data and files. A pod can have more than one volume, and volumes are always attached to pods, not containers. There are two categories of volume in Kubernetes: ephemeral and persistent.

Ephemeral volumes can be used to store data and files that can withstand pod and container restarts. An ephemeral volume gets created with the creation of the pod and gets destroyed with the deletion/restart of the pod. There are four types of ephemeral volumes: `emptyDir`, `downwardAPI`, CSI ephemeral volume, and generic ephemeral volume.

The persistent volume type provides a durable storage option to be used with Kubernetes workload resources. All the data and files stored in a persistent volume can survive both pod and container deletion and restart. `PersistentVolume` and `PersistentVolumeClaim` are Kubernetes objects that are used for attaching a volume/storage to the Kubernetes workload resources. `PersistentVolume` is the object that represents the actual storage, while `PersistentVolumeClaim` is the object that represents the claim or request for the storage.

`ConfigMap` is a Kubernetes storage object that is used to store configuration-related data. `ConfigMap` stores data only in key-value format; you cannot store data in other formats. A `ConfigMap` cannot be used to store data that is larger than 1.04 MB.

`Secret` is similar to `ConfigMap`, but unlike `ConfigMap`, which stores data in plain text, `Secret` stores data as Base64-encoded values, so `Secret` can be used to store confidential data. Like `ConfigMap`, the data format for the `Secret` object is a key-value pair, and `Secret` cannot be used to store data that is larger than 1.04 MB.

With this, we have completed our discussion on all the key development topics of Kubernetes. In the first five chapters, we had a detailed discussion on Kubernetes workload resources and related objects. In the sixth and seventh chapters, we discussed in detail two very important aspects of any computing ecosystem: networking and storage. In the next chapter, we will shift our discussion to how to efficiently manage and monitor Kubernetes clusters using health checks, probes, and resource limits.

# 8. Manage Your Kubernetes Cluster Efficiently

In the past seven chapters, we discussed all of the fundamental concepts of Kubernetes, and starting in this chapter, we will shift gears and move to other important topics such as how to efficiently manage and monitor Kubernetes clusters, best practices, and a detailed summary of all important `kubectl` commands.

Specifically, in this chapter, we will start our discussion of probes. You will learn what probes are and how we can health-check our applications and containers using probes. We will discuss types of Kubernetes probes, and we will extend that discussion to explain which probe should be used in which scenario. We will also discuss several mechanisms for executing a probe.

Next, we will discuss an important topic for any computing system: resource management. We will discuss in detail three primary ways of managing resources in Kubernetes: requests, limits, and quotas. You will learn how we can manage resources used by a container using requests and limits. A common challenge in a Kubernetes cluster is how to make sure that a pod or an application is not consuming all of the cluster or namespace resources. You will learn in detail how, using `ResourceQuota` and `LimitRange`, we can overcome this challenge.

Finally, we will discuss taints and tolerations: a way to make sure that only a certain pod gets scheduled on a certain node. You will learn how, using taints and tolerance, to use your nodes optimally.

With those high-level expectations in mind, let’s begin!

## Probes: Health Check Your Containers

In this section, we will discuss several ways to perform health checks using different kinds of probes.

### What Is a Probe?

A *probe* is a routine container health check that is performed by `kubelet` based on the configured probes. You can configure a probe if you want to check the health of the container or the application running inside the container.

`kubelet` can perform the probe by directly executing the command in the container or sending a probe request to the container.

### What Are Several Mechanisms for Performing a Probe?

There are four ways in which `kubelet` can perform a health check probe: `exec`, `httpGet`, `grpc`, and `tcpSocket`. Figure [8-1](#606829_1_En_8_Chapter.xhtml#Fig1) describes these probe mechanisms.

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig1_HTML.jpg)

An illustration of the probe mechanisms. 1, Execute a specified command inside the container. 2, Send H T T P get request to the pod. 3, Perform a remote call using g R P C. 4, Attempt a T C P connection to the pod.

Figure 8-1

Probe mechanisms

### What Are Some Outcomes of a Probe?

A probe can result in one of three outcomes.

*   *Success*: All health checks on the container are passed.

*   *Failure*: One or more health checks on the container failed.

*   *Unknown*: The outcome of the health check is unknown, and further health checks will be performed by `kubelet`.

### What Are Several Types of Probes?

There are three types of probes: liveness probe, readiness probe, and startup probe.

#### Liveness Probe

A *liveness probe* is done to check whether the container is running. In the case of a failed liveness probe, the container will be killed by `kubelet`, and then whether a new container will be created or not will depend upon the `spec.restartPolicy` field of the pod specification.

You should consider configuring a liveness probe if you want to make sure that the container is restarted in the event of a probe failure. If the process you are running inside the container has the ability to crash itself instead of going into a deadlock or hang state, then you do not need a liveness probe to kill and restart the container because `kubelet` will automatically handle the container restart based on the `spec.restartPolicy` field of the pod specification.

The default outcome of the liveness probe is `Success`.

#### Readiness Probe

A *readiness probe* is done to check whether the container is ready to accept incoming requests. In the event of a failed readiness probe, the `Endpoints` of the `Service` object will be updated to remove the pod endpoint.

You should consider configuring a readiness probe if you want to make sure that a pod receives traffic only when it is ready to accept incoming traffic. Suppose you have a pod P1 with a front-end application and a pod P2 with a back-end application, with the front-end application depending on the back-end application. In this case, you can configure a readiness probe for P1 that will not only check whether P1 is running but also whether P2 is running.

Understand these important difference between a liveness probe and a readiness probe:

*   If a liveness probe fails, Kubernetes will restart the container (subjected to the restart policy). But if a readiness probe fails, Kubernetes will stop sending traffic to the container.

*   If you want to check only whether the container itself is healthy, configure a liveness probe; however, if you also want to ensure that the container does not receive any traffic if any of its dependent services are unavailable, configure a readiness probe.

#### Startup Probe

A *startup probe* is done to check whether the application running inside the container has fully loaded. In the case of a failed startup probe, the container will be killed by `kubelet`, and then whether a new container will be created or not will depend upon the `spec.restartPolicy` field of the pod specification.

You should consider configuring a startup probe when you know that your application takes a long time to boot up. This can also be achieved by having a liveness or readiness probe with a high value in the `initialDelaySeconds` field, but configuring a startup probe is the better option.

Note

If you have configured all probes, i.e., liveness, readiness, and startup, then the liveness and readiness probes will not kick in until the startup probe is successful.

### What Are Important Configuration Parameters for Probes?

The following are important configuration parameters that are applicable to all three probes.

#### Initial Delay

The `initialDelaySeconds` field of the probe specification defines the initial delay. You can use this field to configure the amount of time the probe should wait before sending the first probe request. The default and minimum values for this field are 0 seconds.

#### Probe Period

The `periodSeconds` field of the probe specification defines the probe period. You can use this field to configure the amount of time after which the probe should be sent again. The default value for this field is 10 seconds.

#### Probe Timeout

The `timeoutSeconds` field of the probe specification defines the probe timeout. You can use this field to configure the amount of time the probe should wait before timing out automatically. The default and minimum values for this field are 1 second.

#### Success Threshold

The `successThreshold` field of the probe specification defines the success threshold of the probe. You can use this field to configure the number of times a probe should be consecutively successful to mark the probe as successful. The default and minimum values for this field are 1.

#### Failure Threshold

The `failureThreshold` field of the probe specification defines the failed threshold of the probe. You can use this field to configure the number of times a probe should be failed consecutively to mark the container as unhealthy and restart the container in the case of a liveness or startup probe.

#### Termination Grace Period

The `terminationGracePeriodSeconds` field of the probe specification defines the amount of time `kubelet` should wait before messaging the container runtime to stop the container. The default is either 1 minute or the value inherited from the `terminationGracePeriodSeconds` field of the pod specification.

Note

With Kubernetes 1.25, the `terminationGracePeriodSeconds` field can be defined in both pod and probe specifications. And if it is defined in both specifications, then the value of the probe specification will take precedence.

### Can You Create an exec Liveness Probe?

To create a liveness probe using the exec mechanism, you can create a specification, as shown in Listing [8-1](#606829_1_En_8_Chapter.xhtml#PC1).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-liveness-exec-pod
spec:
containers:
- name: ha-liveness-exec-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "touch /tmp/liveness; sleep 150; rm -f /tmp/liveness; sleep 600" ]
livenessProbe:
exec:
command:
- cat
- /tmp/liveness
initialDelaySeconds: 120
periodSeconds: 50
Listing 8-1
An exec Liveness Probe Object
```

A detailed description of the fields mentioned in Listing [8-1](#606829_1_En_8_Chapter.xhtml#PC1) follows. This is a `Pod` object, so many of the fields are already discussed in previous chapters, so we will only discuss fields related to the exec liveness probe:

*   The `spec.containers.livenessProbe` is the parent field that is used to specify the details of the liveness probe.

*   The `spec.containers.livenessProbe.exec.command` field is used to specify the command that needs to be executed as part of the probe. The command specified here gets executed inside the container.

*   The `spec.containers.livenessProbe.initialDelaySeconds` field is used to specify the initial delay before sending the first probe request, which is 120 seconds in this case.

*   The `spec.containers.livenessProbe.periodSeconds` field is used to specify the amount of time after which a probe should be sent again, which is 50 seconds in this case.

Table [8-1](#606829_1_En_8_Chapter.xhtml#Tab1) explains the command that is specified using the `spec.containers.command` field. The first two arguments, `/bin/sh` and `-c`, implicitly explain that the shell to be used is SH, and the rest is explained in Table [8-1](#606829_1_En_8_Chapter.xhtml#Tab1).

Table 8-1

Explanation of the Container Command of the Liveness Probe

| Command | Explanation |
| --- | --- |
| `touch /tmp/liveness;` | Create a file named `liveness` in the `/tmp` directory |
| `sleep 150;` | Sleep for 150 seconds |
| `rm -f /tmp/liveness;` | Remove the file named `liveness` in the `/tmp` directory |
| `sleep 600` | Sleep for 600 seconds |

The following is an explanation of what we are doing with the `exec` liveness probe mentioned in Listing [8-1](#606829_1_En_8_Chapter.xhtml#PC1):

*   After the container is created, we are executing the command specified by the `spec.containers.command` field. The command is broken down and explained in Table [8-1](#606829_1_En_8_Chapter.xhtml#Tab1). Basically, what we are doing is creating a file, sleeping for 150 seconds, and then deleting the file, so that when the probe command (`cat /tmp/liveness`) tries to access that file, it will fail.

*   Next, with the `spec.containers.livenessProbe.initialDelaySeconds` field, we have specified that we wait for 120 seconds before sending the first probe request. So, the first request is sent after 120 seconds, and at this point the `sleep 150;` command is still under effect, and `rm -f /tmp/liveness;` has not yet been executed, so the first probe request (which will execute the `cat /tmp/liveness` command) will pass.

*   Next, with the `spec.containers.livenessProbe.periodSeconds` field, we have specified that we send subsequent probe requests at intervals of 50 seconds, so the second probe request will go after 50 seconds of the first probe request. Now, at this point, the sleep of 150 seconds is already over, and `rm -f /tmp/liveness;` would have executed, so the second probe request (which will execute the `cat /tmp/liveness` command) will fail because the `/tmp/liveness` file is deleted. You can confirm that by logging into the container’s shell using the `kubectl exec -it ha-liveness-exec-pod -- /bin/bash` command, as shown in Figure [8-4](#606829_1_En_8_Chapter.xhtml#Fig4).

You can put the template/specification code shown in Listing [8-1](#606829_1_En_8_Chapter.xhtml#PC1) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the probe failed after some time and that the container was restarted a couple of times because of the same, as shown in Figures [8-2](#606829_1_En_8_Chapter.xhtml#Fig2) and [8-3](#606829_1_En_8_Chapter.xhtml#Fig3).

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig4_HTML.jpg)

An execution log indicates the liveness execution pods. The highlighted text in the first line reads tilde, forward slash, and chapter 8.

Figure 8-4

Execution logs depicting deleted /tmp/liveness file

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig3_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age details of the pods. The highlighted text in the first and the last lines read tilde, Forward Slash, and chapter 8.

Figure 8-3

Execution logs depicting pod restarts because of the failed probe

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig2_HTML.jpg)

An execution log indicates the following messages. Successfully assigned default, successfully pulled image, created container, started container, liveness probe failed, and will be restarted.

Figure 8-2

Execution logs depicting failed liveness probe

*   `kubectl describe pod ha-liveness-exec-pod`

*   `kubectl get pods`

### What Is a httpGet Liveness Probe?

Creating a liveness probe using the `httpGet` mechanism is similar to the `exec` mechanism except that in the probe specification, instead of the `spec.containers.livenessProbe.exec` field, you will use the `spec.containers.livenessProbe.httpGet` field. Listing [8-2](#606829_1_En_8_Chapter.xhtml#PC2) shows a sample specification for a liveness probe using the `httpGet` mechanism.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-liveness-http-get-pod
spec:
containers:
[...]
livenessProbe:
httpGet:
path: /livenessCheck
port: 8080
httpHeaders:
- name: ha-header
value: 10
initialDelaySeconds: 120
periodSeconds: 30
[...]
Listing 8-2
An httpGet liveness Probe Object
```

A detailed description of the fields mentioned in Listing [8-2](#606829_1_En_8_Chapter.xhtml#PC2) follows. This is a `Pod` object, so many of the fields are already discussed in previous chapters, so we will discuss only those fields related to the `httpGet`-based liveness probe.

*   The `spec.containers.livenessProbe` is the parent field that is used to specify the details of the liveness probe.

*   The `spec.containers.livenessProbe.httpGet.path` and `spec.containers.livenessProbe.httpGet.port` fields specify the server details to which the HTTP GET probe should be sent. In this case, the application running on port 8080 should be checked for the `/livenessCheck` resource. If the returned response code is either HTTP 2xx or HTTP 3xx, then it means the probe was successful; otherwise, it means the probe failed.

*   The `spec.containers.livenessProbe.httpGet.httpHeaders` field is used to specify additional HTTP headers you may want to send with the probe request.

*   The `spec.containers.livenessProbe.initialDelaySeconds` field is used to specify the initial delay before sending the first probe request, which is 120 seconds in this case.

*   The `spec.containers.livenessProbe.periodSeconds` field is used to specify the amount of time after which a probe should be sent again, which is 30 seconds in this case.

If you are having a web application, then it makes more sense to use the `httpGet` liveness probe. You can create a simple, nonprotected (outside of your `WEB-INF` directory) web resource and use it for the probe request. The same resource can also be used in general to check whether the application is running or not.

### What Is a tcpSocket liveness Probe?

Creating a liveness probe using the `tcpSocket` mechanism is similar to the other two mechanisms we have discussed so far. With the `tcpSocket` liveness probe, the `spec.containers.livenessProbe.tcpSocket` field is used to specify the probe details.

In the `tcpSocket` liveness probe, the probe request tries to establish a TCP connection with the container, and if the connection is established, then the probe is considered successful; otherwise, the probe is considered failed. Listing [8-3](#606829_1_En_8_Chapter.xhtml#PC3) shows a sample specification for a liveness probe using the `tcpSocket` mechanism.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-liveness-tcp-socket-pod
spec:
containers:
[...]
livenessProbe:
tcpSocket:
port: 8080
initialDelaySeconds: 120
periodSeconds: 30
[...]
Listing 8-3
A tcpSocket Liveness Probe Object
```

A detailed description of the fields mentioned in Listing [8-3](#606829_1_En_8_Chapter.xhtml#PC3) follows. This is a `Pod` object, so many of the fields are already discussed in previous chapters, so we will only discuss fields related to the `tcpSocket`-based liveness probe:

*   The `spec.containers.livenessProbe` is the parent field that is used to specify the details of the liveness probe.

*   The `spec.containers.livenessProbe.tcpSocket` field is used to specify the TCP socket connection details.

### Can You Create a Readiness Probe?

Creating a readiness probe is similar to creating a liveness probe, except that in the probe specification, instead of the `spec.containers.livenessProbe` field, you will use the `spec.containers.readinessProbe` field. Listing [8-4](#606829_1_En_8_Chapter.xhtml#PC4) shows a specification for a readiness probe using the `exec` mechanism.

Note

Like the `liveness` probe, the readiness probe can also be executed using the `httpGet` and `tcpSocket` mechanisms.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-readiness-exec-pod
spec:
containers:
- name: ha-readiness-exec-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "touch /tmp/readiness; sleep 150; rm -f /tmp/readiness; sleep 600;" ]
readinessProbe:
exec:
command:
- cat
- /tmp/readiness
initialDelaySeconds: 120
periodSeconds: 50
Listing 8-4
An exec Readiness Probe Object
```

A detailed description of the fields mentioned in Listing [8-4](#606829_1_En_8_Chapter.xhtml#PC4) follows. This is a `Pod` object, so many of the fields have already been discussed in previous chapters, so we will discuss only those fields related to the `exec` readiness probe:

*   The `spec.containers.readinessProbe` is the parent field that is used to specify the details of the readiness probe.

*   The `spec.containers.readinessProbe.exec.command` field is used to specify the command that needs to be executed as part of the probe. The command specified here gets executed inside the container.

*   The `spec.containers.readinessProbe.initialDelaySeconds` field is used to specify the initial delay before sending the first probe request, which is 120 seconds in this case.

*   The `spec.containers.readinessProbe.periodSeconds` field is used to specify the amount of time after which a probe should be sent again, which is 50 seconds in this case.

The following is an explanation of what we are doing with the `exec` readiness probe mentioned in Listing [8-4](#606829_1_En_8_Chapter.xhtml#PC4):

*   After the container is created, we execute the command specified in the `spec.containers.command` field. The command is broken down and already explained in Table [8-1](#606829_1_En_8_Chapter.xhtml#Tab1); the only difference is that in Table [8-1](#606829_1_En_8_Chapter.xhtml#Tab1) we have mentioned a file named `liveness`, but in this context the filename is `readiness`.

*   Next, with the `spec.containers.readinessProbe.initialDelaySeconds` field, we have specified that we wait for 120 seconds before sending the first request. So, the first request is sent after 120 seconds, and at this point the `sleep 150;` command is still under effect, and `rm -f /tmp/readiness;` has not yet been executed, so the first probe request (which will execute the `cat /tmp/readiness` command) will pass. Since the first probe request is passed, the pod will start receiving incoming traffic, and you will see the pod status as `Running` and 1/1 container ready, as shown in Figure [8-5](#606829_1_En_8_Chapter.xhtml#Fig5).

*   Next, with the `spec.containers.readinessProbe.periodSeconds` field, we have specified that we send subsequent probe requests at intervals of 50 seconds, so the second probe request will go after 50 seconds of the first probe request. Now, at this point, a sleep of 150 seconds is already over, and `rm -f /tmp/readiness;` would have executed, so the second probe request (which will execute the `cat /tmp/readiness` command) will fail because the `/tmp/readiness` file was deleted. So, the container will go from a ready to not-ready state, and you will see a container `READY` status of `0/1`, as shown in Figure [8-6](#606829_1_En_8_Chapter.xhtml#Fig6). Notice the value of the `AGE` column in the Figure.

With this, we demonstrated that when the readiness probe is successful, the container will be marked as `READY` and the pod will receive traffic. But if any subsequent readiness probe fails, then the container will be marked as not-ready, and the pod will not receive any traffic.

An important thing to note here is that until the `initialDelaySeconds` period has elapsed and the first readiness probe is fired, the container will not be in the Ready state, and you will see the container’s `READY` status at `0/1,` as shown in Figure [8-7](#606829_1_En_8_Chapter.xhtml#Fig7). Notice the value of the `AGE` column in the Figure.

As a recall

The container doesn’t accept incoming traffic until the first readiness probe is executed and passed. And in case any of the subsequent readiness probe fails, the container goes back to the not-ready state and will stop receiving any incoming traffic.

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig7_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age details of the pods. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-7

Execution logs depicting not-ready container

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig6_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age details of the pods. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-6

Execution logs depicting not-ready container

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig5_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age details of the pods. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-5

Execution logs depicting running pod and container

You can put the template/specification code shown in Listing [8-4](#606829_1_En_8_Chapter.xhtml#PC4) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the probe failed after some time and that the container went to the not-ready state, as shown in Figures [8-8](#606829_1_En_8_Chapter.xhtml#Fig8) and [8-9](#606829_1_En_8_Chapter.xhtml#Fig9):

*   `kubectl describe pod ha-readiness-exec-pod`

*   `kubectl get pods`

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig9_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age details of the pods. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-9

Execution logs depicting not-ready container

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig8_HTML.jpg)

An execution log indicates the following messages. Successfully assigned the default pod, container image already present on machine, created container, started container, and readiness probe failed.

Figure 8-8

Execution logs depicting failed readiness probe

You can also execute the `kubectl exec -it ha-readiness-exec-pod -- /bin/bash` command and confirm that the “readiness” file is deleted from the container disk, as shown in Figure [8-10](#606829_1_En_8_Chapter.xhtml#Fig10).

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig10_HTML.jpg)

An execution log indicates the readiness execution pods. The highlighted text in the first line reads tilde, forward slash, and chapter 8.

Figure 8-10

Execution logs depicting the deleted /tmp/readiness file

Now, let’s take this concept one step further and demonstrate that after the probe failure, if the “readiness” file is created manually, then the readiness probe will be marked as completed successfully. For that, you can execute the following commands and then wait for the next probe to trigger. You will notice that the container goes back to the Ready state and the `READY` column value shows `1/1`, as shown in Figure [8-11](#606829_1_En_8_Chapter.xhtml#Fig11).

*   `kubectl get pods`

*   `kubectl exec -it ha-readiness-exec-pod -- /bin/bash`

*   `cd tmp`

*   `touch readiness`

*   `ls`

*   `exit`

*   `kubectl get pods`

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig11_HTML.jpg)

An execution log indicates the name, ready, status, restarts, and age details of the pods running at different times. The highlighted text in five lines read tilde, forward slash, and chapter 8.

Figure 8-11

Execution logs depicting successful readiness probe after manually creating the file

## Resource Management: Requests, Limits, and Quotas

In this section, we will discuss concepts related to resource management. You will learn how to efficiently manage cluster resources using requests, limits, and quotas.

### What Are Requests and Limits?

In Kubernetes, two primary ways to control the resource usage of containers are Requests and Limits. Using Requests and Limits, you can control the usage of compute resources such as CPU and memory. Both Requests and Limits are specified in the container section of the pod specification, as shown in Listings [8-5](#606829_1_En_8_Chapter.xhtml#PC5) and [8-6](#606829_1_En_8_Chapter.xhtml#PC6); therefore, they are applicable at the container level. And you can specify them for one, two, or all of the pod's containers.

Suppose you want to ensure that each container starts with a specific amount of memory and/or CPU time. You can do so with `requests`. You can configure `requests` details for a container using the `spec.containers[*].resources.requests` field of the pod specification. Listing [8-5](#606829_1_En_8_Chapter.xhtml#PC5) shows a sample `request` configuration.

In Listing [8-5](#606829_1_En_8_Chapter.xhtml#PC5), the `resources.requests.memory` field specifies that the container should start with 256 MB of memory. The `resources.requests.cpu` field specifies that the container should start with 200 millicores of CPU.

```
apiVersion: v1
kind: Pod
[...]
spec:
containers:
[...]
resources:
requests:
memory: "256M"
cpu: ".2"
[...]
Listing 8-5
A Sample Request Configuration for the Pod
```

Suppose you want to ensure that the container never breaches a certain amount of memory and/or CPU time during its lifetime. You can do so with `limits`. You can configure `limits` detail for a container using the `spec.containers[*].resources.limits` field of the pod specification. Listing [8-6](#606829_1_En_8_Chapter.xhtml#PC6) shows a sample `limits` configuration.

In Listing [8-6](#606829_1_En_8_Chapter.xhtml#PC6), the `resources.limits.memory` field specifies that the container should not consume more than 512 MB of memory during its lifetime. The `resources.limits.cpu` field specifies that the container should not consume more than 1 CPU (1,000 millicores) during its lifetime.

```
apiVersion: v1
kind: Pod
[...]
spec:
containers:
[...]
resources:
limits:
memory: "512M"
cpu: "1.0"
[...]
Listing 8-6
A Sample Limit Configuration for the Pod
```

Note

If you have specified the `limits` configuration but have not specified the `requests` configuration and there is no admission controller that adds a default `requests` configuration, then the values specified by the `limits` configuration are used as the default values for the `requests` configuration.

#### How Are Requests and Limits Handled by the Kubernetes Controller?

When you specify a `requests` configuration, `kube-scheduler` makes sure that the pod gets scheduled only on a node that can provide the requested compute resources. If `kube-scheduler` is not able to find a node matching the requested compute resources, then the pod will not get scheduled.

When you specify a `limits` configuration, `kubelet` makes sure that the container never breaches the specified limits during its lifetime.

Note

If the node has sufficient availability, a container can use more compute resources than specified by the `requests` configuration. But a container cannot breach the limits specified by the `limits` configuration.

#### What Are the Base Units of Compute Resources in Kubernetes?

The CPU resources are specified in the CPU units, and one Kubernetes CPU unit is equal to 1 physical or virtual core. CPU units are interpreted in absolute terms; that’s why 500m CPU units would mean the same in single-core or multicore servers. There are two ways to specify CPU units, as shown in Table [8-2](#606829_1_En_8_Chapter.xhtml#Tab2).

The memory resources are specified in bytes. You can also use the usual memory units such as megabytes or kilobytes. Table [8-2](#606829_1_En_8_Chapter.xhtml#Tab2) shows a few memory unit examples.

Table 8-2

Different Ways to Specify Compute Resources

| Command | Explanation |
| --- | --- |
| `cpu: "500m"` | This means 500 millicpu/millicore. It is equivalent to specifying `.5`. |
| `cpu: ".5"` | This means 500 millicpu. It is equivalent to specifying `500m`. |
| `cpu: "1.0"` | This means one CPU core. It is equivalent to specifying `1000m`. |
| `memory: "512Mi"` | This means 512 mebibytes (or 536.87 megabytes). |
| `memory: "512M"` | This means 512 megabytes. |
| `memory: "512m"` | This means .512 bytes. |

Remember

In Kubernetes, while specifying compute resource units, “m” represents milli. Therefore, when you specify `cpu:500m`, it means .5 CPU; and when you specify `memory:500m`, it means .5 bytes. Do not confuse “m” with megabytes, especially while specifying memory.

#### What Happens When a Node Is Running Short on Compute Resources?

Suppose a container gets scheduled on a node and is running fine, but at some point its memory requirement increases, and the node doesn’t have a sufficient amount of memory available to cater to the increasing requirements of the container; then the pod might get evicted from the node.

### What Are Resource Quotas?

Resource quotas are a way to put a threshold on the aggregate resource usage per namespace in the cluster. Simply put, resource quotas are used to ensure that objects in a single namespace do not hog all the cluster resources. With resource quotas in place, each namespace can use only a certain amount of cluster resources.

You can create a resource quota using the `ResourceQuota` object. Listing [8-7](#606829_1_En_8_Chapter.xhtml#PC7) shows a sample `ResourceQuota` configuration.

```
apiVersion: v1
kind: ResourceQuota
metadata:
name: ha-resource-quota
spec:
hard:
requests.cpu: "500m"
requests.memory: 500Mi
limits.cpu: "1000m"
limits.memory: 1Gi
Listing 8-7
A Resource Quota Configuration
```

The following is a detailed description of the fields mentioned in Listing [8-7](#606829_1_En_8_Chapter.xhtml#PC7):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is resource quota in this case.

*   The `metadata.name` field is used to specify the name of this object, which is `ha-resource-quota` in this case.

*   The `spec.hard.requests.cpu` field is used to put a threshold on the aggregate of all CPU requests (`requests.cpu`) made by all the pods in the namespace. In this case, the value is 500m, meaning that the aggregate of all CPU requests from all the pods in the namespace should not be higher than 500 millicpu.

*   The `spec.hard.requests.memory` field is used to put a threshold on the aggregate of all memory requests (`requests.memory`) made by all the pods in the namespace. In this case, the value is 500 Mi, meaning that the aggregate of all memory requests from all the pods in the namespace should not be higher than 500 Mi.

*   The `spec.hard.limits.cpu` field is used to put a threshold on the aggregate of all CPU limits (`limits.cpu`) for all the pods in the namespace. In this case, the value is 1000m, meaning that the aggregate of all CPU limits from all the pods in the namespace should not be higher than 1000 millicpu or 1 CPU.

*   The `spec.hard.limits.memory` field is used to put a threshold on the aggregate of all memory limits (`limits.memory`) for all the pods in the namespace. In this case, the value is 1 Gi, meaning that the aggregate of all memory limits from all the pods in the namespace should not be higher than 1 Gi.

Suppose you have a Kubernetes cluster with 30 GB of available memory, and there are three applications in the cluster; say you want to ensure that objects of no particular application are hogging the cluster memory. There are two ways to accomplish this.

*   *Using* *ResourceQuota*: You can create three distinct namespaces, one for each application, and then create resource quotas with a 10 GB memory limit for each namespace, to equally divide the cluster resources.

*   *Using* *limits*: You can use the `spec.containers[*].resources.limits` field of the pod specification to specify the memory limits.

Note

Resource quotas are always applicable at the namespace level. And if you have not explicitly specified the namespace while creating the resource quota, then it will be applicable to whichever is the default namespace.

Remember

Once you have created a resource quota to manage CPU and/or memory requests and limits for the namespace, all the pods that would get created in the namespace must explicitly specify their CPU and/or memory request and limit; otherwise, the pod might not get scheduled.

#### Which Compute Resources Can Be Controlled Using Resource Quotas?

Resource quotas can be used to control server memory, CPU time, and storage. Figure [8-12](#606829_1_En_8_Chapter.xhtml#Fig12) shows a high-level classification of resource quotas.

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig12_HTML.jpg)

An illustration of the compute resource quotas. The compute quotas on the left are requests c p u, requests memory, limits c p u, and limits memory. The storage quotas on the right are requests storage, requests ephemeral storage, and limits ephemeral storage.

Figure 8-12

Resource quotas classification

### What Are Limit Ranges?

In the previous section, you learned that by using resource quotas, you can control the aggregate resource usage per namespace so that objects from one namespace do not hog the cluster resources while the objects from other namespaces starve for the cluster resources. But there are still chances that an object within the namespace hogs all namespace resources, while other objects starve for namespace resources. This is where limit ranges come into play. Using limit ranges, you can ensure that a single pod does not hog all the namespace resources.

You can create a limit range using the `LimitRange` object. Listing [8-8](#606829_1_En_8_Chapter.xhtml#PC8) shows a sample `LimitRange` configuration.

```
apiVersion: v1
kind: LimitRange
metadata:
name: ha-limit-range-all
spec:
limits:
- default:
memory: 800Mi
cpu: "800m"
defaultRequest:
memory: 600Mi
cpu: "600m"
max:
cpu: "1500m"
memory: 1500Mi
min:
cpu: "100m"
memory: 100Mi
type: Container
Listing 8-8
A Limit Range Configuration
```

The following is a detailed description of the fields mentioned in Listing [8-8](#606829_1_En_8_Chapter.xhtml#PC8):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is the limit range in this case.

*   The `metadata.name` field is used to specify the name of this object, which is `ha-limit-range-all` in this case.

*   The `spec.limits.default` field is used to specify the default CPU and memory limits (`spec.containers.resources.limits`) for the pod.

*   The `spec.limits.defaultRequest` field is used to specify the default CPU and memory requests (`spec.containers.resources.requests`) for the pod.

*   The `spec.limits.max` field is used to specify the maximum CPU and memory that can be requested by the pod. In this case, we have mentioned that every pod can request a maximum of 1500 millicpu and a maximum memory of 1500 Mi.

*   The `spec.limits.min` field is used to specify the minimum CPU and memory that should be requested. In this case, we have mentioned that every pod should request a minimum of 100 millicpu and a minimum memory of 100 Mi.

Note

The limit range is always applicable at the namespace level. If you have not explicitly specified the namespace while creating the limit range, then it will be applicable to whichever is the default namespace.

#### What Is the Difference Between Resource Quotas and Limit Ranges?

Resource quotas are used to put a threshold on the aggregate of compute resources that can be requested by all the objects in the namespace within the cluster. And limit ranges are used to put a threshold on the amount of compute resources that can be requested by a pod within the namespace.

So, if you want to ensure that the aggregate of all the objects in the namespace within a cluster is not requesting more than a certain amount of compute resources, then you should use resource quotas. And if you want to ensure that a pod within a namespace is not requesting more than a certain amount of compute resources, then you should use limit ranges.

### Can You Create a Pod with Explicit CPU and Memory Requests and Limits?

To specify the minimum amount of CPU and memory the pod should receive upon creation, you can use the `resources.requests` field of the pod specification. To specify the maximum amount of CPU and memory the pod can receive during its lifetime, you can use the `resources.limits` field of the pod spec. See Listing [8-9](#606829_1_En_8_Chapter.xhtml#PC9).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-requests-limits-pod
spec:
containers:
- name: ha-requests-limits-pod-c-1
image: nginx:1.10.1
command: [ "/bin/sh", "-c", "touch /tmp/readiness; sleep 180; rm -f /tmp/readiness; sleep 180; touch /tmp/readiness; sleep 180;" ]
resources:
limits:
cpu: "500m"
memory: "700Mi"
requests:
cpu: "500m"
memory: "700Mi"
Listing 8-9
A Pod Object with CPU and Memory Configuration
```

You can put the template/specification code shown in Listing [8-9](#606829_1_En_8_Chapter.xhtml#PC9) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the object is created, you can run the following commands to check that the pod is created with the specified CPU and memory configuration, as shown in Figure [8-13](#606829_1_En_8_Chapter.xhtml#Fig13):

*   `kubectl get pods`

*   `kubectl describe pod ha-requests-limits-pod`

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig13_HTML.jpg)

An execution log includes the container I D, image, image I D, port, host port, state, started, ready, restart count, c p u, ephemeral storage, memory, limits, requests, and environment. A curly bracket covers the limits and requests.

Figure 8-13

Execution logs depicting specified resource configuration

Notice in Figure [8-13](#606829_1_En_8_Chapter.xhtml#Fig13) that the requests and limits values are the same as specified in Listing [8-9](#606829_1_En_8_Chapter.xhtml#PC9). These are the requests and limits values with which the pod was created. In Listing [8-9](#606829_1_En_8_Chapter.xhtml#PC9), we specified the same values for requests and limits; therefore in Figure [8-13](#606829_1_En_8_Chapter.xhtml#Fig13), you see the same values. But commonly, you wouldn’t do that, in which case the request and limit values with which the pod will get created will be somewhere between the `resources.requests` and `resources.limits` values.

You can also execute the `kubectl top pod ha-requests-limits-pod` command and verify that the pod is not using more resources than the specified limits, as shown in Figure [8-14](#606829_1_En_8_Chapter.xhtml#Fig14). These are the point-in-time CPU and memory values used by the pod.

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig14_HTML.jpg)

An execution log indicates the name, C P U cores, and memory bytes of the requests and limits pod. The highlighted text in the first and the last line read tilde, forward slash, and chapter 8.

Figure 8-14

Execution logs depicting real-time pod usage

### What Happens When You Create a Pod with Unreasonably High Requests and Limits?

If you try to create a pod with requests (`spec.containers.resources.requests`) and limits (`spec.containers.resources.limits`) that are too high and such resources are not available with the node, then the scheduling for that pod will fail with an error.

To demonstrate this, let’s create a pod object, as shown in Listing [8-10](#606829_1_En_8_Chapter.xhtml#PC10).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-too-high-resource-requests-pod-failure
spec:
containers:
- name: ha-too-high-resource-requests-pod-failure-c-1
image: nginx:1.10.1
resources:
limits:
memory: "500Gi"
cpu: "100"
requests:
memory: "500Gi"
cpu: "100"
Listing 8-10
A Pod Object with Resource Requests That Are Too High
```

In Listing [8-10](#606829_1_En_8_Chapter.xhtml#PC10), we are requesting 500Gi of memory and 100 CPUs, which cannot be available with any node in normal circumstances.

You can put the template/specification code shown in Listing [8-10](#606829_1_En_8_Chapter.xhtml#PC10) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. You will see that the pod scheduling fails due to an error message something like “Kubernetes rejected the request because it violates one or more constraints.” Depending on the Kubernetes distribution you are using, that error message could be different, but the detailed error message would clearly indicate that scheduling failed because the pod was requesting resources that were higher than the allowed limits.

### What Happens When You Create a Pod That Breaches Resource Quota Limits?

If you try to create a pod that breaches the limits specified by the resource quota object, the scheduling for that pod will fail with an error.

To demonstrate this, let’s create the resource quota object as shown in Listing [8-7](#606829_1_En_8_Chapter.xhtml#PC7) and the pod object as shown in Listing [8-11](#606829_1_En_8_Chapter.xhtml#PC11).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-resource-quota-failure-pod
spec:
containers:
- name: ha-resource-quota-failure-pod-c-1
image: nginx:1.10.1
resources:
limits:
memory: "1.1Gi"
cpu: "1100m"
requests:
memory: "600Mi"
cpu: "600m"
Listing 8-11
A Pod Object That Breaches Resource Quota Limits
```

In this `Pod` object of Listing [8-11](#606829_1_En_8_Chapter.xhtml#PC11), we have mentioned requests (`spec.containers.resources.requests`) and limits (`spec.containers.resources.limits`) that breach the resource quota limits defined in the resource quota object of Listing [8-7](#606829_1_En_8_Chapter.xhtml#PC7). So, the expectation is that when we try to create this pod object, it will fail because of resource quota limits.

First, create the resource quota object of Listing [8-7](#606829_1_En_8_Chapter.xhtml#PC7) and then try to create the pod object of Listing [8-11](#606829_1_En_8_Chapter.xhtml#PC11) by using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. You will see that the pod creation fails with an error, as shown in Figure [8-15](#606829_1_En_8_Chapter.xhtml#Fig15). Notice in Figure [8-15](#606829_1_En_8_Chapter.xhtml#Fig15) that the resource quota thresholds are the same as those mentioned in Listing [8-7](#606829_1_En_8_Chapter.xhtml#PC7).

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig15_HTML.jpg)

An execution log indicates the forbidden error from the server when creating the pod, exceeded quota, and limited requests. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-15

Execution logs depicting failed pod scheduling due to exceeded resource quota limits

### How to Automatically Assign Default Requests and Limits for Pods?

If you want to automatically assign default requests (`spec.containers.resources.requests`) and limits (`spec.containers.resources.limits`) for all the pods getting created in the namespace, you can use the `LimitRange` object to do so.

To demonstrate this, let’s create the limit range object as shown in Listing [8-12](#606829_1_En_8_Chapter.xhtml#PC12) and a pod object as shown in Listing [8-13](#606829_1_En_8_Chapter.xhtml#PC13).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-no-requests-limits-pod
spec:
containers:
- name: ha-nginx-no-requests-limits-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 8-13
A Pod Object Without Any Requests and Limits Values
```

```
apiVersion: v1
kind: LimitRange
metadata:
name: ha-limit-range-defaults
spec:
limits:
- default:
memory: 800Mi
cpu: "800m"
defaultRequest:
memory: 600Mi
cpu: "600m"
type: Container
Listing 8-12
A Limit Range Object for Assigning Default Values
```

In Listing [8-12](#606829_1_En_8_Chapter.xhtml#PC12), the `spec.limits.default` field is used to specify the default CPU and memory limits (`spec.containers.resources.limits`), while the `spec.limits.defaultRequest` field is used to specify the default CPU and memory requests (`spec.containers.resources.requests`).

You can put the template/specification code shown in Listings [8-12](#606829_1_En_8_Chapter.xhtml#PC12) and [8-13](#606829_1_En_8_Chapter.xhtml#PC13) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. First, you should create the limit range object and then the pod object. Once both the objects are created, you can run the following commands to check that the pod got created with some default values that are between the `spec.limits.defaultRequest` and `spec.limits.default` values mentioned in Listing [8-12](#606829_1_En_8_Chapter.xhtml#PC12):

*   `kubectl describe pod ha-nginx-no-requests-limits-pod`

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig16_HTML.jpg)

An execution log indicates the container I D, image, image I D, port, host port, state, started, ready, restart count, limits and requests with c p u, ephemeral storage, and memory, and environment. A curly bracket covers the limits and requests.

Figure 8-16

Execution logs depicting default CPU and memory values

### How Do You Define Minimum and Maximum CPU and Memory Constraints for Pods?

If you want to define constraints on the minimum and maximum CPU and memory pods can receive during their life cycle, you can use the `LimitRange` object.

To demonstrate this, let’s create the `LimitRange` object, as shown in Listing [8-14](#606829_1_En_8_Chapter.xhtml#PC14). To see what happens if we try to create a pod that breaches these values, let’s reuse the pod object we created as part of Listing [8-11](#606829_1_En_8_Chapter.xhtml#PC11).

```
apiVersion: v1
kind: LimitRange
metadata:
name: ha-limit-range-min-max
spec:
limits:
- max:
cpu: "500m"
memory: 500Mi
min:
cpu: "100m"
memory: 100Mi
type: Container
Listing 8-14
A Limit Range Object with Minimum and Maximum Resource Values
```

Notice that in the `LimitRange` object of Listing [8-14](#606829_1_En_8_Chapter.xhtml#PC14), we have defined the maximum CPU as 500m and the maximum memory as 500Mi, while in the `Pod` object of Listing [8-11](#606829_1_En_8_Chapter.xhtml#PC11), we have defined the CPU request as 600m and the memory request as 600Mi. So, the expectation is that the pod creation should fail.

Once you have created the `LimitRange` object of Listing [8-14](#606829_1_En_8_Chapter.xhtml#PC14), you can execute the `kubectl describe limitrange/ha-limit-range-min-max` command to verify that the `LimitRange` object is created with specified values, as shown in Figure [8-17](#606829_1_En_8_Chapter.xhtml#Fig17). Additionally, notice that we didn’t define the default values in the `LimitRange` object, but the values of the `spec.limits.max` field got automatically assigned as the default value. However, from a technical perspective, it is possible to define separate values for minimum, maximum, and default values, as shown in the `LimitRange` object of Listing [8-8](#606829_1_En_8_Chapter.xhtml#PC8).

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig17_HTML.jpg)

An execution log indicates the name, namespace, type, resource, minimum, maximum, default request, default limit, and maximum limit.

Figure 8-17

Execution logs depicting limit range values

Now, if you try to create the pod object from Listing [8-11](#606829_1_En_8_Chapter.xhtml#PC11), pod creation will fail with an error, as shown in Figure [8-18](#606829_1_En_8_Chapter.xhtml#Fig18). This is consistent with our expectations because we are attempting to create a pod that requests more compute resources than allowed by the `LimitRange`.

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig18_HTML.jpg)

An execution log indicates the error from the server when creating a pod, failure pod, and maximum c p u and memory usage per container. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-18

Execution logs depicting failed pod creation

Note

`LimitRange` can be used to specify both the default CPU and memory values as well as the minimum and maximum CPU and memory values for the pods. Using the `spec.limits.default` and `spec.limits.defaultRequest` fields, you can assign default values. Using the `spec.limits.min` and `spec.limits.max` fields, you can assign the minimum and maximum values.

The `LimitRange` object created in Listing [8-14](#606829_1_En_8_Chapter.xhtml#PC14) specifies the minimum and maximum amounts of CPU and memory that any pod in the namespace can request, whereas the `LimitRange` object created in Listing [8-12](#606829_1_En_8_Chapter.xhtml#PC12) sets default CPU and memory values if the pod doesn’t explicitly specify values.

### What Happens When You Create a Pod Without Any Explicit CPU and Memory Requests and Limits?

There could be two scenarios for this.

*   There is no resource quota for the namespace.

*   There is a resource quota for the namespace.

#### There Is No Resource Quota for the Namespace

This is a straightforward scenario: if there is no resource quota for the namespace and you try to create a pod without any explicit CPU and memory requests (`spec.containers.resources.requests`) or limits (`spec.containers.resources.limits`), then the pod creation will be successful because there is no resource quota that can be breached by the pod.

And the default values specified by an admission controller or a `LimitRange` object will determine the requests and limit values received by the pod.

#### There Is a Resource Quota for the Namespace

If there is a resource quota for the namespace and you try to create a pod without any explicit CPU and memory requests (`spec.containers.resources.requests`) and limits (`spec.containers.resources.limits`), then whether the pod will get created or not will depend on the default values getting assigned to the pod. If the default values don’t breach the aggregate limits specified by the ResourceQuota, then the pod will be created successfully; otherwise, the pod creation will fail.

Recall

There are two ways to assign default requests and limits values to a pod: first, using LimitRange, and second, using an admission controller.

### What Is Pod Priority, and How Is It Useful?

Pod priority defines the priority of the pod. The Kubernetes controller will try to schedule the pods in order of their defined priority; pods with higher priority are scheduled first. The `PriorityClass` object can be used to create the priority, and the `spec.priorityClassName` field of the pod specification can be used to link the pod to this priority object.

Suppose you have many pods in your cluster, and you know that not all pods are of the same importance; a few pods are of higher importance than others. In this case, you can assign a priority to each pod so that when the Kubernetes controller schedules the pods and the node is low on resources, then the pods with a higher priority will get scheduled first.

#### Can You Demonstrate the Use of a Priority Object?

To demonstrate how to assign priority to pods, you can create a `PriorityClass` object as shown in Listing [8-15](#606829_1_En_8_Chapter.xhtml#PC15) and a pod object as shown in Listing [8-16](#606829_1_En_8_Chapter.xhtml#PC16).

```
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
name: ha-high-priority
value: 100
globalDefault: false
description: "This priority class is for important pods."
Listing 8-15
A Pod Priority Object
```

The following is a detailed description of the fields mentioned in Listing [8-15](#606829_1_En_8_Chapter.xhtml#PC15):

*   The `kind` field is used to specify what kind of Kubernetes object it is, which is the priority class in this case.

*   The `metadata.name` field is used to specify the name of this object, which is `ha-high-priority` in this case. This priority object name gets referenced in the pod object.

*   The `value` field is used to specify a 32-bit integer. This is the field that determines priority. The higher the value, the higher the priority.

*   The `globalDefault` field is used to specify whether this is the default priority class. If this field has the value `true`, it means that this priority class should be linked to pods that do not explicitly specify priority. This is an optional field.

*   The `description` field is used to put some text describing the purpose of the object.

    ```
    apiVersion: v1
    kind: Pod
    metadata:
    name: ha-high-priority-pod
    spec:
    containers:
    - name: ha-high-priority-pod-c-1
    image: nginx:1.10.1
    priorityClassName: ha-high-priority
    Listing 8-16
    A Pod Object with an Associated Priority Class
    ```

In Listing [8-16](#606829_1_En_8_Chapter.xhtml#PC16), notice that the `spec.priorityClassName` field value is the same as the priority class object of Listing [8-15](#606829_1_En_8_Chapter.xhtml#PC15).

You can put the template/specification code shown in Listings [8-15](#606829_1_En_8_Chapter.xhtml#PC15) and [8-16](#606829_1_En_8_Chapter.xhtml#PC16) in a YAML file and execute it using the `kubectl create -f <<<YAML_FILE_NAME>>>` command. Once the objects are created, you can run the following commands to check that the priority class object was successfully created and the pod was linked with the specified priority class object, as shown in Figures [8-19](#606829_1_En_8_Chapter.xhtml#Fig19) and [8-20](#606829_1_En_8_Chapter.xhtml#Fig20):

*   `kubectl get priorityclass`

*   `kubectl get pod ha-high-priority-pod -o custom-columns='POD_NAME:.metadata.name, PRIORITY_CLASS_NAME:.spec.priorityClassName, PRIORITY_VALUE:.spec.priority'`

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig20_HTML.jpg)

An execution log indicates the priority class name, priority value, and pod name. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-20

Execution logs depicting pod priority

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig19_HTML.jpg)

An execution log indicates the name, value, global default, and age details of the priority class. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-19

Execution logs depicting priority class objects

#### How Can You Ensure That a Certain Pod Gets Deleted Before Any Other Pod?

Pod priority can be used to ensure this.

Assume you have five pods running and want to ensure that a specific pod is deleted before any other pods if Kubernetes needs to delete a pod. In this case, you can create two priority classes: `POD_HIGH` and `POD_LOW`. Attach the `POD_LOW` priority class to the pod that should be deleted before any other pod.

#### Can You Have Two Priority Classes as the Global Default?

No, there can be only one `PriorityClass` object with the `globalDefault` value of `true`. If you try to set another `PriorityClass` as the global default, then the object creation will fail, as shown in Figure [8-21](#606829_1_En_8_Chapter.xhtml#Fig21).

![](images/606829_1_En_8_Chapter/606829_1_En_8_Fig21_HTML.jpg)

An execution log indicates the priority class error from the server when creating a pod. The highlighted text in the first and the last lines read tilde, forward slash, and chapter 8.

Figure 8-21

Execution logs depicting failed PriorityClass object creation

#### What Happens If You Delete an Existing Priorityclass Object?

Deleting an existing `PriorityClass` object that is being referenced by some running pods will not have any impact on those running pods. It is just that the new pods cannot use the deleted `PriorityClass` object’s name.

#### Will a Low-Priority Pod Get Deleted to Make Way for a High-Priority Pod?

Yes, if the Kubernetes controller is not able to schedule a high-priority pod, then the scheduler will search for low-priority pods that can be removed so that the high-priority pod can get scheduled.

#### Do Low-Priority Pods Get Evicted from the Node Right Away?

No, the low-priority pods do not get evicted from the node right away. If the pod has a `spec.terminationGracePeriodSeconds` value specified, then the pod will get evicted only once the grace period has elapsed.

Tip

Keep the `spec.terminationGracePeriodSeconds` of low-priority pods at a low value so that low-priority pod eviction and high-priority pod scheduling can occur quickly.

## Taints and Tolerations

In this section, we will discuss concepts related to taints and tolerations: a way to make sure that only a certain pod gets scheduled on a certain node.

### What Are Taints and Tolerations?

Simply put, Taints and Tolerations are used to avoid scheduling certain pods on certain nodes. You can add a taint to a node, and then only those pods can get scheduled on the node that can tolerate the taint. Taints are added to the node, and tolerations are specified by the pod specs.

You can add a taint to a node using the `kubectl taint` command. And you can add toleration to a pod using the `spec.tolerations` field of the pod specification. For example, if you have a node named `ha-node`, you can use the command shown in Listing [8-17](#606829_1_En_8_Chapter.xhtml#PC17) to add a dummy taint.

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
Listing 8-17
Command to Add the Taint to a Node
```

Once this command is executed, the node `ha-node` gets tainted, and then only those pods can get scheduled on this node that can tolerate this pod. Now, to add toleration to a pod, you can use the `spec.tolerations` field, as shown in Listing [8-18](#606829_1_En_8_Chapter.xhtml#PC18).

```
[...]
tolerations:
- key: "tk1"
operator: "Equal"
value: "tv1"
effect: "NoSchedule"
[...]
Listing 8-18
A Sample Toleration for the Pod
```

Listing [8-18](#606829_1_En_8_Chapter.xhtml#PC18) specifies that this pod has toleration for a taint with the key as `tk1`, the value as `tv1`, and the effect as `NoSchedule`.

Note

The presence of matching toleration on the pod does not guarantee that the pod will be scheduled on the node with a matching taint because the Kubernetes scheduler will still perform additional checks to determine whether the pod can be scheduled on the node.

#### What Is a Use Case for Taints and Tolerations?

One of the good use cases for taints and tolerations is when you want to ensure that your node is getting optimally utilized and that not just any pod gets scheduled on the node.

For example, if you have a node with an optimized GPU processor and you want to ensure that only those pods get scheduled on this node that needs GPU processing. In this case, you can define a taint `hardware=GPU:NoSchedule` on the node and then have a matching toleration on only those pods that need GPU processing.

#### How Are Tolerations Matched Against Taints?

If the taint key-value pair and `effect` match with the key-value pair and `effect` of the tolerations, then it is considered a match. The `effect` must be an exact match. However, the key-value pair matching rules are a bit relaxed and explained in Table [8-3](#606829_1_En_8_Chapter.xhtml#Tab3).

Note

If you use the `Exists` operator, there will always be a match as long as the keys between the taints and tolerations match. In fact, if you are using the operator as `Exists`, you should not use the `value` field in the configuration.

Table 8-3

Taint-Toleration Key-Value Pair Matching Rules

| Taint Key-Value | Toleration Key-Value | Explanation |
| --- | --- | --- |
| `tk1=tv1` | `key: "tk1"``operator: "Equal"``value: "tv1"` | This is a match because the operator is `Equal` and the key-value pairs are matching. |
| `tk1=tv1` | `key: "tk2"``operator: "Equal"``value: "tv2"` | This is not a match because the operator is `Equal` and the key-value pairs are not matching. |
| `tk1=tv1` | `key: "tk1"``operator: "Exists"` | This is a match because when the operator is `Exists`, then there is no need for a `value` field. |
| `tk1=tv1``tk2=tv2``tk3=tv3` | `key: ""``operator: "Exists"` | This pod toleration configuration will match all types of taints because when the operator is `Exists` and there is no value for the `key` field, then it becomes a global toleration that matches all types of taints. |

#### How Can You Remove a Taint from the Node?

A taint can be removed by appending a minus (-) sign to the end of the `kubectl taint` command. For example, if you want to remove the taint added as part of Listing [8-17](#606829_1_En_8_Chapter.xhtml#PC17), you can execute the command as shown in Listing [8-19](#606829_1_En_8_Chapter.xhtml#PC19).

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule-
Listing 8-19
Command to Remove the Taint from a Node
```

### What Are the Different Effects of Taints And Tolerations?

There are three values that can be used with the `effect` field of taints and tolerations: `NoSchedule`, `PreferNoSchedule`, and `NoExecute`.

#### NoSchedule

A value of `NoSchedule` means that if the pod's toleration does not match the node’s taints, the pod should not be scheduled on that node.

#### PreferNoSchedule

A value of `PreferNoSchedule` means that if the pod’s toleration does not match the node’s taints, the pod should “preferably” not be scheduled on that node. In the case of `PreferNoSchedule`, there is no hard constraint that the pod must not get scheduled; the pod may be scheduled if the scheduler deems it necessary.

#### NoExecute

A value of `NoExecute` has the same effect as `NoSchedule`. But in addition, a running pod can get evicted from the node if a taint with the `NoExecute` effect is added to the node and the pod doesn’t have a matching toleration.

### Can a Node Have More Than One Taint?

Yes, you can add more than one taint to a node.

#### What Happens If There Is More Than One Taint on the Node?

If there is more than one taint on the node, then only those pods can be scheduled on the node that can tolerate all the taint.

To demonstrate how multiple taints and tolerations work, let’s add two taints to a node as shown in Listing [8-20](#606829_1_En_8_Chapter.xhtml#PC20), and let’s create a pod with tolerations, as shown in Listing [8-21](#606829_1_En_8_Chapter.xhtml#PC21).

```
apiVersion: v1
kind: Pod
metadata:
name: ha-taint-toleration-pod-1
spec:
containers:
- name: ha-taint-toleration-pod-c-1
image: nginx:1.10.1
tolerations:
- key: "tk1"
operator: "Equal"
value: "tv1"
effect: "NoSchedule"
- key: "tk2"
operator: "Equal"
value: "tv2"
effect: "NoSchedule"
Listing 8-21
A Pod Object with Tolerations Configuration
```

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
kubectl taint nodes ha-node tk2=tv2:NoSchedule
Listing 8-20
Node Taints
```

The following is an explanation of what we are doing in Listings [8-20](#606829_1_En_8_Chapter.xhtml#PC20) and [8-21](#606829_1_En_8_Chapter.xhtml#PC21).

`What this configuration` `tells us:`

*   To the node named `ha-node`, two taints are added: the first is `tk1=tv1:NoSchedule`, and the second is `tk2=tv2:NoSchedule`.

*   In the pod, two tolerations are specified: the first with key-value `tk1=tv1` and effect `NoSchedule`, and the second with key-value `tk2=tv2` and effect `NoSchedule`.

`What is the outcome of this configuration:`

*   The first toleration of the pod matches the first taint of the node, and the second toleration of the pod matches the second taint of the node.

*   Therefore, the pod shown in Listing [8-21](#606829_1_En_8_Chapter.xhtml#PC21) can get scheduled on node `ha-node`.

Listings [8-20](#606829_1_En_8_Chapter.xhtml#PC20) and [8-21](#606829_1_En_8_Chapter.xhtml#PC21) are for the positive scenario of multiple taints and tolerations, where the pod gets scheduled on the node. Now let’s demonstrate the negative scenario using Listings [8-22](#606829_1_En_8_Chapter.xhtml#PC22) and [8-23](#606829_1_En_8_Chapter.xhtml#PC23), where the pod doesn’t get scheduled on the node.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-taint-toleration-pod-2
spec:
containers:
- name: ha-taint-toleration-pod-c-1
image: nginx:1.10.1
tolerations:
- key: "tk1"
operator: "Equal"
value: "tv1"
effect: "NoSchedule"
- key: "tk2"
operator: "Equal"
value: "tv2"
effect: "NoSchedule"
Listing 8-23
A Pod Object with Tolerations Configuration
```

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
kubectl taint nodes ha-node tk2=tv2:NoSchedule
kubectl taint nodes ha-node tk3=tv3:NoExecute
Listing 8-22
Node Taints
```

The following is an explanation of what we are doing in Listings [8-22](#606829_1_En_8_Chapter.xhtml#PC22) and [8-23](#606829_1_En_8_Chapter.xhtml#PC23).

`What this configuration tells us:`

*   To the node named `ha-node`, three taints are added: the first is `tk1=tv1:NoSchedule`, the second is `tk2=tv2:NoSchedule`, and the third is `tk3=tv2:NoExecute`.

*   In the pod, two tolerations are specified: the first with key-value `tk1=tv1` and effect `NoSchedule`, and the second with key-value `tk2=tv2` and effect `NoSchedule`.

`What is the outcome of this configuration:`

*   The first toleration of the pod matches the first taint of the node, and the second toleration of the pod matches the second taint of the node. However, there is no matching toleration for the third taint of the node.

*   Therefore, the pod object shown in Listing [8-23](#606829_1_En_8_Chapter.xhtml#PC23) cannot get scheduled on node `ha-node`.

*   It is worth noting that if the pod was already running on the node `ha-node` when the three taints from Listing [8-22](#606829_1_En_8_Chapter.xhtml#PC22) were added, the pod would get evicted because the third taint has the effect `NoExecute`. The pod, however, would not be evicted if the third taint had the effect of `NoSchedule`.

## Summary

A probe is a routine container health check performed by `kubelet` based on the configured probes. You can configure a probe if you want to health check the container or the application running inside the container. There are four mechanisms to run a probe: `exec`, `httpGet`, `tcpSocket`, and `grpc`.

There are three types of probes: liveness probe, readiness probe, and startup probe. A liveness probe is done to check whether the container is running. A readiness probe is done to check whether the container is ready to accept incoming requests. A startup probe is done to check whether the application running inside the container has fully loaded. If you have configured all the probes i.e., liveness, readiness, and startup, then the liveness and readiness probes will not kick in until the startup probe is successful.

Two primary ways to control resource (CPU and memory) usage of containers are requests and limits. Both requests and limits are specified in the container section of the pod specification; therefore, they are applicable at the container level. Resource quotas are used to ensure that objects in a single namespace do not hog all the cluster resources. Limit ranges are used to ensure that a single pod does not hog all the namespace resources. Simply put, resource quotas constrain resource usage at the namespace level, and limit ranges constrain resource usage at the pod level.

If you try to create a pod that breaches the limits specified by the `ResourceQuota` object, the scheduling for that pod will fail with an error. Similarly, a pod cannot breach the minimum and maximum limits specified by the `LimitRange` object.

Taints and tolerations are used to avoid scheduling certain pods on certain nodes. You can add a taint to a node, and then only those pods can get scheduled on the node that can tolerate the taint. If you have a node with an optimized GPU processor and you want to ensure that only those pods get scheduled on this node that needs GPU processing, you can use taints and tolerations to achieve this. There are three values that can be used with the `effect` field of taints and tolerations: `NoSchedule`, `PreferNoSchedule`, and `NoExecute`.

With this, we have completed our discussion on the important topic of cluster management using probes, requests, limits, quotas, taints, and tolerances. In the next chapter, we will go over the best practices of Kubernetes and Docker, along with an introduction to Docker.

# 9. Docker Overview And Kubernetes Best Practices

Previous chapters covered the breadth of Kubernetes concepts required to develop, deploy, and manage applications on Kubernetes. In this penultimate chapter, I will give you an overview of Docker and some of the best practices for both Docker and Kubernetes.

We will start our discussion with the fundamentals of Docker. You will learn about Docker as a platform and its architecture. You will learn what Docker containers and images are, and we will go through some important Docker files such as a Dockerfile and a `.dockerignore` file. We will discuss an important concept of Docker: layers. We will close our discussion on Docker by going through key Docker commands and primary technologies in Docker such as Docker Desktop, Docker Engine, Docker Build, etc.

Next, we will discuss some of the Docker development and security best practices.

Finally, we will discuss some of the Kubernetes best practices.

With those high-level expectations in mind, let’s begin!

## Docker: All You Need to Know to Get Started

In this section, we will get started with Docker. Unlike our detailed discussion of Kubernetes, we will not go deep into Docker but rather provide an overview of Docker that should be sufficient to get you started and give you a basic understanding of the technology.

### Fundamentals of Docker

In this section, we will go through several fundamental concepts related to Docker.

#### History of Docker

The Docker project was started in France by Solomon Hykes as an internal project within dotCloud, a platform-as-a-service company. Docker was first introduced to the tech community at PyCon in Santa Clara in 2013, and in the same month, it was open-sourced.

The launch of Docker in 2013 started the revolution of containerized application development.

#### What Is Docker as a Platform?

The official definition of Docker states that it is an open platform for developing, shipping, and running applications. Docker as a platform provides you with everything needed to build, deploy, run, update, and manage containers. You can use Docker for the following:

*   Fast and consistent delivery of your application across all environments

*   Responsive deployment and scaling of the application

*   Running more workloads on the same physical/virtual server

Docker Inc. is an American technology company that sells the commercial version of Docker. Docker is an open-source project to which Docker Inc. and many other individuals and organizations contribute.

#### Can You Explain the Technical Architecture of Docker?

Docker is based on client-server architecture. Recall that a client-server architecture is a distributed computing model in which the server provides services and the client consumes those services by making a request to the server.

Figure [9-1](#606829_1_En_9_Chapter.xhtml#Fig1) shows the Docker architecture, and as you can see, there are three main components in the Docker architecture: a Docker client, a Docker host, and a Docker registry. The Docker client and Docker host (or Docker server or Docker daemon) can run on the same server or different servers. The Docker client connects with the Docker host and issues commands to build, deploy, run, update, and manage containers. The Docker client can be any system on which Docker is running. Docker Compose is another type of Docker client. The Docker host (more precisely, Docker daemon) does the heavy lifting of building, running, and distributing containers. The Docker registry is the central repository for all Docker images, and the Docker host connects with the Docker registry to pull the Docker image requested by the container.

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig1_HTML.jpg)

A block diagram of docker architecture. The docker run, build, and pull of the docker client are mapped to the docker daemon, followed by images and containers of the docker host. The docker daemon is mapped to the images of the docker registry.

Figure 9-1

Docker architecture

Decomposing the Docker architecture further, there are five main components of Docker: the Docker daemon, the Docker client, the Docker desktop, the Docker registries, and the Docker objects.

##### Docker Daemon

The Docker daemon (technically speaking, `dockerd`) is a background process that is responsible for building, running, and distributing Docker containers. The Docker daemon manages Docker objects such as images, containers, volumes, and networks.

The Docker client communicates with the Docker daemon using the REST API, over a network interface, or over Unix sockets.

##### Docker Client

The Docker client (technically speaking, `docker`) is used by end users to connect with the Docker daemon. When you use Docker commands like `docker build` or `docker image`, the Docker client (`docker`) issues these commands to the Docker daemon (`dockerd`).

##### Docker Desktop

Docker Desktop is an application with a graphical user interface (GUI) that enables you to build, run, and distribute your containerized application. The Docker desktop provides you with an easy way to do everything that can also be done using the Docker client.

##### Docker Registries

Docker registries are used to store Docker images. A Docker registry could be a public registry or a private registry. Docker Hub is the most popular public Docker registry. By default, the Docker daemon always looks at Docker Hub for images. Most companies use private registries for Docker image management for security reasons.

When commands like `docker pull` are issued by a Docker client to the Docker daemon, the Docker daemon will look into the configured Docker registry to find the specified image. The `docker push` command will push the newly created image into the configured Docker registry.

##### Docker Objects

When working with Docker, you are essentially working with one or another Docker object. On a high level, Docker objects are categorized as shown in Figure [9-2](#606829_1_En_9_Chapter.xhtml#Fig2).

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig2_HTML.jpg)

A flowchart of the docker objects classified into images, containers, networking, and storage. Networking is followed by bridge overlay. The storage is followed by volumes and bind mounts.

Figure 9-2

Docker objects hierarchy

#### What Is the Underlying Programming Language of Docker?

The Go programming language is the underlying programming language of Docker.

Originally, Docker used LXC as its execution environment, but one year later, with the release of Docker v0.9, Docker created its own component named `libcontainer` to be used as an execution environment, and `libcontainer` was written in the Go programming language.

Docker also uses a technology called *namespaces* to isolate a group of resources within a single cluster. Namespaces allow the creation of virtual clusters within a cluster.

#### What Are the Key Features of Docker?

Isolation is the main theme of Docker, and all its features are built around this. The following are some of the key features of Docker:

*   *Resource isolation*: Each container gets its own share of system resources such as CPU and memory.

*   *Network isolation*: Each container runs in its own network namespace, with its own virtual interface and IP address.

*   *File system isolation*: Each container gets its own separate root file system for running the process.

*   *Copy-on-write*: The root file system created for isolation is created using copy-on-write, because of which deployments are very fast and consume less memory and disk space.

*   *Change management*: Any changes made to a container’s file system can be saved as a new image and then used to create additional containers.

Most of these features are because of the `cgroup` feature of the Linux kernel.

#### What Is a Docker Container, and What Are Its Advantages?

A container is a running instance of a container image, and a container image is a ready-to-run software package that contains everything that is needed to run an application: the code of the application, all dependent libraries, and the runtime. The whole concept of containerization and its related technologies such as Docker, Kubernetes, etc., are based on containers.

Simply put, containers are self-contained units of software that can be shipped on any platform because they are isolated at the process level.

Figure [9-3](#606829_1_En_9_Chapter.xhtml#Fig3) shows the stack of an application containerized using Docker. Here, apps 1 through 5 are nothing but five Docker containers that are running on top of the Docker runtime, thereby making containers platform-independent.

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig3_HTML.jpg)

A block diagram of the docker-based containerized application. Docker applications from 1 to 5 are at the top of docker runtime. The runtime is on the host operating system, which is on the infrastructure.

Figure 9-3

Docker-based containerized application

Containers offer many advantages; the following are a few key advantages:

*   *Portability across hardware*: Containers are portable because they are not dependent on the underlying hardware or operating system. Containers depend on the container runtime, and a container can run on any hardware or operating system as long as the container runtime runs on it.

*   *Lightweight and minimal overhead*: Containers are very lightweight because they share the kernel of the server’s OS, which eliminates the need to link every application with the OS. Containers package only the libraries and dependencies that are needed to run the application, which considerably reduces the size of the container.

*   *Rapid application deployment*: Since containers are lightweight and portable, they can be deployed very quickly.

*   *Best fit in Agile and CI/CD pipelines*: Since containers support rapid application deployment, they fit very well in CI/CD pipelines. The main purpose of Agile and CI/CD pipelines is to facilitate frequent application releases, reducing time to market.

*   *Scalability*: Since containers are lightweight, they can be created and destroyed quickly, which makes them very scalable. There are two ways in which containers can be scaled: vertical scaling and horizontal scaling. Vertical scaling means increasing the resource limit of existing containers. Horizontal scaling means creating more containers with the same specification. Commonly, horizontal scaling is considered superior to vertical scaling. Containers support both vertical and horizontal scaling.

*   *Backbone of microservice architecture*: The microservice architecture is all about breaking down the application into smaller services, and the best way to run each of these services is using containers because containers support rapid deployment and scalability.

*   *Sharing*: A distinctive feature of containers is that they can be shared. By using a remote repository, you can share your containers with others.

#### What Is a Dockerfile?

A Dockerfile is a file containing code instructions for building an image. Docker builds the image based on the instructions that are present in the `dockerfile`.

The format of a `dockerfile` is straightforward.

```
# Comment
INSTRUCTION arguments
```

Here, `INSTRUCTION` (also known as *commands*) does not necessarily need to be in uppercase, but for better readability, you should always put the instructions/commands in uppercase.

The instructions are executed in the same order in which they are defined in the Dockerfile. The first instruction in the Dockerfile must be a `FROM` instruction, which specifies the base image from which you are building this image.

In the Dockerfile, if a line starts with a `#` character, then that line is treated as a comment. For example, when the Dockerfile of Listing [9-1](#606829_1_En_9_Chapter.xhtml#PC2) gets executed, all comment lines are removed, and only four instructions get executed.

```
FROM ubuntu:10.0.1
# Update the image's metadata
LABEL org.hagrawal7777.image.authors="query@h7.com"
# Remove the tmp directory
RUN rm -r $HOME/tmp
# Command to run within the container
CMD python /apps/ha.py
Listing 9-1
A Sample Dockerfile
```

But if a # character is placed anywhere else in the line, then it is treated as an argument. For example, the `#` in the second line is not treated as a comment.

```
# Comment demonstration
RUN echo 'this is to demonstrate # in comments'
```

#### What Is a .dockerignore File?

The `.dockerignore` is a file using which you can specify the list of files and directories that you want to exclude while building the image. By doing so, it is possible to prevent sending unnecessary copies of sensitive or large files and directories to the daemon for potentially adding them to the image using the `ADD` or `COPY` command.

```
# comment
*/opt*
*/*/opt*
opt?
Listing 9-2
A Sample .dockerignore
```

The `.dockerignore` file from Listing [9-2](#606829_1_En_9_Chapter.xhtml#PC4) will result in the following behavior:

*   *Line 1*: Much like the Dockerfile, any line starting with `#` is considered a comment and hence ignored.

*   *Line 2*: All the files and directories with names starting with `opt` in any immediate subdirectory of the root will be excluded. For example, both `/var/opt.txt` and `/var/opt` will be excluded.

*   *Line 3*: All the files and directories with names starting with `opt` in any subdirectory that is two levels below the root will be excluded. For example, both `/var/bin/opt.txt` and `/var/bin/opt` will be excluded.

*   *Line 4*: All the files and directories whose names have one other character after `opt` will be excluded. For example, both `/opt` and `/optb` will be excluded.

All the pattern matching for `.dockerignore` is done using Go’s `filepath.Match` rules. So, if you want to understand more about the matching rules, you can refer to the `filepath.Match` rules of the Go programming language.

#### What Is a Docker Image?

A Docker image is a template that contains instructions for creating containers at runtime. You can create an image based on some other base image, or you can directly use an image to create containers. For example, you can use an Ubuntu base image, add Apache Tomcat and your application to it, and create another image, which you can run to create a container that will run your application on Apache Tomcat.

You can create your own image by specifying instructions in a file called the *Dockerfile*. Once the image is created, you can make as many containers as you want from it. These images are stored in a registry called the *image registry*. If you are creating a new image, you may want to push it to the image registry so that the image becomes reusable and other developers can pull the image.

#### What Are Layers in Docker?

Logically, we can categorize layers in Docker into two types: the image layer and the container layer. There can be more than one image layer in a single image. There can be only one container layer per container.

##### Image Layer

Recall that a Dockerfile is a file that contains instructions for creating images. And each instruction in the Dockerfile creates a new layer in the Docker image, and when you change the instructions in the Dockerfile and rebuild the image, only those layers that have changed are rebuilt, while other layers remain the same.

All the layers in the image are read-only layers. The `FROM` command of the Dockerfile will always create a layer in the image, and that would be the first layer. Please note that the number of layers in the `FROM` command will depend on how many layers are present in that base image. Suppose the base image has one layer; then the `FROM` command will create one layer. If the base image has no layer, then the `FROM` command will not create any layer. Whether subsequent commands of Dockerfile will create a new image will depend on whether those commands modify the file system. Consider the Dockerfile from Listing [9-3](#606829_1_En_9_Chapter.xhtml#PC5).

```
FROM ubuntu:10.0.1
LABEL org.hagrawal7777.image.authors="query@h7.com"
COPY . /apps
RUN make /apps
RUN rm -r $HOME/tmp
CMD python /apps/ha.py
Listing 9-3
A Sample Dockerfile
```

In this Dockerfile, the `FROM` command creates the first layer for the `ubuntu:10.0.1` image. Then the `LABEL` command gets executed, and it only modifies the metadata and not the file system, so no new layer gets created. Then the `COPY` command gets executed, and it modifies the file system, so a new layer gets created. Then the `RUN` commands get executed, and they modify the file system, so a new layer gets created. Finally, the `CMD` command gets executed, and it only modifies the metadata and not the file system, so no new layer gets created.

Figure [9-4](#606829_1_En_9_Chapter.xhtml#Fig4) shows how the layers of the Docker image created from the Dockerfile of Listing [9-3](#606829_1_En_9_Chapter.xhtml#PC5) will look.

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig4_HTML.jpg)

A block diagram of the read-only image layers. They are run r m hyphen r dollar home slash t m p, run make slash apps, copy dot slash apps, and from ubuntu colon 10 dot 0 dot 1.

Figure 9-4

Read-only image layer

##### Container Layer

The container layer is the layer that is created on top of the layers of the underlying image. The container layer is created when a container is created/started. The container layer is a read-write layer; therefore, while the container is running, whenever you make any changes by adding/deleting/modifying a file, the change gets captured in the container layer.

The container layer holds the data/state of the container; at runtime, whenever data gets added, it gets stored in the R/W container layer. When the container is deleted, the R/W container layer also gets deleted, and hence all the data stored in this layer gets deleted. That’s why container data is ephemeral.

Figure [9-5](#606829_1_En_9_Chapter.xhtml#Fig5) shows how the container layer for the Docker image created from the Dockerfile of Listing [9-3](#606829_1_En_9_Chapter.xhtml#PC5) will look at runtime once the container is created.

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig5_HTML.jpg)

A block diagram of the read-only container layer. All read-only image layers are interconnected with the read-write container layer.

Figure 9-5

Read-write container layer

A Recap

The image layer is a read-only layer. The container layer is a read-write layer. There can be more than one image layer in an image. There can be only one container layer per container.

#### When Does a New Layer Get Created in the Docker Image?

If a command modifies the filesystem, a new layer is created in the image.

#### Will the Data Sizes of Two Containers from the Same Image Be the Same?

Well, the correct answer is that it depends. The data size of two containers from the same image will not be the same, assuming both containers are writing something at runtime.

#### What Is the Difference Between a Docker Image and a Docker Container?

Metaphorically, a Docker image is the blueprint for a product, and a Docker container is the finished product. Technically, Docker images contain instructions for creating one or more containers. When a container runtime runs an image, you get a container.

Another important difference is in terms of a writable layer: all layers in the Docker image are read-only, while when you run a Docker image to create a container, it creates a top-level writable layer on the container.

### Understanding Primary Technologies in Docker

In this section, we will have a high-level overview of the primary Docker technologies.

#### What Is the Docker Desktop?

Docker Desktop is nothing but a simplified GUI to work with Docker to build containerized applications.

The biggest advantage of Docker Desktop is that you get an easy-to-access user interface (GUI) using which you can manage all your applications and their containers from your own system. Docker Desktop also allows you to do many configurations and setups using mouse clicks so that developers and teams can focus more on application code.

Installing Docker Desktop gives you access to all key Docker technologies, such as the following:

*   Docker Engine

*   Docker CLI client

*   Docker Compose

*   Docker Content Trust

In addition, the Docker Desktop installation provides the latest version of Kubernetes and a native Windows Hyper-V VM.

#### What Are Docker Extensions?

Docker Extensions extends the functionality of Docker Desktop by allowing you to use third-party tools. There is no limit on the number of third-party tools you can use with Docker Extensions.

#### What Is the Docker Engine?

The Docker Engine is used for building containerized applications. The Docker Engine comes with a client-server architecture with `dockerd`, which acts as the Docker server, and the `docker` CLI, which acts as the Docker client. The Docker client interfaces with the Docker server using API calls.

The Docker Engine is the complete package that comes with storage and networking for Docker containers.

The applications running inside Docker containers store, by default, files on the writable container layer. But since containers are nondurable and can get restarted, any file or data stored in the container layer is nonpersistent. So, if you want to store files or data that can persist beyond container restarts, you can use storage options such as volumes and bind mounts. The primary difference between using volumes and bind mounts is that files stored using volumes cannot be modified by any non-Docker process, while files stored using bind mounts can be modified by any non-Docker process, as shown in Figure [9-6](#606829_1_En_9_Chapter.xhtml#Fig6).

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig6_HTML.jpg)

An illustration represents the host system. The docker container is mapped to the file system through bind mounts and volumes and to the memory through the container layer.

Figure 9-6

Docker storage

Network drivers are primarily responsible for networking in Docker. Figure [9-7](#606829_1_En_9_Chapter.xhtml#Fig7) shows a summary of the Docker network drivers.

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig7_HTML.jpg)

An illustration represents the docker network drivers. The docker container is mapped to bridge, host, overlay, mac-vian, I P v lan, and none.

Figure 9-7

Docker networking

##### Does the Container Get a Default IP Address?

Yes, when a container is created, it gets an IP address.

##### Does the Container Expose Itself to Outside Services by Default?

No, the container is not exposed to outside services for access. Explicit configurations/settings are needed to expose containers to outside services.

You can attach a container to a single network using the `--network` flag.

##### Can You Attach a Container to Multiple Networks?

Yes, you can attach a container to multiple networks using the `docker network connect` command.

#### What Is a Docker Build?

Docker Build is used for bundling the code and building Docker images. Docker build can also be used for the following:

*   Performing multistage builds

*   Creating images that can run on multiple platforms and architectures

*   Caching builds

*   Configuring build drivers

*   Orchestrating many parallel builds

#### What Is Docker Compose?

Docker Compose is a Docker application that allows you to define and run applications with multiple containers. For example, if you have an application that has three services (a front end, a back end, and an in-memory database), you can use Docker Compose to create a single file that can be used to run all three services as different containers without the need to start them separately.

Docker Compose can be used to manage the end-to-end life cycle of applications in all application environments: dev, SIT, UAT, and PROD.

Figure [9-8](#606829_1_En_9_Chapter.xhtml#Fig8) shows key features of Docker Compose.

![](images/606829_1_En_9_Chapter/606829_1_En_9_Fig8_HTML.jpg)

An illustration represents the docker-compose features. They are multiple isolated environments on a single host, preserve volume data when containers are created, recreate only those containers that have been modified, and support moving a composition between environments.

Figure 9-8

Docker compose features

### Primary Docker Commands

The following are the primary Docker commands.

#### General Commands

Here are some general commands.

The following is the command to start the Docker daemon:

```
docker -d
```

The following is the command to display Docker general and version information:

```
docker info
```

The following is the command to read help related to Docker commands:

```
docker –help
```

The following is the command to log in to your Docker Hub account using a username:

```
docker login -u >>
```

The following is the command to log out from your Docker Hub account:

```
docker logout
```

#### Docker Image-Related Commands

The following is the command to build an image using the Dockerfile present in the current directory:

```
docker build
```

The following is the command to build an image using the specified Dockerfile name:

```
docker build -f >>
```

The following is the command to build an image and tag it with a name:

```
docker build -t >>
```

The following is the command to build an image without using a cache:

```
docker build --no-cache
```

The following is the command to list all Docker images:

```
docker images
```

The following is the command to delete a Docker image:

```
docker rmi >>
docker image rm >>
```

The following is the command to pull a Docker image from the Docker registry:

```
docker pull >>
```

The following is the command to push a Docker image from the Docker registry:

```
docker push >>
```

The following is the command to search a Docker image in the Docker registry:

```
docker search >>
```

The following is the command to inspect an image:

```
docker inspect >>
```

The following is the command to display all layers of an image:

```
docker image inspect --format='{{json .RootFS.Layers}}' >>
```

#### Docker Container-Related Commands

The following is the command to list all running containers:

```
docker ps
```

The following is the command to list all running and stopped containers:

```
docker ps --all
```

The following is the command to list all running and stopped containers and display size information:

```
docker ps --all
```

The following is the command to run a Docker image as a container:

```
docker run >>
```

The following is the command to run a Docker image as a container, with a specified container name:

```
docker run --name >> >>
```

The following is the command to run a Docker image as a container in the background:

```
docker run -d >>
```

The following is the command to run a Docker image as a container and publish a container’s ports to the host:

```
docker run -p >>:>> >>
```

The following is the command to start a stopped container:

```
docker start >>
```

The following is the command to stop a running container:

```
docker stop >>
```

The following is the command to restart a running container:

```
docker restart >>
```

The following is the command to remove a container:

```
docker rm >>
```

The following is the command to interactively execute some commands inside a running container:

```
docker exec -it >> >>
```

The following is the command to display logs of a running or stopped container:

```
docker logs -f >>
```

The following is the command to display usage statistics of running containers:

```
docker container stats
```

## Docker Best Practices

In this section, we will go through some key best practices in Docker.

### What Are Docker Development Best Practices?

The following are key Docker development best practices:

*   Keeping image size as small as possible

*   Efficiently managing data

*   Leveraging CI/CD pipelines

#### Keeping Image Size as Small as Possible

Image sizes should be kept as small as possible, as large images can result in increased build time and container deployment. There are several ways to keep an image size small.

*   Try not to build the image from scratch. You can choose a base image that is already available as part of the Docker Official Image repository.

*   You can consider using multistage builds. For example, first you can use a base image to build your application and then reset it to a container runtime image because at runtime you really don’t need libraries that are pulled during the build time.

*   Try to build your own base image if there are multiple images and there are a lot of common components between them. The common layers need to be loaded only once, and they are cached.

*   Always add useful metadata to the image. For example, tag them with the release version number, environment details, etc.

*   Try to have a separate image for debugging and troubleshooting purposes and base the debug image on the production image. This way, you can have a lean production image.

*   Try to use the `.dockerignore` file to exclude unnecessary files and directories from your final image.

#### Efficiently Managing Data

Runtime data of the container should not be stored on the writable layer of the container. This not only increases the size of the container but is also inefficient from an I/O perspective. Instead of storing data on the writable layer of the container, you should consider using volumes and bind mounts.

For all your confidential data, you should consider using `Secret`s. For all nonconfidential configuration data, you should consider using `Config`s.

#### Leveraging CI/CD Pipelines

It is highly recommended that you use CI/CD pipelines for all non-prod and prod deployments. Using CI/CD pipelines, not only can you automate the deployment of applications, but you can also keep track from an auditing perspective.

You can also use the `docker trust` command to sign the images before production deployment. The image must be signed by the development, testing, quality, and security teams before it can be deployed in production.

### What Are Dockerfile Best Practices?

In general, most of the best practices we discussed as part of the development best practices section are applicable to the Dockerfile best practices. For example, you can create a Dockerfile with a multistage build process to create lean images.

A few best practices related to the instructions in the Dockerfile are as follows.

#### FROM

Try to use an official base image to have lean images. For example, if you want to have a Linux-based base image, then consider using Alpine images, which are small in size and best suited as a base image.

#### LABEL

You should consider using `LABEL` instructions to add metadata about the image.

#### RUN

From a readability perspective, you should consider splitting long `RUN` commands into multiple lines using a backslash (`\`).

```
RUN apt-get update && apt-get install -y \
default-jdk \
default-jre \
```

#### CMD

The recommended format for specifying the `CMD` instruction is as follows:

```
CMD ["exe", "argument1", "argument2"]
```

#### EXPOSE

Try to use commonly used port numbers as part of the `EXPOSE` instruction. For example, if you have a web server image, consider using port 80 for HTTP traffic and port 443 for HTTPS traffic.

#### ENV

You should consider using the `ENV` instruction to modify your `PATH` environment variable. You can also use the `ENV` environment variable to define commonly used version numbers. But remember that the `ENV` instruction results in a new intermediate image layer.

#### COPY

Try to copy the files individually instead of using a single `COPY` instruction to copy all the files. The advantage of this approach is that it results in a lower number of cache invalidations.

#### ADD

Do not use the ADD instruction to pull libraries or files from remote repositories. Instead, you should consider using commands such as `wget` and `curl`.

#### VOLUME

You should consider using the `VOLUME` instruction to expose any storage created by the container.

#### WORKDIR

From a readability perspective, you should consider using absolute paths with the `WORKDIR` instruction.

### What Are Docker Security Best Practices?

Docker security best practices include the following:

*   Keep the image size small.

*   Select verified base images.

*   Prefer multistage builds.

*   Rebuild your images.

#### Keep the Image Size Small

Try to keep the image size as small as possible because the smaller the image size, the smaller the attack surface. The larger the image size, the more dependencies there are, and each dependency can have its own vulnerabilities.

#### Select Verified Base Images

When creating an image from scratch, try to use an official or verified base image from the image repository. To identify official and verified images, look for the “Official Image” and “Verified Publisher” badges on Docker Hub. Choosing a lean base image can also assist in keeping the overall image size small.

#### Prefer Multistage Builds

Try to use multistage builds to eliminate unwanted dependencies, libraries, and artifacts from the previous layer. This also aids in keeping the image size small.

#### Rebuild Your Images

It is recommended that images be rebuilt on a regular basis with the `--no-cache` clause to invalidate the cache and allow for fresh downloads.

## Kubernetes Best Practices

In this section, we will go through some key best practices in Kubernetes.

### What Are Kubernetes Development Best Practices?

The following are Kubernetes development best practices:

*   You can create the specification file in two formats: JSON and YAML. Technically, it is fine to create specification files in either format, but the YAML format is more commonly used.

*   Try to group definitions of related objects in a single specification file. It is easier to manage object definitions in large applications that have many objects. Please refer to the specific subsection to understand how to group definitions of related objects in a single specification file.

*   Consider storing all specification files (except `Secret` objects) in the code repository. It is important to have version control for specification files, as it allows you to have a historical view of changes made to the object.

*   Always use the latest API version value for the `apiVersion` field in the specification file.

*   Try to follow a naming convention for the specification files. For example, for a specification file containing an object definition of a front-end deployment service, use the name `frontend-service-deployment.yaml`.

*   Don’t try to hard-code the default values, because if the default value changes in the future as part of some fine-tuning, you will not benefit from it because you have hard-coded the default value.

*   Always assign meaningful labels to your objects, especially Kubernetes’ recommended labels. This helps in the criteria based selection and filtering of objects.

*   Consider using annotations to add metadata about the object.

*   By default, pods do not restart automatically. So, consider using `ReplicaSet`s for pod management or use `Deployment` objects, which implicitly create a `ReplicaSet` for pod management.

*   When creating a `Service` to expose a deployment, consider first creating the service object and then the deployment object. If the service is already running when the deployment is created, all the containers will automatically get the service related environment variables.

*   When you don’t need the load balancing provided by `kube-proxy`, consider using a headless service.

#### How Do You Group Definitions of Related Objects in a Single Specification File?

You can separate the definitions of multiple objects in a single file by separating them with `---` in the file.

Listing [9-4](#606829_1_En_9_Chapter.xhtml#PC38) shows two pod definitions in a single file. You can name this file as `all-application-pods.yaml` and execute it using the `kubectl create -f all-application-pods.yaml` command, and you will see that both pods get created.

```
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod-init-1
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
---
apiVersion: v1
kind: Pod
metadata:
name: ha-nginx-pod-init-2
spec:
containers:
- name: ha-nginx-c-1
image: nginx:1.10.1
ports:
- containerPort: 80
Listing 9-4
Two Pod Definitions in a Single File
```

### What Are the Best Practices for Large Clusters?

Key large clusters best practices include the following:

*   Try to use resource quotas and limit ranges to ensure that no particular namespace or object is hogging all the cluster resources.

*   The master node (or control plane) is a critical component of the cluster because all cluster management occurs on the master node, so try to have a master node with sufficient compute capacity to ensure good cluster performance.

*   Ensure fault tolerance for the cluster. A minimum of one master node should be present in each failure zone. Even if you have a small or medium-sized cluster, this is an important consideration.

*   As all cluster state is stored in the etcd storage, try to have a sufficiently large etcd storage.

*   Because event objects can be quite large, you can consider having a separate etcd instance to store them. `kube-apiserver` can be explicitly configured to refer to this separate etcd instance for event information.

### What Are the General Security Best Practices?

Key Kubernetes security best practices include the following:

*   Try to monitor all key container events for events that indicate a vulnerability or unexpected activity. You can also detect container misconfiguration by properly analyzing events.

*   Containers are runtime instances of images, so to have a secure container, your image must be secure. Many approaches can be taken to create a secure image, such as establishing a policy on how to build images, using only an official or verified base image, and keeping the image size as small as possible.

*   Try to test and analyze base images on a regular basis to identify any security risks or vulnerabilities.

*   If a hacker gains access to the container, all containers and pods with which the compromised container can communicate are also vulnerable. As a result, make every effort to secure your container.

*   Try to define and implement a pod network policy so that there is no unexpected pod-to-pod communication because all pods can interface with each other by default.

*   Create namespaces to separate the workload based on functionalities, business priorities, or some other metric. This aids in limiting the impact of the attack. Having different namespaces is beneficial not only for cluster security but also for cluster management.

*   Monitor cluster network traffic to identify network traffic that violates network policies.

### What Are the Secret Configuration Security Best Practices?

Key Kubernetes `Secret` best practices include the following:

*   Secret objects are stored in etcd unencrypted by default, so you should explicitly put in a mechanism to encrypt the `Secret` data before it is stored in etcd. This will ensure that the `Secret` data is not compromised even if someone has access to the API server and the etcd.

*   Access to etcd should be given to only cluster administrators.

*   Try to follow the principle of “least privilege” for `Secret`. The `watch` and `list` operations on `Secret` should be restricted, and only `get` operations should be allowed normally.

*   If you are using more than one etcd instance, then make sure communication between them is encrypted.

*   If you have more than one container in the pod and only one needs access to the `Secret` data, consider configuring `Secret` data access using container environment variables or volumes so that the other containers cannot access the `Secret` data.

*   Make sure that once `Secret` data has been accessed by the application, it is not logged in any log files. If necessary, only log the `Secret` key but never the `Secret` value.

*   If `Secret` objects are created using a template/specification file, ensure that they are not committed to the code repository because, in that case, anyone who has access to the repo will also get access to the `Secret`.

## Summary

Docker is an open platform for developing, shipping, and running applications. Docker as a platform provides you with everything needed to build, deploy, run, update, and manage containers. Docker is based on a client-server architecture. The three main components of the Docker architecture are a Docker client, a Docker host, and a Docker registry.

A Docker container is a running instance of a container image, and a container image is a ready-to-run software package that contains everything that is needed to run an application: the code of the application, all dependent libraries, and the runtime.

A Dockerfile is a file containing code instructions for building an image. Docker builds the image based on the instructions that are present in the Dockerfile. You can use the `.dockerignore` file to specify the list of files and directories that you want to exclude while building the image.

There are two types of layers in Docker: the image layer and the container layer. The image layer is a read-only layer, and each instruction in the Dockerfile creates a new layer in the docker image. The container layer is the layer that is created on top of layers of the underlying image and is a read-write layer.

Docker Desktop is nothing but a simplified GUI to work with Docker to build containerized applications.

Docker Extensions extends the functionality of Docker Desktop by allowing you to use third-party tools.

Docker Engine is used for building containerized applications.

Docker Build is used for bundling the code and building Docker images.

Docker Compose is a Docker application that allows you to define and run applications with multiple containers.

With this, we have completed our discussion of Docker. In the next and final chapter, we will discuss the command-line tool of Kubernetes: `kubectl`.

# 10. kubectl: The Command-Line Tool

In this final chapter, we will discuss the command-line tool of Kubernetes, which is `kubectl`. You will understand what `kubectl` is and how it works. You will see the `kubectl` syntax and a broad categorization of `kubectl` commands. You will also understand `kubeconfig`, the configuration file of the Kubernetes cluster.

At the end, I will summarize important `kubectl` commands. This section will serve as a cheat sheet for the `kubectl` commands.

With those expectations in mind, let’s get started.

## Fundamentals of kubectl

In this section, we will discuss concepts related to `kubectl`.

### What Is kubectl?

`kubectl` is the command-line interface for the Kubernetes cluster. `kubectl` is used for managing cluster resources and performing operations in the cluster.

As you learned earlier, the master node (or control plane) is the component of the Kubernetes cluster that is responsible for managing the worker nodes and applications running on the worker nodes; therefore, to manage cluster resources, `kubectl` interfaces with the master node via the Kubernetes API.

`kubectl` can be easily integrated with any scripting language to create powerful automation for managing Kubernetes clusters. When you execute a command using `kubectl`, the command gets converted into an API call and is sent to the master node for processing. This also means if you have the required permissions to make API calls to the master node, then you can directly perform the operations using the API calls.

### How Does kubectl Find the Details of the Kubernetes Cluster?

To make API calls to the master node, `kubectl` needs the cluster information. `kubectl` finds the cluster information using the `<<<HOME_DIRECTORY>>>/.kube/config` file. This is commonly known as the `kubeconfig` file. A `kubeconfig` file contains cluster, user, and context information. Figure [10-1](#606829_1_En_10_Chapter.xhtml#Fig1) shows a `kubeconfig` file in the `.kube` directory.

If you want to explicitly set the `kubeconfig` file to some other file, then you can use the `--kubeconfig` flag or the `KUBECONFIG` environment variable.

![](images/606829_1_En_10_Chapter/606829_1_En_10_Fig1_HTML.jpg)

A screenshot has a snippet of a 6-line code. It includes functions of h agrawal 7777 at cloudshell, dot kube dollar sign p w d, slash home slash h agrawal 7777 slash dot kube, and l s hyphen 1 that returns the total, cache, and config with the date and time.

Figure 10-1

The kubeconfig file

### Can You Explain a Sample kubeconfig File?

You can view the cluster details mentioned in the `kubeconfig` file using the `kubectl config view` command. Listing [10-1](#606829_1_En_10_Chapter.xhtml#PC1) shows the content of a sample `kubeconfig` file collected by executing the `kubectl config view` command in a Minikube cluster running on the local development environment.

```
apiVersion: v1
clusters:
- cluster:
certificate-authority: /home/hagrawal7777/.minikube/ca.crt
server: https://192.168.0.231:8443
name: minikube
contexts:
- context:
cluster: minikube
namespace: default
user: minikube
name: minikube
current-context: minikube
kind: Config
preferences: {}
users:
- name: minikube
user:
client-certificate: /home/hagrawal7777/.minikube/profiles/client.crt
client-key: /home/hagrawal7777/.minikube/profiles/client.key
Listing 10-1
Content of a Sample kubeconfig File
```

The `clusters` field lists the clusters to which this `kubeconfig` file connects. Each new cluster is listed using the `clusters.cluster` field.

The `users` field lists all users permitted to access the clusters mentioned by the `clusters` field. Each new user is listed using the `users.name` field.

The `contexts` field is used to list all available contexts. A context is used to group a cluster and user under one head.

The `current-context` field is used to list the current context. When you execute commands using `kubectl`, they are executed in the current context. You can view the current context using the `kubectl config current-context` command, and you can set the current context using the `kubectl config use-context <<<CONTEXT_NAME>>>` command.

### What Is the General kubectl Syntax?

Listing [10-2](#606829_1_En_10_Chapter.xhtml#PC2) shows the general syntax for a `kubectl` command.

```
kubectl [COMMAND] [TYPE] [NAME] [FLAGS]
Listing 10-2
General Syntax for kubectl Commands
```

The `[COMMAND]` option is used to specify the action that needs to be performed such as `apply`, `create`, `patch`, `delete`, `get`, and so on. For a complete list of operations, you can refer to the official `kubectl` reference guide.

The `[TYPE]` option is used to specify the type of Kubernetes resource/object on which the specified action needs to be performed, such as pod, deployment, service, and so on. For a complete list of resource types, you can refer to the official `kubectl` reference guide.

The `[NAME]` option is used to specify the name of the object. If you do not specify the `[NAME]` option, then it is considered a command to list all the objects of the given type.

The `[FLAGS]` option is used to specify the additional flags. For example, `-o yaml` is used to display the output in YAML format.

Note

Object names specified using the `[NAME]` option are case-sensitive.

Caution

Default and environment variable values get overridden by the values specified using the `[FLAGS]` option. So, be careful when using flags.

A Useful Tip

The `kubectl` commands can be long, and typing them frequently can be cumbersome, so consider creating an alias for frequently used commands. In Figure [10-2](#606829_1_En_10_Chapter.xhtml#Fig2), two aliases, `gpods` and `gsvc`, are created for frequently used commands on pods and services. The command to create an alias is demonstrated in the section “General Commands.”

![](images/606829_1_En_10_Chapter/606829_1_En_10_Fig2_HTML.jpg)

A screenshot has a snippet of several lines of code. It includes functions of alias g pods = kubec t l get pods within quotes, alias g s v c = kubec t l get services within quotes, g pods, and g s v c, among others that return no resources found and name, type, and cluster I P, among others.

Figure 10-2

Using alias for kubectl commands

#### Can You Group Resources of the Same Type?

Yes, you can group resources of the same type when running a `kubectl` command. Figure [10-3](#606829_1_En_10_Chapter.xhtml#Fig3) shows a grouping of three namespaces in one `kubectl get` command.

![](images/606829_1_En_10_Chapter/606829_1_En_10_Fig3_HTML.jpg)

A screenshot has a snippet of a 7-line code. It includes functions of h agrawal 7777 at cloudshell and kubec t l get n s default kube public kube system that returns the name, status, and age of 3 resources.

Figure 10-3

Grouping resources of the same type

#### Can You Group Resources of Different Types?

Yes, you can group resources of different types when running a `kubectl` command.

They can be grouped using the `<OBJECT_TYPE>/<OBJECT_NAME>` format. Figure [10-4](#606829_1_En_10_Chapter.xhtml#Fig4) shows a grouping of two different Kubernetes resources, a namespace and a service, in one `kubectl get` command.

![](images/606829_1_En_10_Chapter/606829_1_En_10_Fig4_HTML.jpg)

A screenshot has a snippet of a 7-line code. It includes functions of h agrawal 7777 at cloudshell, alias k g = kubec t l get within quotes, and k g service slash kubernetes namespace slash default that returns the name, type, cluster I P, external I P, port, status, and age, among others.

Figure 10-4

Grouping resources of different types

#### What Is the Broad Categorization of kubectl Commands?

The `kubectl` commands can be broadly categorized as shown in Table [10-1](#606829_1_En_10_Chapter.xhtml#Tab1).

Table 10-1.

| Category | Command | Description |
| --- | --- | --- |
| Basic | `create` | Creates a resource |
| `expose` | Exposes a workload as a Kubernetes service |
| `run` | Runs an image on the cluster |
| `set` | Sets a feature on an object |
| `explain` | Gets documentation for a resource |
| `get` | Gets a resource |
| `edit` | Edits a resource |
| `delete` | Deletes a resource |
| Advanced | `diff` | Diffs a live version against a would-be applied version |
| `apply` | Applies a configuration to a resource |
| `patch` | Updates fields of a resource |
| `replace` | Replaces a resource |
| `label` | Updates the labels on a resource |
| `annotate` | Updates the annotations on a resource |
| Deployment related | `rollout` | Manages the rollout of a resource |
| `scale` | Scales a deployment or a replica set |
| `autoscale` | Autoscales a deployment or a replica set |
| Cluster management related | `certificate` | Modifies certificate resources |
| `cluster-info` | Prints the cluster information |
| `top` | Displays CPU, memory usage |
| `cordon` | Marks a node as unschedulable |
| `uncordon` | Marks a node as schedulable |
| `drain` | Drains node in preparation for maintenance |
| `taint` | Adds a taint for the node |
| Troubleshooting related | `describe` | Describes a resource; detailed information |
| `logs` | Prints the logs for a container in a pod |
| `attach` | Attaches to a running container |
| `exec` | Executes a command in a container |
| `port-forward` | Forwards one or more local ports to a pod |
| `proxy` | Runs a proxy to the Kubernetes API server |
| `auth` | Inspects authorization |
| `debug` | Creates troubleshooting sessions for workloads and nodes |
| `events` | Lists events |

## Important kubectl Commands: A Cheat Sheet

In this section, we will go through all the important `kubectl` commands. This section serves as a cheat sheet for the `kubectl` commands.

### General Commands

The following are the commands to create a resource whose specification/template is present in a file named `Listing1.yaml`. The specification/template file extension can be `.yaml`, `.yml`, or `.json`.

```
kubectl apply -f Listing1.yaml
kubectl create -f Listing1.yaml
```

The following are the commands to create a resource whose specification is present over a web resource:

```
kubectl apply -f https://hagrawal7777.com/Listing1.yaml
kubectl create -f https://hagrawal7777.com/Listing1.yaml
```

The following command replaces a resource with another definition of the same resource present in a file named `Listing2.yaml`:

```
kubectl replace -f Listing2.yaml
```

The following command gets a complete list of resources supported by Kubernetes:

```
kubectl api-resources
```

The following commands gets a complete list of resources that fall (and do not fall) under a namespace. A few popular resources that are not namespaced are nodes, namespaces, and persistent volumes.

```
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=true
```

The following commands to get help (read documentation) about a given `kubectl` command:

```
kubectl get -h
kubectl create -h
kubectl delete -h
```

The following command reads the documentation of the resources. Please note that this command doesn’t support all the resources; only selected resources can be specified in this command. All workload resources such as pods, deployments, jobs, cronjobs, etc., are supported.

```
kubectl explain >>
```

The following command to print supported API versions of each resource:

```
kubectl api-versions
```

The following is the command to print the Kubernetes version:

```
kubectl version --output=yaml
```

The following is the command to view the Kubernetes cluster configuration from the `kubeconfig` file:

```
kubectl config view
```

The following is the command to list all events:

```
kubectl get events
```

The following is the command to display event details for a specific resource:

```
kubectl get event --field-selector involvedObject.name=ha-nginx-pod  --output json
```

The following is the command to disable warning messages. When we execute a command, sometimes a warning message gets printed; if you do not want the warning message to be printed, then you can disable it.

```
kubectl create -f listing1.yaml 2>&1 | grep -i -v "Warn"
```

The following is the command to print only selected columns of the resource. When you use the `kubectl get` command, it prints a couple of columns. If you do not want all those columns or you want to print some more columns, then you can specify the `custom-columns` clause to specify the list of columns.

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_UID:.metadata.uid'
```

The following is the command to create alias `kubectl` commands. There are many `kubectl` commands that you would use frequently; to save time, you can create an alias for the `kubectl` commands. For example, you can create an alias named `gpods` for getting the list of pods, and then instead of running `kubectl get pods`, you can simply run `gpods`.

```
alias gpods="kubectl get pods"
```

#### kubectl apply vs. kubectl create

The `kubectl apply` command is used to apply the configuration to a resource based on the configuration mentioned in the specification/template file. `kubectl create` is used to create a resource based on the configuration mentioned in the specification/template file.

Suppose `Listing1.yaml` contains a pod definition for a pod named `simple-pod`. If the `simple-pod` is not already created, then both the `kubectl apply -f Listing1.yaml` and `kubectl apply -f Listing1.yaml` commands will do the same job, i.e., create a pod named `simple-pod`. But if the `simple-pod` is already created, then the `kubectl create -f Listing1.yaml` command will fail with an error message, while the `kubectl apply -f Listing1.yaml` command will simply re-apply the same configuration again to the pod and succeed.

### Namespace Commands

The following is the command to create a namespace named `ha-namespace-n1`:

```
kubectl create namespace ha-namespace-n1
```

The following commands to list all namespaces:

```
kubectl get namespaces
kubectl get ns
```

The following is the command to get a namespace named `ha-namespace-n1`:

```
kubectl get ns ha-namespace-n1
```

The following commands to delete a namespace named `ha-namespace-n1`:

```
kubectl delete namespace ha-namespace-n1
kubectl delete namespace/ha-namespace-n1
```

The following is the command to set a namespace named `ha-namespace-n1` as the default namespace:

```
kubectl config set-context --current --namespace=ha-namespace-n1
```

The following is the command to view the default namespace:

```
kubectl config view --minify | grep namespace
```

### Pod Commands

The following are the commands to list all pods running in the default namespace:

```
kubectl get pods
kubectl get pod
```

The following is the command to list all pods running in any namespace:

```
kubectl get pods --all-namespaces
```

The following is the command to list all pods running in the `kube-system` namespace:

```
kubectl get pods --namespace=kube-system
```

The following is the command to display a detailed description of a pod named `ha-nginx-pod`. At the end of the output of these commands, events are displayed that can be useful for debugging purposes.

```
kubectl describe pod ha-nginx-pod
```

The following are the commands to delete a pod named `ha-nginx-pod`:

```
kubectl delete pod ha-nginx-pod
kubectl delete pod/ha-nginx-pod
```

The following is the command to print logs of the container named `ha-nginx-c-1` of pod `ha-nginx-pod`. Please note that if you have multiple containers in the pod, then you should specify the container details; otherwise, you can skip the container argument.

```
kubectl logs ha-nginx-pod -c ha-nginx-c-1
```

The following is the command to create a shell session with the container named `ha-nginx-c-1` of pod `ha-nginx-pod`. Please note that if you have multiple containers in the pod, then you should specify the container details; otherwise, you can skip the container argument.

```
kubectl exec -it ha-nginx-pod -c ha-nginx-c-1 -- /bin/bash
```

### Commands to Customize the kubectl Output

In this section, we will go through commands that can be used to customize the `kubectl` output. We will see them from the pod perspective, but they can also be used for other Kubernetes resources such as deployments, jobs, cronjobs, etc.

#### Labels, Label Selectors, and Annotation

The following is the command to show all pod labels:

```
kubectl get pods --show-labels
```

The following is the command to list all the pods that have a label key-value pair as `app=ha-nginx-p`:

```
kubectl get pods -l app=ha-nginx-p
```

The following is the command to select all pods that have the label key as `version` and the label value as either `v1` or `v2`:

```
kubectl get pods -l 'version in (v1,v2)'
```

The following are the commands to select pods based on pod phase status:

```
kubectl get pods --field-selector status.phase=Running
kubectl get pods --field-selector status.phase=Completed
kubectl get pods --field-selector status.phase=Pending
```

The following is the command to select pods based on specific annotation:

```
kubectl get pods --output=json | jq -r '["NAME","STATUS"],(.items[]|[select(.metadata.annotations["chapter-number"]="five")|.metadata.name,.status.phase])|@tsv' | column --table --separator $'\t'
```

#### Custom Columns

The following commands show how to select specific columns for display. To display a specific field/column, you must first determine its path/mapping. For example, if you want to display all container names, then you need to have the path/mapping such as `.spec.containers[*].name`. To prepare the mapping, you can print the entire pod object with the `kubectl get pod <<POD_NAME>> -o yaml` command.

The following is the command to display container details for all pods:

```
kubectl get pods -o custom-columns="List of containers":.spec.containers[*].name
```

The following is the command to display container details for a pod named `ha-nginx-pod`:

```
kubectl get pod ha-nginx-pod -o custom-columns="List of containers":.spec.containers[*].name
```

The following is the command to display the node name on which pods are running. Notice that there are three ways to do this. In the second approach, we are using an external JSON parser: `jq`. If you do not have `jq` installed, the second command will not work. The third approach displays many other columns, so if you prefer to keep the display brief, use the first two approaches.

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_NODE_NAME:.spec.nodeName'
kubectl get pods -o json | jq '.items[] | "Pod name: " + .metadata.name + " ||| Node name: " + .spec.nodeName'
kubectl get pod ha-nginx-pod -o wide
```

The following is the command to display the IP address of all the pods:

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_IP:.status.podIPs'
```

The following is the command to display port numbers for all the containers:

```
kubectl get pods -o custom-columns='POD_NAME:.metadata.name, POD_CONTAINER:.spec.containers[*].name, CONTAINER_PORT:.spec.containers[*].ports[*].containerPort'
```

#### Format Output

The following is the command to display the current pod configuration in the YAML format. This command is useful when you want to cherry-pick the pod spec fields and prepare a pod field mapping like `.metadata.name` or `.spec.containers[*].name`.

```
kubectl get pod ha-nginx-pod -o yaml
```

The following is the command to display the current pod configuration in the JSON format:

```
kubectl get pod ha-nginx-pod -o json
```

The following is the command to just display the pod name:

```
kubectl get pod ha-nginx-pod -o name
```

The following is the command to display pod details with some additional fields like the node name:

```
kubectl get pod ha-nginx-pod -o wide
```

#### Sort Objects

The following is the command to list all the pods sorted by pod name:

```
kubectl get pods --sort-by=.metadata.name
```

The following is the command to list all the pods sorted by phase status:

```
kubectl get pods --sort-by=.status.phase
```

### Workload Resource Commands

The following are the commands to get `DaemonSet`s:

```
kubectl get daemonsets
kubectl get daemonset
```

The following is the command to delete a `DaemonSet` named `ha-daemonset`:

```
kubectl delete daemonset ha-daemonset
```

The following are the commands to get `StatefulSet`s:

```
kubectl get statefulsets
kubectl get statefulset
```

The following is the command to delete a `StatefulSet` named `ha-ReplicaSet`:

```
kubectl delete statefulset ha-statefulset
```

The following are the commands to get `ReplicaSets`:

```
kubectl get replicasets
kubectl get replicaset
kubectl get rs
```

The following are the commands to delete a `ReplicaSet` named `ha-replicaset`:

```
kubectl delete replicaset ha-replicaset
kubectl delete rs/ha-replicaset
```

### Deployment Commands

The following are the commands to list all the deployments running in the default namespace:

```
kubectl get deployments
kubectl get deployment
```

The following is the command to list all the deployments running in any namespace:

```
kubectl get deployments --all-namespaces
```

The following is the command to list all the deployments running in the `kube-system` namespace:

```
kubectl get deployments --namespace=kube-system
```

The following is the command to get a deployment named `ha-nginx-deployment`:

```
kubectl get deployment ha-nginx-deployment
```

The following is the command to restart a deployment named `ha-nginx-deployment`:

```
kubectl rollout restart deployment ha-nginx-deployment
```

The following is the command to scale a deployment named `ha-nginx-deployment` to increase the number of pods from two to four:

```
kubectl scale --replicas=4 deployment ha-nginx-deployment
```

The following is the command to update the `ha-nginx-deployment` deployment to set a new image version. Here, `ha-nginx-c-1` is the name of the container.

```
kubectl set image deployment/ha-nginx-deployment ha-nginx-c-1=nginx:1.10.2
```

The following is the command to view the rollout status of a deployment named `ha-nginx-deployment`:

```
kubectl rollout status deployment ha-nginx-deployment
```

The following is the command to view the rollout history of a deployment named `ha-nginx-deployment`:

```
kubectl rollout history deployment ha-nginx-deployment
```

The following is the command to undo the rollout to a previous rollout version. Here, we are going back to the second revision of the deployment.

```
kubectl rollout undo deployment/ha-nginx-deployment --to-revision=2
```

### Jobs and CronJobs Commands

The following are the commands to list all the jobs running in the default namespace:

```
kubectl get jobs
kubectl get job
```

The following is the command to list all the jobs running in any namespace:

```
kubectl get jobs --all-namespaces
```

The following is the command to list all the jobs running in the `kube-system` namespace:

```
kubectl get jobs --namespace=kube-system
```

The following is the command to get a job named `ha-nginx-job-hello`:

```
kubectl get job ha-nginx-job-hello
```

The following commands to print the logs of a job named `ha-nginx-job-hello`:

```
kubectl logs job/ha-nginx-job-hello
kubectl logs pod/>>
```

The following is the command to print the detailed status information of a job:

```
kubectl get job ha-nginx-job-hello -o jsonpath={.status}
```

The following is the command to display a detailed description of a job named `ha-nginx-job-hello`. At the end of the output of these commands, events are displayed that can be useful for debugging purposes.

```
kubectl describe job ha-nginx-job-hello
```

The following commands to delete a job named `ha-nginx-job-hello`:

```
kubectl delete job ha-nginx-job-hello
kubectl delete job/ha-nginx-job-hello
```

The following commands to list all the cronjobs running in the default namespace:

```
kubectl get cronjobs
kubectl get cronjob
```

The following is the command to list all the cronjobs running in any namespace:

```
kubectl get cronjobs --all-namespaces
```

The following is the command to list all the cronjobs running in the `kube-system` namespace:

```
kubectl get cronjobs --namespace=kube-system
```

The following is the command to get a cronjob named `ha-nginx-cronjob`:

```
kubectl get cronjob ha-nginx-cronjob
```

The following is the command to display a detailed description of a cronjob named `ha-nginx-cronjob`. At the end of the output of these commands, events are displayed that can be useful for debugging purposes.

```
kubectl describe cronjob ha-nginx-cronjob
```

The following are the commands to delete a cronjob named `ha-nginx-cronjob`:

```
kubectl delete cronjob ha-nginx-cronjob
kubectl delete cronjob/ha-nginx-cronjob
```

### Networking Commands

The following commands to list all the services running in the default namespace:

```
kubectl get services
kubectl get svc
```

The following is the command to list all the services running in any namespace:

```
kubectl get services --all-namespaces
```

The following is the command to list all the services running in the `kube-system` namespace:

```
kubectl get services --namespace=kube-system
```

The following is the command to get a service named `ha-service`:

```
kubectl get service ha-service
```

The following is the command to display a detailed description of a service named `ha-service`. At the end of the output of these commands, events are displayed that can be useful for debugging purposes.

```
kubectl describe service ha-service
```

The following is the command to delete a service named `ha-service`:

```
kubectl delete service ha-service
```

The following is the command to display the endpoints of a service:

```
kubectl describe endpoints ha-service
```

The following is the command to list all the `Ingress` objects:

```
kubectl get ingress
```

The following is the command to describe the `Ingress` named `ha-ingress-fanout`:

```
kubectl describe ingress ha-ingress-fanout
```

The following is the command to delete an `Ingress` named `ha-ingress-fanout`:

```
kubectl delete ingress ha-ingress-fanout
```

The following is the command to display the DNS information of a service. Please note that to use this command you need to have a special pod with a `thefenns/jessie-dnsutils:1.3` container image or a similar networking image. In this case, `dnsutils` is the name of such a pod.

```
kubectl exec dnsutils -- nslookup ha-service
```

### Storage Commands

The following commands to list all persistent volume (PV) and persistent volume claims (PVCs):

```
kubectl get pv
kubectl get pvc
```

The following commands to display a detailed description of a PV named `ha-service` and a PVC named `ha-persistent-volume-claim`. At the end of the output of these commands, events are displayed that can be useful for debugging purposes.

```
kubectl describe pv ha-persistent-volume
kubectl describe pvc ha-persistent-volume-claim
```

The following is the command to display the PV and PVC details associated with a pod:

```
kubectl get pod ha-pod-pv -o custom-columns='POD_NAME:.metadata.name, POD_VOLUME_NAME:.spec.volumes[0].name, POD_VOLUME_PVC:.spec.volumes[0].persistentVolumeClaim.claimName'
```

The following commands to delete a PV and PVC:

```
kubectl delete pv ha-persistent-volume
kubectl delete pvc ha-persistent-volume-claim
```

The following commands to list all the config maps and secrets:

```
kubectl get configmap
kubectl get cm
kubectl get secret
```

### Node Commands

The following commands to list all the nodes. Recall that nodes are not namespaced resources, so having the `--all-namespaces` or `--namespace=kube-system` clause will not have any effect.

```
kubectl get nodes
kubectl get node
```

The following is the command to display a detailed description of a node named `ha-node`:

```
kubectl describe node ha-node
```

The following is the command to display the resource usage of a node named `ha-node`:

```
kubectl top node ha-node
```

The following is the command to mark a node named `ha-node` as unschedulable, to prevent any pod scheduling on that node:

```
kubectl cordon ha-node
```

The following is the command to mark a node named `ha-node` as unschedulable to prevent any pod scheduling on that node and evict any pod running on the node. Notice the important difference between the `cordon` command and the `drain` command. The `drain` command will additionally evict any pods that are running on the node.

```
kubectl drain ha-node
```

The following is the command to mark a node named `ha-node` as schedulable, allowing the Kubernetes controller to again resume scheduling pods on the node:

```
kubectl uncordon ha-node
```

The following is the command to add a taint to a node named `ha-node`:

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule
```

The following is the command to remove a taint from a node named `ha-node`:

```
kubectl taint nodes ha-node tk1=tv1:NoSchedule-
```

The following is the command to delete a node named `ha-node`:

```
kubectl delete node ha-node
```

## Summary

The Kubernetes command-line tool (`kubectl`) is the command-line interface for the Kubernetes cluster. `kubectl` is used for managing cluster resources and performing operations in the cluster.

To make API calls to the master node, `kubectl` needs the cluster information. `kubectl` finds the cluster information using the `<<<HOME_DIRECTORY>>>/.kube/config` file. This is commonly known as the `kubeconfig` file. A `kubeconfig` file contains cluster, user, and context information.

The general syntax for a `kubectl` command is as follows:

`kubectl [COMMAND] [TYPE] [NAME] [FLAGS]`

To create a Kubernetes resource, use the `kubectl create` command.

To create or apply the configuration to a Kubernetes resource, use the `kubectl apply` command.

To get a Kubernetes resource, use the `kubectl get` command.

To describe a Kubernetes resource, use the `kubectl describe` command.

To delete a Kubernetes resource, use the `kubectl delete` command.

With this, we have completed our Kubernetes learning journey. I hope you have enjoyed reading it as much as I have enjoyed writing it. And I hope that this is not the end but rather a beginning and that we will cross paths again with another book or in another format.

Before I complete the book, I would like to share a tip: I always try to learn from the official documentation or a published book because every published book goes through a rigorous review process and is always peer-reviewed by one or more technical reviewers to ensure the most accurate content possible. Since personal blogs frequently contain unreviewed material, there is always a 50/50 chance that what is written will be accurate or inaccurate. I learned this lesson early in my career when I used to refer to a lot of personal blog posts, but later, in many instances, I realized that I ended up learning something that was not a fact but rather a personal opinion or understanding. Therefore, I recommend that people read a published book or consult official documentation such as `kubernetes.io/docs`, `cloud.google.com/kubernetes-engine/docs` for Kubernetes,`docs.oracle.com/javase/tutorial/java/` for Java, and so on.

I opened the book with a Gita quote that says we have only the right to action but never the right to its fruits, so we should always give our best without becoming attached to the results. I would like to close the book with a quote from high-school basketball coach Tim Notke: “Hard work beats talent when talent doesn’t work hard.” So, do not worry about whether you were born talented or not; just keep on honestly giving your best because there is no substitute for hard work.

Index A Adapter containers ADD instruction Admission controllers Affinity and anti-affinity inter-pod node Amazon Elastic Kubernetes Service (Amazon EKS) Ambassador containers Annotations Anti-affinity Apache HTTPD Application programming Interface (API) kubelet master node (control plane) pods/services/modes Attribute-based access control (ABAC) mechanism Authentication and authorization digital certificate mechanisms Authorization Authorization mechanisms Automatic pod management Azure Kubernetes Service (AKS) B Backend as a service (BaaS) Base64 command Blue-green deployment strategy C Canary deployment strategy advantage application blue and green *vs.* canary release disadvantage service meshes zero downtime Canary release Certificate signing requests (CSRs) CI/CD pipelines Classless Inter-Domain Routing (CIDR) Cloud computing model advantage categorization definition deployment models serverless virtualization Cloud-native apps Cloud Native Computing Foundation (CNCF) categories containerization technologies ClusterIP service ExternalName Service headless Service .spec.clusterIP field template/specification CMD instruction Complete deployment Computer networking CIDR localhost NAT network bridge Computing system ConfigMap object alphanumeric characters creating immutable inside pod populating container environment variables populating volumes key-value format storage Kubernetes storage object plain text storage storage methods simple properties file specification file specifying literal values storage size Container image Containerization application deployment models container evolution traditional models virtual machine cloud computing cloud-native apps definition design architectures *n*-tier architecture peer-to-peer architecture server/clients tier architecture distributed *vs*. centralized design Docker See alsoDocker features fundamental concepts hypervisor graphical model host operating system native/bare metal virtual machine infrastructure Knative Kubernetes See alsoKubernetes microservices OCI solution OCP SeeOpenShift Container Platform (OCP) serverless technologies virtualization Container Network Interface (CNI) plugins Container Runtime Interface (CRI) Containers command execution logs and container image ephemeral execution logs depicting a running pod imagePullPolicy field of PodSpec controls immutable init kubelet life-cycle life-cycle states life-cycle hooks PostStart hook PreStop hook multicontainer pod patterns pod with single container self-heal stateless Container Storage Interface (CSI) contexts field COPY instruction cordon command Cron job history Linux command pod scheduling-related parameters template/specification code CSI ephemeral volumes current-context field custom-columns clause D DaemonSet deletion object a pod Default service account Default backend Delete reclaim policy Deployment blue-green deployment strategy canary deployment strategy deletion execution logs rollback of stalled rollout rollout history running successfully stalled rollout horizontal autoscaling life-cycle statuses complete deployment failed deployment progressing deployment matchLabels and labels namespaces pause and resume ReplicaSet restart Revision roll back rolling updates rollout running scale specification min ready seconds object pod template progress deadline seconds replicas revision history limit strategies and template .spec.strategy field and StatefulSet template triggers update workload resource Deployment commands DNS DNS Lookups Docker ADD instruction advantages, containers architecture build CI/CD pipelines client-server architecture CMD instruction compose container layer container runtime containers COPY instruction daemon definition Desktop development best practices Dockerfile .dockerignore efficient management, data Engine ENV instruction EXPOSE instruction Extensions features FROM Go programming language history image layer images image size small LABEL instructions microservices architecture network drivers new layer creation, image objects open-source as platform primary Docker commands Docker container-related commands Docker image-related commands general commands registries RUN commands security image size small multistage builds official/verified base image rebuilt images storage Swarm VOLUME instruction WORKDIR instruction Docker-based containerized application Docker container-related commands Dockerfile Docker Hub .dockerignore file Docker Image-related commands docker pull docker push docker trust command downwardAPI volume drain command Dynamically created persistent volume Dynamic NAT E emptyDir volume Endpoints EndpointSlice Enterprise service bus (ESB) ENV instruction Environment variables Ephemeral containers resource allocation limits uses Ephemeral volumes CSI description downwardAPI emptyDir generic Equality-based label selectors Exec liveness probe commands execution logs fields specification template/specification code EXPOSE instruction ExternalName Service F Failed deployment Field selectors Function as a service (FaaS) G Garbage collection cascading deletion finalizers objects/resources owner references template/specification Generic ephemeral volume Google Kubernetes Engine (GKE) Go programming language gpods Graphical user interface (GUI) H ha-ingress-fanout ha-namespace-n1 ha-nginx-c-1 ha-nginx-cronjob ha-nginx-deployment ha-nginx-job-hello ha-nginx-pod ha-node ha-persistent-volume-claim ha-service # character Horizontal autoscaling HTTP 401 Unauthorized response I IgnoredDuringExecution Image registry Infrastructure as a service (IaaS) Ingress Apache HTTPD application configuration controller create default back end description expose routes name-based virtual hosting object path-matching path types possible values single object spec.rules.host SSL termination test.com types Init container2 execution logs *vs.* normal container pod template/specification pod with Init containers INSTRUCTION commands Inter-pod affinity IP-per-pod J Job and CronJob objects Job ha-nginx-job-parallel-completion Jobs activeDeadlineSeconds backoffLimit batch processing command controller deletion level metadata.name field object parallelism ReplicaSet controller restartPolicy simple nonparallel spec.activeDeadlineSeconds spec.backoffLimit spec.template spec.template.spec.restartPolicy template/specification code workload resources Jobs and cronjobs commands JSON format JSON Web Token (JWT) K kind field Knative application kube-apiserver kubeconfig file kubectl API calls categorization cheat sheet command-line interface, Kubernetes cluster [COMMAND] option commands to customize the kubectl output annotation custom columns format output labels label selectors sort objects deployment commands [FLAGS] option general commands general syntax, kubectl commands gpods group resources different types same type gsvc jobs and cronjobs commands kubeconfig file kubectl apply *vs*. kubectl create [NAME] option namespace commands networking commands node commands Pod commands scripting language storage commands [TYPE] option workload resource commands kubectl apply kubectl apply-f Listing1.yaml commands kubectl config current-context command kubectl create configmap command kubectl create secret command kubectl delete command kubectl get command kubectl get configmap ha-config-map-o yaml command kubectl get pods kubectl get secret command kubectl get secret ha-secret-o yaml command Kubernetes annotations architecture benefits Borg features communication API server kubelet pods/services/nodes worker/master nodes container runtime definition Deployment objects eplicaSet features/advantages group definitions, related objects hard-code the default values history installation process cluster/local box configuration option Kubeadm Minikube JSON and YAML formats kube-proxy labels large clusters best practices Linux Foundation master node (control plane) API server cloud-controller-manager communicaion components controller manager etcd interactions scheduler worker nodes microservices architecture object definitions, large applications object management/garbage collection open-source container orchestrator orchestration capabilities Red Hat/OpenShift/GKE security Service worker nodes communicaion components container runtime Container Runtime Interface (CRI) kubelet kube-proxy services Kubernetes cluster Kubernetes cluster’s certificate authority (CA) Kubernetes-generated strings Kubernetes networking Kubernetes storage system ConfigMap object options Secret object volumes Kubernetes system Kubernetes workload resources deployment Job feature namespaces ReplicaSet kube-system namespace L Labels application design ha-pod kubernetes.io recommends and label selectors naming conventions objects same resource category template/specification code UID Label selectors libcontainer Linux command Linux Containers (LXC) Linux Foundation LoadBalancer Localhost M Main container Max surge parameter Max unavailable metadata.annotations metadata.data field metadata.labels field metadata.name field metadata.type field Microservice architecture advantages characteristics containerization graphical depiction monolithic architectural approach SOA architectural approach Minikube commands CRI-O container runtime Docker container runtime driver options error log requirements running status Monolithic architecture Multicontainer pod patterns adapter containers ambassador containers sidecar containers N Name-based virtual hosting Namespace automatic deletion big box commands concepts default disadvantage ha-namespace-n1 kube-node-lease kube-public kube-system logical metadata.label field metadata.namespace nodes and persistent volumes pods R&D environment resources segregate and manage template/specification file Namespace commands NamespaceLifecycle Network address translation (NAT) Network bridge Networking application classification CNI plugins commands containers containers within same pod interface ingress SeeIngress IP address IP allocation IP-per-pod network bridges perspective restrictions service SeeService See alsoComputer networking Node affinity Node commands nodeName field of PodSpec NodePort Service nodeSelector field of the PodSpec Nonparallel jobs Normal container *vs.* init container Normal pods nslookup O Object management client libraries cluster deployment managing process advantages/disadvantages configuration declarative configuration imperative command technique pod specification One-container-per-pod model Opaque value Open Container Initiative (OCI) OpenShift Container Platform (OCP) P, Q Parallel jobs and completions ha-nginx-job-parallel pods spec.completions spec.parallelism and spec.completions spec.parallelism or spec.completions template/specification code Pending status PersistentVolumeClaim object PersistentVolume object PersistentVolumeReclaimPolicy field Persistent volumes access modes claim object creating methods creation dynamic creation execution logs associated with pod associated with PVC pod with attached volume Kubernetes objects life cycle object one-to-one mapping reclaiming scope spec.capacity field spec.nodeAffinity field workload resources Platform as a service (PaaS) Pod affinity Pod commands Pod garbage collector (PodGC) Pod ha-namespace-pod Pod network policy Pod object Pod priority high-priority pods low-priority pods pod object PriorityClass object commands creation deletion execution logs fields globalDefault value template/specification code uses Pods affinity all namespaces anti-affinity back-end pod back-end service deployment specification breaches resource quota limits condition containers interface ContainersReady CPU and memory constraints commands LimitRange object limit range values pod creation, error created/managed deleting the pod deployable unit front-end service deployment specification importance initialized inter-pod affinity IP address in Kubernetes cluster life-cycle phases execution logs failed kubectl get pending running succeeded unknown matchExpressions more than one container networking new container nodeAffinity spec nodeName field of PodSpec nodeSelector field of the PodSpec object with single container one-container-per-pod model PodGC PodScheduled Ready requests and limits assigning, automatically commands CPU and memory configuration creation execution logs template/specification code values resources restarting of containers always Never OnFailure RuntimeClass scenarios schedule security self-heal static status *vs.* pod phase status storage volumes terminated-pod-gc-threshold field threshold with two containers within a pod Port address translation PostStart hook preferredDuringSchedulingIgnoredDuringExecution PreStop hook Probes configuration parameters definition liveness probe exec liveness probe SeeExec liveness probe httpGet liveness probe tcpSocket liveness probe mechanisms outcomes readiness probe commands container execution logs fields initialDelaySeconds period specification template/specification code startup probe types Progressing deployment PVC event R Read-only image layer ReadOnlyManymode Read-write container layer ReadWriteMany mode ReadWriteOnce mode ReadWriteOncePod mode Red Hat Enterprise Linux CoreOS (RHCOS) Red Hat Linux (RHEL) ReplicaSet deletion created by deployment objects independent of deployment object explicitly create explicitly use guarantees namespaces object replication controllers running pods self-healing specification work requiredDuringSchedulingIgnoredDuringExecution resourceFieldRef field Resource management CPU resources node quotas classification fields limit ranges limits namespaces quotas ResourceQuota requests and limits compute resources kube-scheduler limits configuration, pod request configuration, pod resources.limits.memory field resources.requests.memory field REST API Role-based access control (RBAC) mechanism Rolling updates configure deployment strategy max surge parameter max unavailable record spec.template workloads resources RUN commands Running command RuntimeClass S Secret object alternate authentication *vs.* ConfigMap object configuration-related data connecting third-party application creating methods Base64 encoding simple file specification file specifying literal values etcd data store inside pod populating container environment variables key-value pair large data storage Service ClusterIP Endpoints EndpointSlice hostname/IP LoadBalancer multiple endpoints NodePort Service object pod IP change pod selection port of the pod service discovery mechanisms .spec.sessionAffinity field two ports types Service account Service-oriented architecture (SOA) Set-based label selector Sidecar containers Single container spec.accessModes field spec.capacity field spec.containers.volumeMounts spec.csi field Spec.parallelism spec.persistentVolumeReclaimPolicy field spec.resources.requests.storage field spec.volumes field StatefulSet applications deletion deletion/scaling and deployment object Statically created persistent volume Static NAT Static pods Storage commands T, U Taints and tolerations deletion effects Exists operator kubectl taint command Kubernetes scheduler matching negative scenario positive scenario spec.tolerations field use cases Terminating status V Virtualization advantages automation solution cloud computing distributed architecture fault isolation isolation and allocation meaning microservice architecture portability resource efficient scalability/speed types Volume binding VOLUME instruction Volumes declaration description ephemeral mounting persistent phases pod types W, X WORKDIR instruction Workload resource commands Workload resources automatic pod management built-in DaemonSet See alsoDaemonSet single-component application/several components StatefulSet (*see also* StatefulSet) Y, Z YAML format