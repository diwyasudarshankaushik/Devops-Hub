# Jenkins

### Table of Content
1. [Traditional Build and Release Process](#traditional-build-and-release-process)

2. [Introduction to Jenkins](#introduction-to-jenkins)
   - [What is Jenkins?](#what-is-jenkins)
   - [What is CI/CD?](#what-is-cicd)
   - [History of Jenkins](#history-of-jenkins)
   - [Features of Jenkins](#features-of-jenkins)
   - [Alternative Tools for Jenkins](#alternative-tools-for-jenkins)

3. [Installation and Setup of Jenkins & Jenkins Dashboard](#installation-and-setup-of-jenkins--jenkins-dashboard)

4. [Jobs and Their Types](#jobs-and-their-types)
   - [What are Jobs and Their Types?](#what-are-jobs-and-their-types)
   - [Freestyle Job](#freestyle-job)
   - [Maven Project](#maven-project)
   - [Pipeline Jobs and Their Types](#pipeline-jobs-and-their-types)

5. [Implementation of Role-Based Authorization](#implementation-of-role-based-authorization)

6. [Build Triggers](#build-triggers)
   - [Build Periodically](#build-periodically)
   - [Poll SCM](#poll-scm)
   - [Build After Other Projects Are Built](#build-after-other-projects-are-built)
   - [GitHub Hook Trigger for Git SCM Polling](#github-hook-trigger-for-git-scm-polling)

7. [CI/CD Implementation](#cicd-implementation)
   - [Creating a CI/CD Pipeline by Integrating Git, Maven, Nexus, SonarQube, and Tomcat](#creating-a-cicd-pipeline-by-integrating-git-maven-nexus-sonarqube-and-tomcat)

8. [Jenkinsfile](#jenkinsfile)
   - [What is Jenkinsfile?](#what-is-jenkinsfile)
   - [Creation of Jenkinsfile](#creation-of-jenkinsfile)

9. [Master Slave Architecture](#master-slave-architecture)
   - [What is Master Slave Architecture?](#what-is-master-slave-architecture)
   - [Creation and Setup of Master Slave Architecture](#creation-and-setup-of-master-slave-architecture)

## Traditional build and release process


### Drawbacks
1. It involves manual work
2. It involves manual error
3. It is time consuming
4. It is less efficient
5. Speed of software delivery will very less

## Introduction to Jenkins

### What is Jenkins 

It is free and open source CI/CD tool which automates the process of
building, testing and deploying the software into production server

1. Continuous Integration (CI)
    - Continuously collecting the source code from Github and generating the build.This process is called as continuous integration.
    - This can be automated process

2. Continuous Delivery (CD)
    - Preparing the build (testing) ready to be install/deploy in production server or client server
    - This can't be fully automated

3. Continuous Deployment (CD)
    - Continuously installing the build into production server or client server
    - This process can be fully automated

### History of Jenkins

- 2004 - Kohsuke Kawaguchi he created a project called as "Hudson" to automate the
process of building and testing the software
He was working in sun microsystem

- 2010 - Oracle acquired sun microsystem so that it created conflict between hudson and
oracle

- 2011 - Hudson project was renamed as "Jenkins"

### Features of Jenkins

1. It is free and open source
2. It supports extensible plugins
3. It supports pipeline as a code
4. It is user friendly
5. It is scalable because it support master slave architecture
6. It supports authentication (password and username) and authorization (permission)
7. It can with third party application

### Alternative tools

1. Github actions
2. Gitlab CI/CD
3. Teamcity
4. Bamboo
5. Travis CI
6. Circle CI

## Installation and Setup of Jenkins & Jenkins Dashboard

### How to setup Jenkins in Linux environment ?
1. Launch one EC2 instance by selecting ubuntu as OS and "t2.medium"
as an instance type
2. Allow HTTP and add port 8080 to the security group in network settings
3. Click on launch instance and later connect the instance
4. Create one script file and add the following commands in the script

**Commands to install java and maven**
```
sudo apt update
sudo apt install openjdk-21-jdk -y
sudo apt install maven -y
``` 
**Steps to install jenkins**

- Go to webpage and search "install jenkins in linux"
- Go to debian/ubuntu and copy the seript which has "long term support release"
- Paste it in EC2 instance and enable and start the jenkins

```
sudo systemctl enable jenkins
sudo systemetl start jenkins
sudo systemctl status jenkins 
``` 
5. Give the permission for execute the scripting and execute the script
6. Once after all the commands got executed and after verifying jenkins status is active,
copy the public IP of the instance and paste it in the browser with port 8080`URL:http://<public-IP-jenkins-instance>:8080`

6. Make sure jenkins console is visible with administrative password
7. To get administrative password copy the path and paste it in instance with cat command
`sudo cat <path-of-administrative-password>`

8. Finish the setup of jenkins and make sure jenkins dashboard is visible

## Jobs and Their Types

### What are Jobs and Their Types?

A job is a specific task which is performed in Jenkins and through
jobs we can build , test and deploy the projects

**Types of jobs**
1. Freestyle job
2. Maven
3. Pipeline

### 1. Freestyle job
It is a type of job where it doesn't required any additional installation
of tools where as in freestyle project all the tools are pre installed
while performing the job just we need to do manual configurations for
setting up the job

Steps to perform java project in freestyle
1. Login for jenkins and click on new item
2. Give the job name and seleet job type as "freestyle"
3. Give the description as it is optional
4. Under source code management click on GIT
5. Paste the repository link of java projeet from the Github
6. Under build step select "execute windows batch command"
7. Give the commands to compile and run the java project

```
To compile: javac <filename>.java
To execute: java <filename>.java
```

8. Click on apply and save
9. Click on build now

### Maven Project
**Install maven integration plugin** 
1. Login for jenkins
2. In jenkins dashboard click on manage jenkins
3. Click on plugins and go to available plugins and install a plugin called as
"maven integration"
4. Verify that plugin is installed or not in installed plugins

**Configure maven path in the tools**
1. In jenkins dashboard go for manage jenkins
2. Click on tools
3. Go to maven and click on add maven
4. Give the name for maven and add the installation path of maven
which you installed in windows
5. Click on apply save

**Create a job using maven project**
1. In jenkins dashboard click on new item
2. Give the job name and select maven project
3. Click on next and give the job discription
4. In SCM select GIT and add the github repo path
5. In goals and option specify the goal ( for ex: clean package site)
6. Click on apply and save
7. Click on build now
### Pipeline Jobs and Their Types
