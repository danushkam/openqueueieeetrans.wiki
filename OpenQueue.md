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

The _import_ statement defines external routines implemented in C. You can have as many import statement as you need and these routines correspond to the 5 types of function mentioned in section 1. The preprocessor validates signatures of these routines to check if they are compliant with the current Linux kernel based implementation. Users can write their own routines as long as they are valid. OpenQueue code generation process terminates giving enough details about the errors if these sanity checks fail.

Its required to specify its maximum length when a queue is defined. In addition to length a queue has 4 other attributes, the function labels for congestion condition, congestion action, admission priority, and processing priority. These function labels should match the names of the imported routines. A function can have zero or more parameters (e.g. both _cong_act(0.85)_ and _cong_act_ are valid) and the user is required to provide only those that make sense at the time of writing the OpenQueue language file. For instance the actual C routine for _cong_act_ has the following signature even though the user does not have to worry about lower level parameters.

`int cong_act(struct oq_queue* queue, struct sk_buff* skb, int argc, ...);`

In addition to imported routines the current implementation also supports a limited set of _inline_ statements to improve the expressivity and usability of the language. It currently supports simple logical expressions involving numeric values and Queue and Packet attributes. For instance you could write logical expressions involving attributes of a queue such as max length, current length, drop count, etc or attributes of a packet such as length, TOS value, TTL, protocol, etc. You can see further details in [InlineStatement.java](https://github.com/danushkam/openqueueieeetrans/blob/master/src/InlineStatement.java).

Finally it defines the port. This requires the queues that need to be included in the port plus two functions, one that defines how to pick a queue for an incoming packet and the other that defines scheduling priority. It is important to note that a policy file can have one and only one port defined in it.

### 3. Directory Structure

![Dir](https://github.com/danushkam/openqueueieeetrans/blob/master/images/dir.png)

There are five top level directories, _include, policy, qdisc, routine, and src_ where the generated policy modules reside inside _policy_. Each module gets its own directory and a Makefile. Language parser, preprocessor, etc reside in _src_. External C routines go inside _routine_. OpenQueue policy files are located in the root directory along with _generate.sh_ that takes care of building code generation binaries and kernel module for each policy file.

### 4. How to Build

* Install Linux kernel headers (for Debian). This needs to be done only once.

`# apt-get install build-essential linux-headers-$(uname -r)`

* Generate modules

`# sh generate.sh`

`INFO| Generating policy module oqp_my_port (myPort) ...`

`INFO| Created policy directory "policy/oqp_my_port"`

* Build kernel modules. The OpenQueue qdisc module is found inside _qdisc_ directory and each policy module is found inside its designated directory inside _policy_ directory.

`# make`

* In addition to that you can find in the root directory, an extended version of _iproute2_ (parent of Linux TC) that supports OpenQueue. Just go inside this directory and try the following command to build and install it.

`# ./configure && make && sudo make install` 

### 5. How to Install Modules

* Install OpenQueue qdisc

`# sudo insmod qdisc/sch_openqueue.ko`

* You should be able to list it if it is installed correctly

`# lsmod | grep openqueue`

`# sch_openqueue          16384  0`

* Install your policy modules. You may have as many of them as you wish.

`# sudo insmod policy/oqp_my_port/oqp_my_port.ko`

* Check if its installed correctly. If installed correctly you can also see that it is linked with the qdisc module because it has to register itself with it.

`# lsmod | grep my_port`

`oqp_my_port            16384  0`

`sch_openqueue          16384  1 oqp_my_port`

### 6. Attaching OpenQueue to an Interface

* Use the following command to attach _openqueue_ qdisc to interface _eth0_ with policy _myPort_, which is the same policy we have in this document.

`# sudo tc qdisc add dev eth0 root openqueue policy myPort` 

* If you check status of eth0 using the following command you will see something similar what is listed below.

`# tc qdisc show dev eth0`

`qdisc openqueue 8001: root refcnt 2`

`Port: myPort`

`Queue: q1, Max: 128, Curr: 0, Dropped: 0, Total: 3865`

`Queue: q2, Max: 1024, Curr: 0, Dropped: 0, Total: 0`

As you can see the port _myPort_ has two queues as per the configuration (size 128 and 1024) and each queue has a name, max length, drop count, and a total number of packets that have gone through it since it was attached to the interface.