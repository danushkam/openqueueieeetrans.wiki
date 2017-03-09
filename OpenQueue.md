### 1. Introduction

Current OpenQueue implementation can be used with any Linux-based Network Operating System (NOS). Even though it has been developed and tested on Ubuntu 15.04, it should work on any Debian Linux flavor without any problem. Furthermore its architecture based on kernel modules guarantees high flexibility and ease of development and deployment. This in fact is the key feature that enables hot deployment of OpenQueue policies into the runtime environment.

The OpenQueue runtime environment consists of a core kernel module and a bunch of policy modules that are generated using our language toolkit. The core module needs to be installed first and policy modules can be installed/uninstalled independent from other modules. This enables updating policy modules as required without disrupting the runtime.

Each policy module includes 5 different functions to provide different types of runtime actions required in OpenQueue. These include,
1. **Congestion condition** - Check if a given queue is congested

2. Congestion action - What action to perform (drop packet, drop tail, drop head, etc) if a queue is congested
3. Admission priority - What is the admission priority of an incoming packet
4. Processing priority - What is the processing priority of an incoming packet
5. Queue select - What queue to be used to enqueue an incoming packet
6. Scheduling priory - What is the best queue to pick a packet from when it is required to send a packet out

### 2. Language Toolkit

### 3. Directory Structure

### 4. How to Build

### 5. How to Install Modules

### 6. Attaching OpenQueue to an Interface