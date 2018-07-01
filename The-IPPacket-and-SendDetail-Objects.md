# The **IPPacket** object

This is the object that Graham as provided for us. You can think of it as our protocol between us at the other students (nodes). Within the **IPPacket** is the message that is applicable to the request we receive. All of our messages will contain one of these, and each method needs to create one.

# How to pass data between the case methods (DoPing(), DoExchange(), Ping(), etc.) and **Router.java** for sending.

**Make sure you download the SendDetail.java [from here](https://github.com/Jakeobie/csc350-iprouter/blob/master/SendDetail.java) and add it to your project files.**

## TL;DR (Quick Explanation)

* When creating your method, include the following arguments as you may need them for your method:

```java
public static void METHODNAME(InetAddress sourceAddress, int sourcePort, IPPacket incomingIPPacket) returns SendDetail {
    //CODE GOES HERE
    }
```
* The method needs to create an **IPPacket** object, as well as create variables for the destination IP address and port (we can worry about getting the port later, just use a placeholder for now) for the destination.
* The method will need to create a SendDetail() object. This is passed back to **Router.java** for sending.
```java
SendDetail sendDetail = new SendDetail(destinationAddress, destinationPort, outgoingIPPacket);
```
* Once the object is created, the method needs to return it with.
```java
return sendDetail;
``` 
(or whatever you called the SendDetail variable)

That's it!

## Full Explanation

Within **Router.java**, we will have a "switch case", which is the part of the code that reads the type of message we receive and then determines which function we need to perform (such as DoPing(), DoExchange(), etc). Once a switch case is determined, the function is then "called".

In order for your function to do what it needs to, it needs to receive three things from the main **Router.java** class: 

* **sourceAddress** - The IP address we received it from, in case we need to reply.
* **sourcePort** - Needed along with the address to properly reply.
* **incomingIPPacket** - This is the **IPPacket** object we received.

The code will look like this:

```java
switch (messageType) {
    case 0:
        DoPing(sourceAddress, sourcePort, incomingIPPacket);
        break;
```

Notice that when DoPing() is called, we are providing it with the three required arguments. This means that when each method is created, we need to include these arguments in it's creation. Using the example above:

```java
public static void METHODNAME(InetAddress sourceAddress, int sourcePort, IPPacket incomingIPPacket) returns SendDetail {
    //CODE GOES HERE
    }
```

The method will use this data to perform it's tasks. When it is ready, it creates the new **IPPacket** and needs to return this to **Router.java** so that it can be sent. Refer to the **IPPacket.java** class provided by Graha, for the required data. I also needs to provide the destination address and port. For now, don't worry about the port; just use a null value.

In order to return these values, we are using an object called **SendDetail**, which, when created, contains three values:
* **destinationAddress** - The IP address to which we are sending the IP Packet.
* **destinationPort** - The port required with the address.
* **outgoingIPPacket** - The **IPPacket** created in the method being sent to the destination.

This is one of the last lines of code you will have in your method. To create the object, follow this example: **KEEP IN MIND, YOU WILL NEED TO REPLACE THE PLACEHOLDER VARIABLES WITH YOUR OWN VARIABLES**

```java
SendDetail sendDetail = new SendDetail(destinationAddress, destinationPort, outgoingIPPacket);
```

At the end of your method, the last line of code should be 
```java
return sendDetail;
```  
(or whatever you named that variable). This will return the new **SendDetail** object to **Router.java** so that it can send it!


