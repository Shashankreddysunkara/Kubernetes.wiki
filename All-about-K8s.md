Container: A container is defined as a collection of software processes unified by one namespace with access to an operating system kernel that it shares with other containers and little or no access between them. 

Docker modifies this definition by saying that a **container is a runtime instance** of Docker images that contain three things, a Docker image, an execution environment, and a standard set of instructions.

In oops terminology, docker is an object and class is a docker image.

Docker Engine and the Docker Store, sometimes referred to as the Docker Hub. 

The Docker Engine is comprised of runtime and packaging tools and is required to be installed on the hosts that run Docker. 

The Docker Store is an online cloud service where users can store and share their Docker images.

 Docker provides many more services than we can cover here, but feel free to check out the Docker courses in the library. 


One question that comes up a lot is what is the difference between a container and a virtual machine? Containers might look like a VM, but these are two distinct technologies. 

**In a VM, each virtual machine includes many applications, all the necessary binaries and libraries that would exist on the OS, and the entire guest operating system to interact with them. **

On the other hand, **a container will include the application and all of its dependencies, but will share the kernel with the other containers. **

**It is not tied to any specific infrastructure other than having the Docker Engine installed on its host.**
 
**It'll run an isolated process in the user space on the host operating system. This allows containers to run on almost any computer, infrastructure, or cloud. **

From a high level, containers provide benefits to both developers and DevOps folk alike. Developers like them because it's easy to create applications that are portable and packaged in a standard way. They also make the process of deployment very easy and repeatable. Testing, packaging, and integrations can be automated in an easier way than before. 

Containers support newer microservices architectures, which fit better from a developer mindset. And finally, containers help alleviate platform compatibility issues. From a DevOps standpoint, using containers simplifies release management. 

Deployments become much more reliable, which improves the speed and frequency of releases. The application lifecycle is consistent. 

They can be configured once and run multiple times, making the process more repeatable and efficient. Environments can be made more consistent. No more process differences between the dev, staging, and production environments. Scaling applications also becomes a lot simpler. 

Containers take a few seconds to deploy to a host, which makes the process of adding extra workers easier and the workload can grow and shrink more quickly for on-demand use cases. 

One of the biggest value adds of using container technologies in an enterprise is that developers and DevOps team now have a common language to collaborate. Both sets of teams can describe their needs and architectures in terms of containers using the same vocabulary for dev and deployment. Issues that come up in production by a DevOps team can be easily communicated back to a development team. The dev team can isolate and debug specific issues to a container level, eliminating problems relating to differences in hosts or runtime issues with applications. With all the benefits that containers bring to the table, it's no wonder that there's such a dramatic increase in their use. 

A Forrester survey conducted in 2017 indicated that organizations expect the number of containerized apps will rise by 80% in 2019. The white paper is a great read and talks about some of the most prominent use cases of containers in different sized orgs. Organizations use containers to build applications to incorporate a microservices-based architecture. Newer applications are built with a microservices mindset using containers underneath to realize this, and legacy applications are shipped as containers to fit the microservices mold as well. Finally, containers assist with code agility and help you build a continuous integration or continuous deployment pipeline. 

**This use case really pushes an IT team to develop, test, and deploy applications faster in a more automated fashion. Hopefully by now it's clear why enterprises have started to adopt containers in such a big way. Now that we understand what containers are all about, let's see where Kubernetes plays a role.**


How do you manage all these running containers on a single host, and more importantly, across your whole infrastructure? This is where the idea of container orchestrators come in. Container orchestration solves the problem of deploying multiple containers either by themselves or as a part of an application across many hosts. From a high level some of the features required are the ability to provision hosts, start containers in a host, be able to restart failing containers, have the ability to link containers together so that they can communicate with their peers, expose required containers as services to the world outside the cluster, and scaling the cluster up or down. There are a few solutions in the container orchestrations base, and we'll cover more of these later on. 


Kubernetes is an open-source platform designed to automate the deployment, scaling, and operation of containers. The real goal of the platform is to foster an ecosystem of components and tools that relieve the burden of running applications in public and private clouds. 

Kubernetes, often called K8S or Hubernetes, is an open-source platform that started at Google. 

Internally, all of the Google infrastructure relies on containers and generates more than two billion container deployments a week, all powered by an internal platform called Borg. Borg was the predecessor to Kubernetes and the lessons learned from developing Borg over the years has become the primary building blocks in the development of Kubernetes. Simply put, using Kubernetes in your infrastructure gives you a platform to schedule and run containers on clusters of your machines, whether it's on bare metal, virtual machines, in a private data center, or in the cloud. This means no more golden handcuffs and opens up opportunities to have hybrid cloud scenarios for your folks migrating towards the cloud. 

Because Kubernetes is a container platform, you can use Docker containers to develop and build applications, and then use Kubernetes to run these applications in your infrastructure. It's important to note that you don't have to use Docker containers. You can use rkt by CoreOS or other container platforms. However, most users in the container ecosystem use Docker containers, so we'll use Docker for this course. There are many companies that use Kubernetes today for different use cases. I'll discuss a few of these to document common ways companies are using Kubernetes. Box has been moving towards a MIC services architecture for their infrastructure and became an early adopter. Kubernetes has provided Box's developers a common development platform to build MIC services. Also, since Kubernetes can run on bare metal, just as well as the cloud, Box could create a migration strategy to Google Cloud. It could also use the same tools and concepts to run across their existing data center and the new Google Cloud. Pokemon GO. When a game has the motto "Got to catch them all," it retrospectively comes as no shock that as soon as it launched, within half an hour, traffic surged and crashed all Pokemon GO servers. To keep up with traffic, Niantic got help from teams at Google to move Pokemon GO to the Google container engine. To date, Pokemon GO is the largest Kubernetes deployment on the Google container engine. Due to the scale of the cluster and accompanying TrueBit, a multitude of bugs were identified, fixed, and merged back to the Kubernetes code base. eBay was an early adopter of OpenStack, and used OpenStack as the platform to run their virtual machines. However, as the infrastructure grew, developers found it easier to manage and deploy containers as opposed to working with .bms or applications directly on OpenStack. As a result, eBay moved to use the Kubernetes platform from OpenStack Magnum. This allowed the company to manage the infrastructure more easily and allowed their developers to continue to be agile and productive. In the next section, we'll take a look at why Kubernetes is so effective and why people like it so much.

 I want to give you one of my favorite definitions of Kubernetes that I've heard so far. It's by Joe Beda, who's one of the original Kubernetes developers, and now the CTO of Heptio, which is doing a lot of cool things in the Kubernetes and Cloud Native Landscape. He said, Kubernetes is an open source project that enables software teams of all sizes, from a small startup to a Fortune 100 company, to automate deploying, scaling, and managing applications, on a group, or cluster of server machines. These applications can include everything from internal-facing web apps, like content managing systems to marquee web properties like Gmail, to big data processing. I really like this quote because it encompasses what I think about when I think Kubernetes. In this section, we'll breakdown the different features of Kubernetes that makes it a great platform to manage your containerized applications. Let's take a look at some of these. First up, Multi-host Container Scheduling. This feature is handled by the Kube-scheduler, which assigns containers, also known as Pods in Kubernetes to hosts, which are called Nodes, at runtime. It accounts for resources, quality of service, policies, and user specifications before scheduling. Scalability and Availability. The Kubernetes Master can be deployed in a highly available configuration. Mult-region deployments are available, as well. Scalability. In Kubernetes one eight, the architecture supports up to a 5,000 node cluster, and can run 150,000 Pods. The Pods can be horizontally scaled via an API. Flexibility and Modularization. Kubernetes has a plug-and-play architecture which allows you to extend it when you need too. There are specific add-ons for network drivers, service discovery, container runtime, visualization, and command. If there are tasks that you need to perform for your environment, specifically, you can also create add-ons to suit your needs. Two features that allow Kubernetes Clusters to scale are Registration and Discovery. New Worker Nodes can seamlessly register themselves with a Kubernetes Master Node. Kubernetes also include Service Discovery out of the box. Service Discovery allows for automatic detection of new services and endpoints via DNS or environment variables. Kubernetes also allows for Persistent Storage, which is a much requested feature when working with containers. Pods can use persistent volumes to store data, and the data is retained across pod restarts or crashes. Application Upgrades is one area where the Kubernetes project has done a lot of pioneering work. Application upgrades are supported out of the box, as well as application rollbacks. When it comes to Kubernetes Maintenance and Upgrades, Kubernetes features are always backward compatible for a few versions. All APIs are also versioned. And, when upgrading, or running maintenance on a host, you can unschedule the host, so that no deployments can take place on it. Once you're done, you can simply turn the host back on, again, and schedule deployments or jobs on it. In terms of Logging and Monitoring, application monitoring, or health checks, are built in. TCP, HTTP, or container exec health checks are available out of the box. There are also health checks to give you the status of the Nodes, or failures monitored via the Node Controller. The Kubernetes status can also be monitored via add-ons like Heapster or cAdvisor. And finally, you can use existing logging frameworks like Elg in Kubernetes, or extend out and use your own. Management of Secrets. Sensitive data is a first-class citizen in Kubernetes. Secrets are mounted as data volumes or environment variables, and they are also specific to a single namespace. So, these aren't shared across all applications. And finally, the Community. Kubernetes is one of the strongest open-source communities out there. We're over a 1,000 commits a month, and is governed by the Cloud Native Computing Foundation, also known as the CNCF. Kubernetes also has really good documents. I find myself looking over Kubernetes docs on a regular basis, and really appreciate how comprehensive they are. In terms of meetups and conferences, KubeCon is the big conference that happens twice a year, where the larger Kubernetes features are released. Also, there are meetups that happen on a monthly basis in many cities. Check out meetup.com to see if there is one and your area. There's also a slack chat group for Kubernetes that is very active. Once you join slack, you'll find different special interest group rooms, where the maintainers hang out and is great place to ask questions. For example, you'll typically find me in the (mumbles) room. In this section, I've covered some of the most compelling features in Kubernetes and why you'd want to pick Kubernetes for your org. Next up, I'll talk about what some of the other orchestrators are.

**Kuberbetes arc**
***

Let's take a look at the entire Kubernetes Cluster Architecture. As you can tell, its got a lot of boxes, and even more arrows. Let's break this down and build it back up. First up, we have the Master Node. This guy is responsible for the overall management of the Kubernetes Cluster. Its got three components that take care of communication, scheduling, and controllers. These are the API Server, Scheduler, and Cluster Manager. The Kube API Server, as the name states, allows you to interact with the Kubernetes API. It's the front end of the Kubernetes control plane. Next up, we have the Scheduler. The Scheduler watches created Pods, who do not have a Node design yet, and designs the Pod to run on a specific Node. The Controller Manager runs controllers. These are background threads that run tasks in a cluster. The controller actually has a bunch of different roles, but that's all compiled into a single binary. The roles include, the Node Controller, who's responsible for the worker states, the Replication Controller, which is responsible for maintaining the correct number of Pods for the replicated controllers, the End-Point Controller, which joins services and Pods together. Service account and token controllers that handle access management. Finally, there's that CD, which is a simple distributed key value stored. Kubernetes uses etcd as its database and stores all cluster data here. Some of the information that might be stored, is job scheduling info, Pod details, stage information, etc. And, that's the Master Node. You interact with the Master Node using the Kubectl application, which is the command line interface for Kubernetes. Kubectl is also also called Kubectl, in some instances, but I'm going to say Kubectl for the rest of the course. Kubectl has a config file called a Kubeconfig. This file has server information, as well as authentication information to access the API Server. We wouldn't get anywhere without Worker Nodes, though. These Worker Nodes are the Nodes where your applications operate. The Worker Nodes communicate back with the Master Node. Communication to a Worker Node is handled by the Kubelet Process. It's an agent that communicates with the API Server to see if Pods have been designed to the Nodes. It executes Pod containers via the container engine. It mounts and runs Pod volume and secrets. And finally, is aware of Pod of Node states and responds back to the Master. It's safe to say that if the Kubelet isn't working correctly on the Worker Node, you're going to have issues. As I mentioned before, Kubernetes is an container orchestrator, so the expectation is that you have a container native platform running on your Worker Nodes. This is where Docker comes in and works together with Kubelet to run containers on the Node. You could use alternate container platforms, as well, like (mumbles), but not a lot of folks do this anymore. The next process I'll talk about is the Kube-proxy. This process is the Network Proxy and load balancer for the service, on a single Worker Node. It handles the network routing for TCP and UDP Packets, and performs connection forwarding. Alright, we're in homestretch. Having the Docker Demon allows you to run containers. Containers of an application are tightly coupled together in a Pod. By definition, a Pod is the smallest unit that can be scheduled as a deployment in Kubernetes. This group of containers share storage, Linux name space, IP addresses, amongst other things. They're also call located and share resources that are always scheduled together. Once Pods have been deployed, and are running, the Kubelet process communicates with the Pods to check on state and health, and the Kube-proxy routes any packets to the Pods from other resources that might be wanting to communicate with them. Worker Nodes can be exposed to the internet via load balancer. And, traffic coming into the Nodes is also handled by the Kube-proxy, which is how an End-user ends up talking to a Kubernetes application. That's the entire Kubernetes architecture. We'll go into more detail on these components in the coming section. But, from a high level, you know how everything works together.

![k8s arc.](https://github.com/Shashankreddysunkara/Kubernetes/blob/master/Screen%20Shot%202019-05-08%20at%206.05.47%20PM.png)

**Building blocks:**
***

![k8s cluster](https://github.com/Shashankreddysunkara/Kubernetes/blob/master/Screen%20Shot%202019-05-08%20at%206.09.06%20PM.png)

I covered the overall Kubernetes cluster architecture. In this section, we'll take a deeper look at some of the components and concepts that one uses on worker Nodes to build applications and Kubernetes. This is another way to look at the same architecture, but from a cluster perspective. 

From this perspective, the Master is responsible for managing the cluster. It coordinates all the activities in the cluster and communicates with the Nodes to keep Kubernetes and your applications running. 

The Node serves as a worker machine in the Kubernetes Cluster. 

One important thing to note is that this Node can be a physical computer or a virtual machine. The Node has the following requirements. Each Node must have a Kubelet running, container tooling, like Docker, a kube-proxy process running, and a process like Supervisord, so it can restart components. I'll go over more details of the specifics of these components in a later section. 

**One thing to note is that if you're using Kubernetes in a production like setting, it's recommended that you have at least a three Node cluster. **

For now, we will use **Minikube**, which is a tool run Kubernetes locally. 

It's a lightweight Kubernetes implementation that creates a virtual machine, on your local box, and deploys a simple cluster containing of one single Node. 

Your applications run on Nodes, so let's take a look at the most basic construct needed to build a Kubernetes app. This is called a Pod. In the Kubernetes model, a Pod is the simplest unit that you can interact with. You can create, deploy, and delete Pods, and it represents one running process in your cluster. 

A Pod contains the following things. Your Docker application container, storage resources, a unique network IP, and options that govern how the container should run. In some scenarios, you can have multiple docker containers running in a Pod, but a Pod represents one single unit of deployment, a single instance of an application in Kubernetes that's tightly coupled and shares resources. 

Pods are designed to be ephemeral, disposable entities. I never create Pods just by themselves in a production application. I only do that when I need to test whether the underlying containers actually work. Pods also don't self-heal. If a Pod dies, for some reason, it will not be rescheduled. Also, if a Pod is exited from a Node because of lack of resources, it will not be restarted on different healthier Nodes. There are higher level constructs to manage and add stability to Pods, called controllers. 

**So pro-tip, don't use a Pod directly. Use a controller instead, like a deployment. **


Through its life-cycle, a Pod has the following states. 

**Pending**, which means that the Pod has been accepted by the Kubernete system, but a container has not been created yet. 

**Running**, where a Pod has been scheduled on a Node, and all of its containers are created, and at least one container is in a running state. 

**Succeeded**, which means that all the containers in the Pod have exited with an exit stat of zero, which indicates successful execution, and will not be restarted. 

A **failed state**, which means all the containers in the Pod have exited and at least one container has failed and returned a non-zero exit status. 

Or, my favorite, which is the CrashLoopBackOff. This is where a container fails to start, for some reason, and then Kubernetes tries over and over and over again to restart the Pod. 

Now that we've discussed two basic concepts, Nodes and Pods, we'll build on these concepts and talk about deployments, replicasets, and services.

**Deployments, Replicasets, and Services**
***

We've seen how pods are the basic building blocks in Kubernetes. As discussed, we don't want to use them by themselves and want to use controllers instead. 

Now, we'll go over what controllers are and how they help us. 

Before we dive into the details, it's good to understand what problems controllers actually help us solve. 

These are application reliability, where multiple instances of an application running prevent problems if one or more instance fails. 

Scaling. When your pods experience a high volume of requests, Kubernetes allows you to scale up your pods, allowing for a better user experience. 

And finally, load balancing, where having multiple versions of a pod running allow traffic to flow to different pods and doesn't overload one single pod or a node. 

I'll cover the following kinds of controllers: **ReplicaSets**, **deployments**, **DaemonSets**, **jobs**, and **Services**. 

First off, 

**ReplicaSets:** A ReplicaSet has one job, it ensures that the specified number of replicas for a pod are running at all times. If the number of pods is less than what the ReplicaSet expects, for example, when a pod might have crashed, the ReplicaSet controller will start up a new pod, however, you can't actually declare a ReplicaSet by itself. You'll need to use it within a deployment, so let's look at what that is. 

**Deployments:** A Deployment Controller provides declarative updates for pods and ReplicaSets. This means that you can describe the desired state of a deployment in a YAML file and the Deployment Controller will align the actual state to match. Deployments can be defined to create new ReplicaSets or replace existing ones with new ones. Most applications are packages deployments, so chances are, you'll end up creating Deployments more than anything else.

Essentially, a deployment manages a ReplicaSet which, in turn, manages a pod.

![deployments, replicasets and pod](https://github.com/Shashankreddysunkara/Kubernetes/blob/master/Screen%20Shot%202019-05-08%20at%206.53.36%20PM.png)

The benefit of this architecture is that deployments can automatically support a role-back mechanism. 

A new ReplicaSet is created each time a new Deployment config is deployed, but it also keeps the old ReplicaSet. This allows you to easily roll back to the old state if something isn't quite working correctly. 

Deployment Controllers and objects are higher-level constructs that were introduced to solve specific issues. 

**Pod management:** where running a ReplicaSet allows us to deploy a number of pods and check their status as a single unit. 

**Scaling a ReplicaSet:** which scales out the pods and allows for the deployment to handle more traffic. Pod updates and role-backs, where the Deployment Controller allows updates to the PodTemplateSpec. 

This creates a new ReplicaSet and deploys a newer version of the pod. Also, if you don't like what you see in the newer version of the pod, just roll-back to the old ReplicaSet. 

**Pause and resume:** Sometimes we have larger changesets or multiple updates that need to happen to a deployment. In these scenarios, we can pause a deployment, make all the necessary updates, and then resume the deployment. Once the deployment is resumed, the new ReplicaSet will be started up and the deployment will update as expected. 

Please note that while a deployment is paused, it means that only updates are paused, but traffic will still get passed to the existing ReplicaSet as expected. 

And finally, 

**status:** Getting the deployment status is an easy way to check for the health of your pods and identify issues during a roll-out. We'll go deeper into how deployments work in the demo section of this course. 

You might have come across **Replication Controllers** if you search for Kubernetes controllers. 

**This was an early implementation of ReplicaSets, but it has since been replaced by deployments and ReplicaSets,** so in short, use deployments and ReplicaSets instead. 

Next, **DaemonSets:** DaemonSets ensure that all nodes run a copy of a specific pod. As nodes are added or removed from the cluster, a DaemonSet will add or remove the required pods. Deleting a DaemonSet will also clean up all the pods that it created. The typical use case for a DaemonSet is to run a single log aggregator or monitoring agent on a node. 


**Jobs:** A job, as the name suggests, is basically a supervisor process for pods carrying out batch processes to completion. As the pod completes successfully, the job tracks information about the completion state of the pod. Jobs are used to run individual processes that need to run once and complete successfully. Typically, jobs are run as a cron job to run a specific process at a specific time and repeat at another time. 

You might use a cron job to run a nightly report or database backups, for example.

**Service:**  A service provides network connectivity to one or more pods in your cluster. When you create a service, it's designed a unique IP address that never changes through the lifetime of the service. Pods are then configured to talk to the service and can rely on the service IP on any requests that might be sent to the pod. Services are a really important concept because they allow one set of pods to communicate with another set of pods in an easy way. It's a best practice to use a service when you're trying to get two deployments to talk to each other. That way, the pod in the first deployment always has an IP that they can communicate with regardless of whether the pod IPs in the second deployment changes. For example, when your front-end deployment needs to call a back-end deployment, you want to address the back-end with a service IP. Using the Backend Pod IP is a bad choice here because it can change over time and would wreak havoc for your application. A service provides an unchanging address so that the Frontend Pods can effectively talk to them at all times. There's a few kind of services that you can use. Internal services, where an IP is only reachable from within the cluster, this is the cluster IP in Kubernetes speak, then there are external services where services running web servers, or publicly accessible pods, are exposed through an external endpoint. These endpoints are available on each node through a specific port. This is called a NodePort in Kubernetes speak. And finally, we have the load balancer. This is for use cases when you want to expose your application to the public internet. It's only used when you are using Kubernetes in a cloud environment backed by a cloud provider such as AWS. I've covered a lot of basic concepts in this section. If you're a little fuzzy on some of this, I think that seeing it in action in our demo section will help clarity some of these concepts. Next up, we will learn about how to organize your applications with Labels, Selectors, and NameSpaces. 
