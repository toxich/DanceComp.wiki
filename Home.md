Welcome to the DanceComp wiki!

# Prerequisites
1. Main SDK: [JDK 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
1. Build system: [Gradle](https://gradle.org/)
1. VCS: [Git](http://git-scm.com/) or [Subversion](https://subversion.apache.org)

# VCS Setup
You can try to use [Github For Windows](https://windows.github.com/). Otherwise it is required to setup Git or Subversion client.

## Git
1. [Generate SSH keys](https://help.github.com/articles/generating-ssh-keys/). Otherwise it will be required to specify password on each push.
1. Install [Git client], [setup SSH keys, and Git profile (user name)](http://guides.beanstalkapp.com/version-control/git-on-windows.html).

## Subversion
1. Install [Subversion client](https://subversion.apache.org)
1. Learn [how to use Subversion with Github](https://help.github.com/articles/support-for-subversion-clients/)

# Checkout sources
I do recommend to use Git instead of Subversion. So all instructions are for Git only.
SSH: `git clone git@github.com:toxich/DanceComp.git`
No SSH: `git clone https://github.com/toxich/DanceComp.git`

# Building
```
> cd DanceComp/application
> gradle run
```
Output should look like:
```
D:\work\DanceComp\dancecomp\application>gradle run
:main:compileJava
:main:processResources UP-TO-DATE
:main:classes
:main:jar
:application:compileJava
:application:processResources UP-TO-DATE
:application:classes
:application:run
Hallo Team!!!

BUILD SUCCESSFUL

Total time: 24.257 secs
```
Note "Hallo Team!!!" line. It's the reason. It is produced by the program. Yeah...

# Recommended workflow
1. Create ticket in issue tracker for your task
1. Create separate branch with the ticket number in name and do the work in this branch
1. Prefix commits with ticket id, for example:
   ```
   git commit -m "#1: buildable project draft"
   ```