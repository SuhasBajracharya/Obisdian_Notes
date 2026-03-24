![[Pasted image 20260306215417.png]]

### Continuous Integration (CI)

Continuous Integration (CI) is a software development practice that emphasizes frequently integrating code changes into a shared repository. The primary goal of CI is to detect and address integration issues early in the development cycle.

Github is a platform that enables CI.

### Continuous Delivery (CD)

Continuous Delivery (CD) extends the principles of CI to automate the deployment (delivery to customers) of applications to various environments, including production. CD ensures that software is always in a deploy-able state and can be released to production at any time.

## CI/CD Pipeline 

A pipeline is a series of different steps that must be performed to integrate and deliver a new version of an app. 

Engineers often use CI/CD providers to build and run a pipeline
Some examples are:
- [[Github Actions]]
- Jetbrains TeamCity 
- CircleCI
- Bitrise

Engineers write a CI/CD pipeline usually in a from of  a YAML configuration file which contains how exactly test should be run, how the app should be signed, and how to send a slack message when the build succeeds. 

![[Pasted image 20260320173546.png]]



#DevOps
