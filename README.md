# cicd-poc


## Notes:
![alt text](image-2.png)

- Use cache:maven in every job that requires Maven
Start of a run:  GitHub cache → runner’s ~/.m2/repository/
End of a run:    runner’s ~/.m2/repository/ → GitHub cache

- mvn dependency resolve use it for security scan to limit api rate calls to central repositories on the internet.


## Context

Today I am building a CICD for Java Maven.

It will contain a CI workflow which is divided into several Jobs
and each Job contain several steps:

- Choosing 24.04 ubuntu OS Linux on a runner

Job 1: Compile the code
1. Cloning the code into runner directory
2. Setup JDK 17 environment + enabling cache for faster workflow


- it is a security scanner detecting exposed secrets, misconfigurations, vulnerabilities.

- types of security scanners:
1. Opengrep: security flaws in code; SQL query unsafe user input; could someone manipulate this search input to access our db ?
2. Fortify: code analysis, audit reporting; unsafe input fows from app into db query; security team needs to review findings and track fixes.
3. Black Duck: scans libraries the app uses and license compliance; is maven library weak and are we allowed to distribute it ?
4. Trivy; is our configuration insecure ? more for infrastructure configurations

Opengrep and Fortify both looks for security flaws in code without runnung the application.
Opengrep is open source, good for custimizable checks.
Fortify is a commercial enterprise analysis , auditung and reporting.

Workflow: 
1. PR checks:
- Opengrep or Fortify for code check
- BlackDuck for dependencies weaknesses
- Trivy: checks infra-configs and container OS packages.

2. Build Docker image: Trivy scans the actual image



Job 2: Security scans
1. clone code
2. Install and run Trivy
3. Install and run Gitleaks


To set up a custom private runner:
1. create an EC2 on 
2. sudo apt update

Go to Github actions --> runner --> self hosted runner, follow the steps below:
![alt text](image.png)

3. sudo apt install maven


Job 3: test
1. clone code
2. setup JDK
3. mvn test


Job 4: sonarqube
1. create Vm
2. sudo apt update
3. sudo apt install docker.io + sudo apt install unzip
4. sudo usermod -aG docker $USER
5. newgrp docker
6. docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
7. access the sonarqube webapp and create a token and save it in github actions secrets
8. add sonar-project.properties; it give sonar settings for analyzing your propject
- sonar.projectKey identifies the project in Sonar.
- sonar.projectName is the name displayed there.
- sonar.java.binaries tells Sonar where to find compiled Java .class files.


9. add job name: build_project_and_sonar_scan
10. add runner + needs + checkout step + set up jdk 17 step + build package step
11. add sonarqube scan 
12. add sonarqube quality gate check

