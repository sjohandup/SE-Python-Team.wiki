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

## Coupling
The subsystems should have minimal impact on and dependency on the other subsystems of the system. The system as a whole applies the low coupling principle. Subsystems should be abstracted and implementation changes should only affect the subsystem that was modified. This abstraction layer will provide an interface between all the subsystems that prevents interference and augments communication between them.
	
The data module will be represented as a module with requests and responses that are used both by access channels and the server. This allows for other subsystems to easily use it without having to worry about implementation specific details and the implementation can be changed to use a different technology or update the application programming interface (API).