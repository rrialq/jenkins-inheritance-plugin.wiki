# Testing progress
I will write here a little about the testing I am doing.
I am testing the modifications in master with a copy of my jenkins, that contains about 200 jobs.

# What I have tested
## Installing the plugin
I've just installed the plugin and all is working: no problems, the configurations of the jobs are OK.

## Show references
The Show References menu is working

# What is needed to test

Test             | Notes      | Passed
-----------------|------------|:------:
**Installing the plugin** | No problems, the configuration of the jobs is OK | YES
**Selecting template in any folder** | Is working fine. It detects cyclic dependencies | YES
**Inheritable parameters** | Detected, we can select them, change its values | YES
**Jobs that contribute settings to this job** | It shows the projects that contributes to this and projects that use settings from this project | YES
**Build**                 ||NOT TESTED YET
**Build with parameters** ||NOT TESTED YET
**Rebuild Last**          ||NOT TESTED YET
