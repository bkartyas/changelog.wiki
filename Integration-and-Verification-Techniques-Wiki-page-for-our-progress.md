* # CI and static verification
    ## 1. CI set up (Travis)
    We have integrated Travis to the project. Travis is a continuous integration service that is used to build and test software project hosted at GitHub.
    Travis is integrated to the project to check the software on every change in the repository. Travis setting up a linux based docker on every commit, and also installs all of our dependencies and build the software. In addition it can also run our tests. We integrated sonarQube, python tests, and karma into it, so we also can run static code analysis, and unit tests. It is very useful, because you see, if you commited something that breaks any of the testcases, or containes a possible bug, or even vulnerability.

    ## 2. Static Analysis

    With sonarQube we can check whether there are any smells, bugs or something like this in the codebase, and we do not even have to run any of our code to this. We run sonar only on master branch by default, it can be differed temporarily while developing. You can check the results on: https://sonarqube.com/dashboard/index/sonarscanner.bkartyas:changelog .

* # Testing
