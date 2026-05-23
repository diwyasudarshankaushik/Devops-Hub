# MAVEN

Flow of maven

1. [Traditional approach before build process](#traditional-approach-before-build-process)
2. [What is build and build tool ?]()
3. [Alternative build tools]()

Introduction to maven
1. [What is maven ?](#what-is-maven-)
2. [History of maven]()
3. [Features of maven]()
4. [Maven repositories]()
5. [Phases of maven life cycle]()

Hands On

1. [Executing war file and jar file]()
2. [Generating package for spring petclinic project]()
3. [Demonstrating sonarqube and analyzing
static code]()
4. [Demonstrating jacoco and generating unit test
reports]()
5. [Demonstrating nexus and deploying build artifacts
into nexus]()
6. [Demonstrating tomcat and deploying war file
into tomcat]()


## Flow of maven

### Traditional approach before build process

![Traditional approach before build process](./image.png)

#### Drawbacks

1. It involves manual work
2. Due to manual work it consumes more time
3. There is lack of efficiency
4. Software delivery will be slow

To overcome this we are going for build tool

### What is build and build tool ?

**Build:** It is a process of converting source code into executable file

**Build tool:** It is a tool which converts source code into executable* file

### Alternative build tools

***ANT***, ***Gradle***, ***Maven***, ***Make***, ***Cmake***, ***Pybuilder***,  ***npm***

## Introduction to maven

### What is maven ?
It is a build automation tool which is used for generating the builds.Maven supports the likes of programming languages like Java, kotlin and many other programming languages

### History of maven
Maven was introduced in the year 2002 by the founder "Jason Van Zyl" which is used generate test and deploy the build

### Features of maven
1. It is free and open source
2. It is good at dependency management
    - all the dependencies will automatically download from the
official site when you install maven
3. It is a build automation tool
4. It has pom.xml file

    ***pom.xml (project object model)***
    - It is a important file in maven which is used to store project information
    - Without this pom.xml file maven project will not be initialized
    - This pom.xml file will be auto generated

5. It has different types of repositories like central, local and
remote repositories
6. It has built in life cycle such as default, clean and site life cycles
7. It supports plugin ecosystem

    ***Plugin*** - It is additional functionality for existing software which enriches better
software performance
8. It is easy to use

### Maven Repositories
There are 3 types of maven repositories


1. ***Central repository:***
It is the official website of maven where we can get all dependencies, plugins
and also we can download any dependencies or plugins whenever we required

2. ***Local repository (.m2):***
It is repository which will be stored in our local system when we download maven from
official website
In this local repository all the dependencies, plugins will be available in local system
The build which will be generated we can install in our local system and that build will
be available in .m2 repository

3. ***Remote repository:***
This is a custom repository where we will store/deploy the build into the server
This server is called as "**nexus**" (store build artifacts)

### Maven Lifecycles
It has 3 life cycles

1. **Default life cycle**

    In this life cycle it handles project development and deployments

    ![Phases of default life cycle](./mavendefaultlifecycle%20.png)

    1. ***validate :*** In this phase maven project will get validated with the basic information such as name, version of the project

        Command:`mvn validate`

    2. ***compile:*** In this phase maven will check the syntax of source code where it will convert high level language into machine level language
        
        Command:`mvn compile`

    3. ***test:*** In this phase maven will test the source code. This type of testing is called as **"unit testing"** or **"white box testing"**.
        Generally this unit testing is done by **"developers"** where they will check the **source code line by line**

        Command: `mvn test`

    4. ***package:*** In this phase maven will convert source code into executable file such as .jar, .war, .exe

        Command: `mvn package`

    5. ***verify:*** In this phase maven will verify whether build is successful or not
        
        Command: `mvn verify`

    6. install: In this phase maven will install the build into our local system (.m2)
        
        Command: `mvn install`

    7. deploy: In this phase maven will deploy the build into remote repository

        Command: `mvn deploy  `     
    
2. **Site life eyele**

    - In this life cycle it handles projeet documentation
    - It will list all the dependencies, plugins, versions of the projeet in the documentation

    Phases of site life cycle
    1. ***site:*** It will handle project documentation

        Command: `mvn site`

3. **Clean life cyele**
    
    - In this life cycle it handles projeet cleaning. 
    - It will elean all the previous builds to keep the projeet structure clean and healthy

    Command: `mvn clean`


## Hands ON

### How to generate a sample .jar file?

1. Create one folder
2. Open the VS code through folder path
3. Open the terminal in VS code and generate maven project template

    Command: `mvn archetype:generate`

4. Choose the default template number
5. Choose the default version of the template
6. Provide groupId, artifactId, project version

    GroupId - organization name\
    ArtifactId - project name\
    package - domain name

7. Verify the details by typing "Y"
8. Observe a folder got generated with the project name
what we have provided
9. Go inside pom.xml by typing cd command
10. Pass all the default life cycle, site life cycle, clean life cycle commands
11. Observe .jar file got generated or not