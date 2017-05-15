There are **3 types** of processes running at the same time.

**Clients**- Send an initial instruction to the gateway, use the return value to connect to the server, and from then on send a series of instructions to that server.

**Servers**- Send an initial message to the gateway, to inform that they are up and running. Wait for 1 client to connect, then receiving the instructions of the client. If more clients connect, new threads will be created. 
Each of the servers contains a list of images, which is synchronized through the gateway.

**Gateway**- Receives the initial message from the clients and the servers. Contains a list of servers, distributing the clients through a round-robin strategy, following the order of the list. If there is only 1 server available, all the clients will access that 1 server. 
The gateway also receives instructions sent by the server, replicating them to all the other servers. Only then the servers do the operation that the client asked.