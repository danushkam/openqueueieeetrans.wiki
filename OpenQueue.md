### 1. Introduction

Current OpenQueue implementation can be used with any Linux-based Network Operating System (NOS). Even though it has been developed and tested on Ubuntu 15.04, it should work on any Debian Linux flavor without any problem. Furthermore its architecture based on kernel modules guarantees high flexibility and ease of development and deployment. This in fact is the key feature that enables hot deployment of OpenQueue policies into the runtime environment.

The OpenQueue runtime environment consists of a core kernel module and a bunch of policy modules that are generated using our language toolkit. The core module needs to be installed first but policy modules can be installed/uninstalled independent from other modules. This enables updating policy modules as required without disrupting the runtime.

### 2. Language Toolkit

### 3. Directory Structure

### 4. How to Build

### 5. How to Install Modules

### 6. Attaching OpenQueue to an Interface