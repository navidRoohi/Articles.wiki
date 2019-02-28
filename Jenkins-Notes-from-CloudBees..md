
### - Hardware Recommendations:
     - Configuration, build histories and plugin are in the $JENKINS_HOME
     - RAM required for Jenkins Master can range from 200 MP for small installation to 70+GB for a single massive master.
     - each node connection will take 2-3 threads, which equals about 2 MP. You will also need CPU  overhead for Jenkins if there are lots of users who are going to use the Jenkins by UI.
      - is bad practice to have executors on the master.
    
    
    - Agents should be generic for all builds rather than customized for a specific job or a set of jobs. The more generic the build agents, the more easily they are interchanged, which in turn allows for better use of resources and a reduced impact on productivity if some agents suffer an outage. 
    

### - The architecture of Scale:

     - Vertical growth is when a master’s load is increased by having more configured jobs or orchestrating more frequent builds. This may also mean that more teams are depending on that one master.
    
    - Horizontal growth is the creation of additional masters within an organization to accommodate new teams or projects, rather than adding these things to an existing single master.
    
    There are pitfalls associated with each of this, which require careful planning, here are a few things that need to consider:
    - enough nodes
    - Enough resources to manage more Jenkins masters, since Jenkins masters require manual configurations, update plug-ins, security updates, and rules. Downed masters will require a manual restart or any killed job because of the outage. 
    -  Consider segregating the most vital projects to separate masters to minimize the impact of a single downed master. Also consider converting any mission-critical project pipelines to Pipeline jobs, which have the ability to survive a master-agent connection interruption.
    
    - ** The more jobs a master has configured, the longer it takes to load Jenkins after an upgrade or a crash. The use of folder and views to organize jobs can limit the number of that need to be rendered on startup.
    
    
### - Distributed Builds Architecture:
    -- ** Executing jobs on the master’s executors introduces a "security" issue: the "jenkins" user that Jenkins uses to run the jobs would have full permissions on all Jenkins resources on the master. This means that, with a simple script, a malicious user can have direct access to private information whose integrity and privacy could not be, thus, guaranteed.  
![master/agent](https://go.cloudbees.com/docs/cloudbees-documentation/cookbook/resources/ch01/master-slave.png)



Notes from this link:
https://go.cloudbees.com/docs/cloudbees-documentation/cookbook/book.html

