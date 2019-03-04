# **Post-initialization script**

You can create a Groovy script file `$JENKINS_HOME/init.groovy`, or any .groovy file in the directory `$JENKINS_HOME/init.groovy.d/`, to run some additional things right after Jenkins starts up. This script can access classes in Jenkins and all the plugins. So for example, you can write something like:

`import jenkins.model.Jenkins;`

`// start in the state that doesn't do any build.`
`Jenkins.instance.doQuietDown();`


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