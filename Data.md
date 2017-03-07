Brainstorming for Data subsystem goes here


#Software System Attributes Relevant to Data

##Reliability
When transferring data from point A to point B, it is crucial that the integrity of every piece of information be maintained and accounted for.  One piece of misinformation could very well mean the difference between the locations of two different class rooms or even completely different buildings.  One of the applications features is to ensure the fastest route, which relies heavily on making the right decisions based on the data it receives, therefore if the information is not accurate or even correct, the user could end up late to their desired destination.  


##Robustness
All functionality of NavUP must work correctly even under exceptional conditions; The most important being correctness when there is no Wi-Fi connection, extremely slow Internet connectivity or low availability of resources on either the host system for each access channel or the server.

The data module should provide means of communication even when the server is under strain in order to be robust. This may be done in terms of a pipeline system where messages are queued and receipt of them are acknowledged, along with the error detection and correction discussed under Reliability.


##Efficiency
Sending data between remote locations relies heavily on the network traffic and its capabilities/limitations.  Thus the idea would be to put the least amount of stress and congestion on that network and only make strategic requests from client to server.  The idea would be to make relatively frequent requests to small yet crucial information, and much less frequent requests to information that is less likely to change within a small period of time.  


##Portability
Seeing as how the system will be deployed with a web base as a back-end API, the hardware choices are not limited to a specific set of components, so long as they meet the minimum or preferably recommended requirements to be able to handle the estimated network traffic to keep the system performing at optimal levels.  

The software on the other hand will be limited to being web specific, i.e. being able to use or integrate with applications like AJAX, Node etc.  


##Cohesion
The NavUP system can be designed with the high cohesion principle in mind.  The system as a whole should be formulated in to a hierarchical tree-structure, comprising of subsystems, or modules.  The modules should be able to either function independently, or be able to call on one or more modules in the hierarchy to perform a given task.  Thus adding or removing modules should not break the system so much as increase or reduce  its functionality as a whole.  

The Data module comprises mainly out of a client and a server subsystem.  The server for example would be able to make use of a Database Management System, for handling records relevant to the NavUP system, such as location information, events etc.  Furthermore, both the Client and Server would need to have some form of communication method, which could also be in the form of a subsystem or module.  

One of the more beneficial advantages of modularity is the fact that a module/subsystem can be focused on to either make improvements or even completely swap it out for another more efficient subsystem to improve overall performance.  


## Coupling
The subsystems should have minimal impact on and dependency on the other subsystems of the system. The system as a whole applies the low coupling principle. Subsystems should be abstracted and implementation changes should only affect the subsystem that was modified. This abstraction layer will provide an interface between all the subsystems that prevents interference and augments communication between them.
	
The data module will be represented as a module with requests and responses that are used both by access channels and the server. This allows for other subsystems to easily use it without having to worry about implementation specific details and the implementation can be changed to use a different technology or update the application programming interface (API).