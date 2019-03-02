[ Certified Jenkins Engineer ]
  [ Distributed Builds ]
    Nodes with specific configurations can be tagged that pipeline steps to that configuration are directed to that node- 
    in most cases Artifact, progress reports, build results send back to master repository
    One master can manage 99 agent max
    Master / Agent communication is via SSH(preferred) or JNLP(TCP or HTTP)
    Agent should be &quot;fungible&quot;(replaceable). means, the local configuration on agent should be kept to a minumum and global configuration on master shoud be preferred.

  [ Security ]
    Authentication vs Authorization
    Authentication is process of verifying who you are.
    Authorization is the process of determining what you are allowed to do.

  [ Testing ]
    build.xml -&gt; means this project used ant--- if it was pom.xml -&gt; then maven

  [ Plugins ]
    safeRestart command is best way to restart Jenkins. Normal restart can kill the running jobs... Jenkins url/safeRestart

  [ Master Agent Connectors and Protocol ]
    no need to instal jenkins on agent machine
    JNLP for window - and - SSH for linux base agents
    Remoting library hande the comminication between agents and master

  [ Pipeline Concepts ]
    (In Jenkins generally, a “node” means any computer that is part of your Jenkins installation, whether that computer is used as a master or as an agent).
    A “step” (often called a “build step”) is a single task that is part of sequence. Steps tell Jenkins what to do.
    A “stage” is a step that calls supported APIs. Pipeline syntax is comprised of stages. Each stage can have one or more build steps within it.
    executor - An “executor” is a computational resource for compiling code. It can run on master or agent machines, either by itself or in parallel with other executors. Jenkins assigns a java.lang.Thread to each executor.
    Jenkins assigns a java.lang.Thread to each executor.
    Node In pipeline coding contexts, as opposed to Jenkins generally, a “node” is a step that does two things, typically by enlisting help from available executors on agents:  Schedules the steps contained within it to run by adding them to the Jenkins build queue (so that as soon as an executor slot is free on a node, the appropriate steps run).  Creates a workspace, meaning a file directory specific to a particular job, where resource-intensive processing can occur without negatively impacting your pipeline performance. Workspaces last for the duration of the tasks assigned to them.
    Check the Use Groovy Sandbox option below the Script text area. Note: If you are a Jenkins administrator (in other words, authorized to approve your own scripts), sandboxing is optional but efficient, because it lets scripts run without approval as long as they limit themselves to operations that Jenkins considers inherently safe.
    A multi-branch pipeline project always includes a Jenkinsfile in its repository root. Jenkins automatically creates a sub-project for each branch that it finds in a repository with a Jenkinsfile.

  [ Pipeline ( the artist formerly known as "Workflow" ) ]
    resemble : look like, be similar to
    Value Stream Mapping (VSM) is used to identify areas where improvements can be made, to make processes as efficient as possible.
    `Snippet Generator` is used to generate groovy script

  [ Pipeline Global Libraries ]
    The Multibranch Pipeline project type enables you to implement different Jenkinsfiles for different branches of the same project. In a Multibranch Pipeline project, Jenkins automatically discovers, manages and executes Pipelines for branches which contain a Jenkinsfile in source control.
    Global Shared Libraries :  There are several places where Shared Libraries can be defined, depending on the use-case. Manage Jenkins » Configure System » Global Pipeline Libraries as many libraries as necessary can be configured.  Add a Global Pipeline Library Since these libraries will be globally usable, any Pipeline in the system can utilize functionality implemented in these libraries.  These libraries are considered &quot;trusted:&quot; they can run any methods in Java, Groovy, Jenkins internal APIs, Jenkins plugins, or third-party libraries. This allows you to define libraries which encapsulate individually unsafe APIs in a higher-level wrapper safe for use from any Pipeline. Beware that anyone able to push commits to this SCM repository could obtain unlimited access to Jenkins. You need the Overall/RunScripts permission to configure these libraries (normally this will be granted to Jenkins administrators).
    Folder-level Shared Libraries Any Folder created can have Shared Libraries associated with it. This mechanism allows scoping of specific libraries to all the Pipelines inside of the folder or subfolder.  Folder-based libraries are not considered &quot;trusted:&quot; they run in the Groovy sandbox just like typical Pipelines.
     Pipeline has built-in support for interacting with Docker from within a Jenkinsfile.

  [ High Availability ]
    Jenkins does not have direct support for High Availability (if  master goes down) - 
    enkins doesn't have a great HA story; the best you can do with the open source version is to put all of the files in $JENKINS_HOME on a shared file system, and then have a cold standby master machine that you can spin up if the active master goes down. That would reduce your failover time to however long it takes for the master to restart, which is usually just a few minutes.
    active jenkins and cold jenkins
    another way, can be : put the jenkins installation in the repo (git hub for example), this time we launch the jenkins can get the same configuration each time.  the folder can get large, we need to trip the artifact from the perp. basically, we are storing the Jenkins in repo.  
    the big problem with High Availability of Jenkins in all options is of you have a running pipeline, that might disappear
    also, we might have the copy of the artifacts to a shared storage. because if Master Jenki ns goes down, all the artifacts goes with it.
    In future maybe we will have better options from Jenkins for  High Availability

[ Certified Ethical Hacker (CEH) - Linux Academy's Prep Course ]
  [ Viruses and Worms ]
    Worms can spread to system independently, but viruses need user interaction. 

  [ Ransomware ]
    Ransomware is kind of malicious software, which bock the files or thread to publish the file, till they get paid.
