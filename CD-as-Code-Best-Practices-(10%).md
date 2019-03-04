
### - Hardware Recommendations:
* Configuration, build histories and plugin are in the $JENKINS_HOME
* RAM required for Jenkins Master can range from 200 MP for small installation to 70+GB for a single massive master.
* each node connection will take 2-3 threads, which equals about 2 MP. You will also need CPU  overhead for Jenkins if there are lots of users who are going to use the Jenkins by UI.
* is bad practice to have executors on the master.
    
    
* Agents should be generic for all builds rather than customized for a specific job or a set of jobs. The more generic the build agents, the more easily they are interchanged, which in turn allows for better use of resources and a reduced impact on productivity if some agents suffer an outage. 
    

### - The architecture of Scale:

* Vertical growth is when a master’s load is increased by having more configured jobs or orchestrating more frequent builds. This may also mean that more teams are depending on that one master.
    
* Horizontal growth is the creation of additional masters within an organization to accommodate new teams or projects, rather than adding these things to an existing single master.
    
    There are pitfalls associated with each of this, which require careful planning, here are a few things that need to consider:
* enough nodes
* Enough resources to manage more Jenkins masters, since Jenkins masters require manual configurations, update plug-ins, security updates, and rules. Downed masters will require a manual restart or any killed job because of the outage. 
* Consider segregating the most vital projects to separate masters to minimize the impact of a single downed master. Also consider converting any mission-critical project pipelines to Pipeline jobs, which have the ability to survive a master-agent connection interruption.
    
* The more jobs a master has configured, the longer it takes to load Jenkins after an upgrade or a crash. The use of folder and views to organize jobs can limit the number of that need to be rendered on startup.
    
    
### - Distributed Builds Architecture:
* Executing jobs on the master’s executors introduces a "security" issue: the "jenkins" user that Jenkins uses to run the jobs would have full permissions on all Jenkins resources on the master. This means that, with a simple script, a malicious user can have direct access to private information whose integrity and privacy could not be, thus, guaranteed.  
![master/agent](https://go.cloudbees.com/docs/cloudbees-documentation/cookbook/resources/ch01/master-slave.png)


* In a distributed builds environment, the Jenkins master will use its resources to only handle HTTP requests and manage the build environment. Actual execution of builds will be delegated to the agents. With this configuration it is possible to horizontally scale an architecture, which allows a single Jenkins installation to host a large number of projects and build environments.


### Master/agent communication protocols
There are different ways to establish a connection between master and agent:
* **The SSH connector**: Configuring an agent to use the SSH connector is the preferred and the most stable way to establish master-agent communication. Jenkins has a built-in SSH client implementation. This means that the Jenkins master can easily communicate with any machine with a SSHD server installed. The only requirements is that the public key of the master is part of the set of the authorized-keys of the agents. Once defined the host and the ssh key to be used (in the Manage Node → Add New Node configuration page), Jenkins will manage the communication automatically by installing the binaries of the agent program and starting/stopping the agent program as needed.

* **The JNLP-TCP connector**: In this case the communication is established starting the agent through Java Web Start (JNLP). With this connector the Java Web Start program has to be launched in the agent machine in 2 different ways:

Manually by navigating to the Jenkins master URL in the agent’s browser. Once the Java Web Start icon is clicked, the agent will be launched on the agent machine. The downside of this approach is that the agents cannot be centrally managed by the Jenkins master and each/stop/start/update of the agent needs to be executed manually on the agent machine in versions of Jenkins older than 1.611. **This approach is convenient when the master cannot instantiate the connection with the client (i.e. it runs outside a firewall whereas the agent runs inside)**.

* **The JNLP-HTTP connector**: This approach is quite similar to the JNLP-TCP Java Web Start approach, with the difference in this case being that the agent is executed as headless and the connection can be tunneled via HTTP(s).

* **Custom-script**: It is also possible to create a custom script to initialize the communication between master and agent if the other solutions do not provide enough flexibility for a specific use-case. The only requirement is that the script runs the java program as a java -jar slave.jar on the agent.


- Windows agents have the following options:
* **SSH-connector approach with Putty**
* **SSH-connector approach with Cygwin and OpenSSH**: This is the easiest to setup and recommended approach.
* **Remote management facilities (WMI + DCOM)**: With this approach, which utilizes the Windows Slave plugin), the Jenkins master will register the agent on the windows agent machine creating a Windows service. The Jenkins master can control the agents, issuing stops/restarts/updates of the same. However this is difficult to set-up and not recommended.
* **JNLP-connector approach:** With this approach it is possible to manually register the agent as Windows service, but it will not be possible to centrally manage it from the master. Each stop/start/update of the agent needs to be executed manually on the agent machine, unless running Jenkins 1.611 or newer.



### Creating fungible agents
* One best practice to avoid this failure is to configure a job with the assumption that the target agent does not have the necessary tools installed, and to include the tools’ installation as part of the build process.

* As mentioned previously, agents should be interchangeable and standardized in order to make them sharable and to optimize resource usage. Agents should not be customized for a particular set of jobs, nor for a particular team. CloudBees' recommendation is always to make agents general enough to be shared among jobs and teams, but there are exceptions.

* In order to ensure the execution of a job on a single/group of agents only (i.e. iOS builds on OSX agents only), it is possible to tie the job to the agent by specifying the agent’s label in the job configuration page. Note that the restriction has to be replicated in every single job to be tied and that the agent won’t be protected from being used by other teams.

### Setting up cloud agents:
Cloud build resources can be a solution for a case when it is necessary to maintain a reasonably small cluster of agents on-premise while still providing new build resources when needed.

In particular it is possible to offload the execution of the jobs to agents in the cloud thanks to ad-hoc plugins which will handle the creation of the cloud resources together with their destruction when they are not needed anymore:

* The EC2 Plugin let Jenkins use AWS EC2 instances as cloud build resources when it runs out of on-premise agents. The EC2 agents will be dynamically created inside an AWS network and de-provisioned when they are not needed.

* The JCloud plugin creates the possibility of executing the jobs on any cloud provider supported by JCloud libraries

### Master division strategies
1. By environment (QA, DEV, etc)
2. By org chart 
3. Group masters by product lines

### Scalable storage for masters:
* Storage is cheap and Jenkins does not require fast disk access to run well, so it is more advantageous to invest in a larger machine for your master over a faster one.

* Different operating systems for the Jenkins master will also allow for different approaches to expandable storage:
It is also recommended to choose a master with consideration for future growth in the number of plugins or jobs stored in your master’s $JENKINS_HOME. Storage is cheap and Jenkins does not require fast disk access to run well, so it is more advantageous to invest in a larger machine for your master over a faster one.

Different operating systems for the Jenkins master will also allow for different approaches to expandable storage:

* Spanned Volumes on Windows - On NTFS devices like Windows, you can create a spanned volume that allows you to add new volumes to an existing one, but have them behave as a single volume. To do this, you will have to ensure that Jenkins is installed on a separate partition so that it can be converted to a spanned volume later.

* Logical Volume Manager for Linux - LVM manages disk drives and allows logical volumes to be resized on the fly. Many distributions of Linux use LVM when they are installed, but Jenkins should have its our LVM setup.

* ZFS for Solaris - ZFS is even more flexible than LVM and spanned volumes and just requires that the $JENKINS_HOME be on its own filesystem. This makes it easier to create snapshots, backups, etc.

* Symbolic Links - For systems with existing Jenkins installations and who cannot use any of the above-mentioned methods, symbolic links (symlinks) may be used instead to store job folders on separate volumes with symlinks to those directories.

Additionally, to easily prevent a $JENKINS_HOME folder from becoming bloated, make it mandatory for jobs to discard build records after a specific time period has passed and/or after a specific number of builds have been run. This policy can be set on a job’s configuration page.

### Anatomy of a $JENKINS_HOME:
* TODO

### Choosing a backup strategy:
* TODO

### Resilient Jenkins Architecture:
* TODO

### Architecting for Manageability:
* TODO

### Troubleshooting for Stability
* TODO
* Using the Jenkins Metrics Plugin

### Continuous Delivery with Jenkins Pipeline
* TODO

### Artifact traceability with fingerprinting
* TODO

### Pipeline DSL Keywords
* Pipeline DSL Keywords


### Virtualization
*TODO

### Containers
Containerization is an alternative approach to virtualization, such that the elimination of hardware virtualization layers and direct execution "on the metal" allow containers to be "light-weight" and not suffer from some of the performance issues of traditional VMs.

![Container versus Virtual Machine](https://go.cloudbees.com/docs/cloudbees-documentation/cookbook/resources/ch06/container_vs_vm.jpg)

### Docker
![Automating application releases with Docker](https://go.cloudbees.com/docs/cloudbees-documentation/cookbook/resources/ch06/docker-publish-pipeline.png)

Notes from this link:
https://go.cloudbees.com/docs/cloudbees-documentation/cookbook/book.html

