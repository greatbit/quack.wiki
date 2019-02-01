# QuAck
Quack is a test management system. It allows to store [testcases](https://github.com/azee/quack/wiki/Testcases), [testsuites](https://github.com/azee/quack/wiki/Testsuites), build and [execute test runs](https://github.com/azee/quack/wiki/Execution).

## Objectives
### Testcases
As soon as the project gets bigger the more testing should be performed prior to deployment.

In most cases it is important to execute all tests needed. Keeping all [testcases](https://github.com/azee/quack/wiki/Testcases) in a single service becomes essential.

### Testsuites
All [testcases](https://github.com/azee/quack/wiki/Testcases) are usually logically grouped in a tree - [testsuites](https://github.com/azee/quack/wiki/Testsuites). In all known test management services initial [testsuite](https://github.com/azee/quack/wiki/Testsuites) tree is immutable. This lack of flexibility may cause team performance issues, analysis and planning hardship.

**QuAck** allows to build and save trees of any types out of existing [testcases](https://github.com/azee/quack/wiki/Testcases). It changes the whole idea of [testsuites](https://github.com/azee/quack/wiki/Testsuites).

In terms of **QuAck** testsuite is just a pre-set of Filters and Groupings. This means that by loading a [testsuite](https://github.com/azee/quack/wiki/Testsuites) you are loading existing [testcases](https://github.com/azee/quack/wiki/Testcases), filtering them and building a [testsuite](https://github.com/azee/quack/wiki/Testsuites) tree in runtime.
This gives the flexibility to re-build [testsuite](https://github.com/azee/quack/wiki/Testsuites) trees as many times as you wish. 

### Execution
Any list or a tree of [testcases](https://github.com/azee/quack/wiki/Testcases) could be converted to a [test Launch](https://github.com/azee/quack/wiki/Execution). It represents selected [testcases](https://github.com/azee/quack/wiki/Testcases) and allow users to mark [testcases](https://github.com/azee/quack/wiki/Testcases) in current launch as Passed - Failed - Broken or Skipped. 

Users can execute [testcases](https://github.com/azee/quack/wiki/Testcases) in [Launch](https://github.com/azee/quack/wiki/Execution) in parallel without being afraid to interfere with each other. Thanks to the API test [Launches](https://github.com/azee/quack/wiki/Execution) could be marked as passed or failed from outside - from [external running systems](https://github.com/azee/quack/wiki/External-Test-Executions).

[Launches](https://github.com/azee/quack/wiki/Execution) could be analysed later on to determine bottlenecks, new testing strategies and measure effectiveness.

### Projects
Nearly any business has at least several separated [projects](https://github.com/azee/quack/wiki/Projects) with their own teams and life cycles. **QuAck** offers this kind of division. All [testcases](https://github.com/azee/quack/wiki/Testcases), [testlaunches](https://github.com/azee/quack/wiki/Execution), [testsuites](https://github.com/azee/quack/wiki/Testsuites), e.t.c. - they all belong to a single [project](https://github.com/azee/quack/wiki/Projects). 

All entities within a [project](https://github.com/azee/quack/wiki/Projects) live separately form others without intersections. Each [project](https://github.com/azee/quack/wiki/Projects) can have it's own configuration - including [permissions restrictions](https://github.com/azee/quack/wiki/Security-Model).  


## Plugins
All external integrations are implemented in a plugguble manner. Which means that you can use a variety of plugins suitable of even customized for your business. 
 
### Tracker Integration
Pluggable [tracker integration](https://github.com/azee/quack/wiki/Tracker-Integration) implementation allows to choose the Issue Tracking system you'd like to integrate with.

It could be Jira, Bugzilla or Github. It could be your own internal tracker - you just need to implement corresponding interfaces and configure the service to use your implementation.

### Authentication
[Authentication system](https://github.com/azee/quack/wiki/Authentication) is abstract. You can use existing authentication providers or implement your own. 

E.g. there could be a property or database-based authentication providers, login-though-jira providers, ldap-provider, login-from-your-own-system-providers. You just need to configure the service to use appropriate provider or implement a new one if needed.

### External Test Executions
[Executors](https://github.com/azee/quack/wiki/External-Test-Executions) abstraction allows to integrate with external executing systems. Selected [testcases](https://github.com/azee/quack/wiki/Testcases) could be requested to be executed outside. [Testlaunch](https://github.com/azee/quack/wiki/Execution) object will (or will not) be created so that external systems will be able to update it after execution.

E.g. it could be a jenkins plugin. It will send request to Jenkins to execute selected list of [testcases](https://github.com/azee/quack/wiki/Testcases). Jenkins will be able to update [testlaunch](https://github.com/azee/quack/wiki/External-Test-Executions) status later after execution.

## Security Model
Access to the project is granted to [groups of users](https://github.com/azee/quack/wiki/Security-Model). [Authentication](https://github.com/azee/quack/wiki/Authentication) provider returns the list of all groups and groups of specific users. It is up to an [Authentication](https://github.com/azee/quack/wiki/Authentication) provider developer what will be used as groups.

Administrator's credentials are set up in a config file. Administrator can create projects and grant permissions to them. 

## API
All service is based on [REST-api](https://github.com/azee/quack/wiki/API). Everything you can do in UI - you can do in [API](https://github.com/azee/quack/wiki/API). And sometimes even more.