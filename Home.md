### About myself
I'm Vatsal Sisodiya, a graduate student of **Masters in Software Engineering** program at Concordia University.

Apart from college studies, I do competitive programming on LeetCode and online computer science courses (Coursera, Udacity) to improve myself as a software developer. I have 2+ years of professional work experience in C, IoT, NodeJS, and Python programming. Also, I am an active contributor to various open source projects.

I can work 20-30 hours per week or even more according to the requirements.

**Location**: Montreal, Canada (GMT - 4)

#### Contact Information
|Name|Link|
|:---|:---|
|Email| vatsal.encs@gmail.com|
|Github| https://github.com/vatsal-encs|
|Telegram| |

### Project overview
MQTT is a machine-to-machine (M2M)/"Internet of Things" connectivity protocol. It was designed as an extremely lightweight publish/subscribe messaging transport. It is useful for connections with remote locations where a small code footprint is required and/or network bandwidth is at a premium. The main goal is to create MQTT subscriber/publisher in syslog-ng, over the already present TCP/IP implementation.

### Deliverables of the project:
- The functioning MQTT source and/or destination
- Criterion test cases
- New feature documentation

### Why the project is interesting for me?
I like to do scripting tasks which can automate the things. I am fascinated with the design of syslog-ng.
I have used syslog-ng in my project called: Earth quake sensor. Basically, this product can sense the earthquake and then it can send the sensor measurements over Amazon Cloud. On Amazon EC2 cloud instance, I had configured syslog-ng to listen for alarm messages and log those messages in files.

### What are the knowledge areas required for the success of the project? 
- Working knowledge of MQTT publisher/subscriber
- How a publisher/subscriber model looks like in C (Paho library)
- Different aspects and difficulties of high-performance message transfer

### I am comfortable with
- MQTT protocol specifications: https://github.com/vatsal-encs/paho-client
- Python and C programming
- git (Contribution through Pull requests)

### I need to improve on
- Familiarity with TCP/IP and TLS
- Creating new source/destination in syslog-ng

## Project timeline
### May 4 - June 1: (Community Bonding Period)
- Increase familiarity with the mentor and the community
- Improve my knowledge of how to create a new source/destination module in syslog-ng

### June 1 - June 15:
- Locate files which are referenced in the configuration
(e.g. properties file in case of kafka destination)
- Make a new function in Debun script which can list those files
- Setup a testbench of various Unix systems such as Solaris, FreeBSD, Fedora, Oracle etc.

### June 16 - June 28:
- Develop tests using shunit2 framework for newly added functionality
- Test the code on different Unix systems (i.e. using testbench or configuring a virtual machine)
- Code review with the mentor

### June 29 - July 3:
- Submit Phase 1 evaluation
- Note down feedback from metro

### July 4 - July 15:
- Phase 1 Review and Changes
- Implement a function which can collect syslog-ng's internal logs with possibly 
higher log level (debug, info, notice, warm, err)

### July 16 - July 26:
- Develop test cases for newly added code in Debun
- Code review and changes
- Bug fixing

### July 27- July 31:
- Submit Phase 2 evaluation

### Aug 1 - Aug 17:
- Complete the remaining tasks
- Write documentation

### Aug 17 - Aug 23:
- Buffer Period
- Review both the code and the documentation

### Aug 24 - Aug 31:
- Make a new pull request on syslog-ng for all completed tasks of Debun project
- Fix code reviews of pull request
- Submit final evaluation

### Contributions to syslog-ng:
I am actively participating in gitter conversations. Also, I am directly contributing to the syslog-ng's issues. 

### Pull Requests (March 2020 - Present)
|No.|Description|Link
|:---|:---|:---|
|1|scl: add sumologic-http and sumologic-syslog | [#3194](https://github.com/syslog-ng/syslog-ng/pull/3194)
|2|rewrite: added conditional set-tag rule | [#3190](https://github.com/syslog-ng/syslog-ng/pull/3190)
