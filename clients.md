## Managing Clients
If the TBR needs to talk to a TAT that require client authentication, it must create a client with the client manager.  

To open the client manager, click ``Client Registrations`` from the ``Administration`` menu.

Click ``+`` to add a client.  Three things need to be provided:

* **Initial Access Token** (IAT) - This must be requested from the administrator of the TAT with which the TBR is trying to communicate.
* **Client Name** - This is any meaningful name to the administrator of this TBR.
* **API Protected Server URL** - This must match the base URL of the TAT with which the TBR is trying to communicate. 

When ``Add`` is clicked you can wait and verify that the client was created using the IAT, as the client manager will show you the status of the registration process shortly after it is added.

