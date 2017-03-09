### 1. Introduction

Current OpenQueue implementation can be used with any Linux-based Network Operating System (NOS). Even though it has been developed and tested on Ubuntu 15.04, it should work on any Debian Linux flavor without any problem. Furthermore its architecture based on kernel modules guarantees high flexibility and ease of development and deployment. This in fact is the key feature that enables hot deployment of OpenQueue policies into the runtime environment.

The OpenQueue runtime environment consists of a core kernel module, which is a new Linux Queuing Discipline (qdisc) and a bunch of policy modules that are generated using our language toolkit. The core module needs to be installed first and policy modules can be installed/uninstalled independent from other modules. This enables updating policy modules as required without disrupting the runtime.

Each policy module includes 5 different functions to provide different types of runtime actions required in OpenQueue. These include,

1. Congestion condition - Check if a given queue is congested
2. Congestion action - What action to perform (drop packet, drop tail, drop head, etc) if a queue is congested
3. Admission priority - What is the admission priority of an incoming packet
4. Processing priority - What is the processing priority of an incoming packet
5. Queue select - What queue to be used to enqueue an incoming packet
6. Scheduling priory - What is the best queue to pick a packet from at egress

In addition to that it includes another special function that registers these functions with the core modules when its installed. The idea is to let the core module maintain a registry of policy modules that it can use at runtime. When OpenQueue qdisc is attached to a network interface, policy name is provided as a parameter (Section 6) so that it knows which policy module to use with that particular interface. Furthermore, the OpenQueue qdisc is architected in such a way that it can maintain different private data segments for each interface so that it can be attached independently to multiple interfaces on a multi-homed network router. 

### 2. Language Toolkit

The OpenQueue language toolkit includes a complete set of tools to support "OpenQueue-to-Linux kernel module" code generation that has the phases depicted in the following figure.

![Code Generation](https://github.com/danushkam/openqueueieeetrans/blob/master/images/code_gen.png)

Here the preprocessor makes sure a given language file is compliant with OpenQueue syntax and semantics. Heres a sample language file that defines two queues, their attributes, and a port that encapsulates the queues.

![Sample Policy](https://github.com/danushkam/openqueueieeetrans/blob/master/images/policy.png)

### 3. Directory Structure

### 4. How to Build

### 5. How to Install Modules

### 6. Attaching OpenQueue to an Interface