# **Post-initialization script**

You can create a Groovy script file `$JENKINS_HOME/init.groovy`, or any .groovy file in the directory `$JENKINS_HOME/init.groovy.d/`, to run some additional things right after Jenkins starts up. This script can access classes in Jenkins and all the plugins. So for example, you can write something like:

import jenkins.model.Jenkins;
// start in the state that doesn't do any build.
Jenkins.instance.doQuietDown();



Output is logged to the Jenkins log file. For Debian based users, this is `/var/log/jenkins/jenkins.log`


# **Parallelism and Distributed Builds with Jenkins**
https://www.cloudbees.com/blog/parallelism-and-distributed-builds-jenkins
// TODO


**# Features controlled by system properties**
// TODO
https://wiki.jenkins.io/display/JENKINS/Features+controlled+by+system+properties

# **Distributed builds**
//TODO
https://wiki.jenkins.io/display/JENKINS/Distributed+builds
### **Have master launch agent via ssh**
Jenkins has a built-in SSH client implementation that it can use to talk to remote sshd and start an agent. This is the most convenient and preferred method for Unix agents, which normally has sshd out-of-the-box. Click Manage Jenkins, then Manage Nodes, then click "New Node." In this set up, you'll supply the connection information (the agent host name, user name, and ssh credential). Note that the agent will need the master's public ssh key copied to ~/.ssh/authorized_keys. (This is a decent howto if you need ssh help). Jenkins will do the rest of the work by itself, including copying the binary needed for an agent, and starting/stopping agents. If your project has external dependencies (like a special ~/.m2/settings.xml, or a special version of java), you'll need to set that up yourself, though.  The Slave Setup Plugin may be of help.

This is the most convenient set up on Unix. However, if you are on Windows and you don't have ssh commands with cygwin for example, you can use a tool like PuTTY and PuTTYgen to generate your private and public pair of keys.

For connecting to Windows agents through cygwin sshd, see SSH agents and Cygwin for more details.