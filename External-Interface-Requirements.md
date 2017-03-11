#External interface Requirements

##1) User Interface

NavUp's user interface is clear, simple to understand, concise, familiar, responsive, attractive and easy to use. It is designed to the standard guides specified by googles materiel design on mobile devices. This ensures that the user has a stress free experience when interacting with it. The application is effective, efficient resulting in a satisfied user.

* References to GUI standards or product family style guides that are to be followed.

* Standards for fonts, icons, button labels, images, color schemes, field tabbing sequences, commonly used controls, and the like.

* Screen layout or resolution constraints.

* Standard buttons, functions, or navigation links that will appear on every screen, such as a help button.

* Shortcut keys.

* Message display conventions.

* Layout standards to facilitate software localization.

* Accommodations for visually impaired users.

Document the user interface design details, such as specific dialog box layouts, in a separate user interface specification, not in the SRS. Including screen mock-ups in the SRS to communicate another view of the requirements is helpful, but make it clear that the mock-ups are not the committed screen designs. If the SRS is specifying an enhancement to an existing system, it sometimes makes sense to include screen displays exactly as they are to be implemented. The developers are already constrained by the current reality of the existing system, so it's possible to know up front just what the modified, and perhaps the new, screens should look like.  

##2) Hardware Interfaces


Describe the characteristics of each interface between the software and hardware components of the system. This description might include the supported device types, the data and control interactions between the software and the hardware, and the communication protocols to be used.  

##3) Software Interfaces
There are 3 client-side platforms we will be working with namely IOS, Android and web, which will all be comunicating through a common access point, i.e. the web server.  Although all 3 platforms will interact with a web based API, it is important to note that 2 of those platforms will be dealing with a native OS and will have to interact with it appropriately.  To be more specific, when dealing with Android OS, the more popular solution will be interfacing with a java virtual machine, whereas with IOS, we will be interacting with Swift, a popular developer language for most Apple based products.  

The Software on the server-side must be capable of gathering the appropriate information from the available clients for statistical purposes to generate for example the heat maps to indicate congestion on a given route.  Furthermore, the server-side software must effectively handle incoming requests and outgoing responses to prevent any and all bottlenecking to the best of its ability.  Client-side software should be able to generate meaningful information to the user it receives from the server to allow the user to make appropriate decisions.  


##4) Communications Interfaces
The software will interact primarily through a WIFI connection to send requests and recieve responses from the local server.  The most commonly used WIFI frequency is measured at 2.4 GHz, although a more recent upgrade has made use of the 5.0 GHz frequency bandwidth capable of transferring data at a much faster rate.  Thus if the hardware is capable of providing both speeds, the software should be compatable with both, and not cause a bottleneck for devices capable of the higher transfer rate, but also allow for slower connections to be possible.  

If a web based API is used as a back-end technology, communication will be easy when using a web server, and web-client.  However when working with native IOS and Android, libraries will need to be included to make comunication possible.  Thus for example making use of sockets to establish connection, and read/write buffer streams for sending and recieving data to and from the web server.  

