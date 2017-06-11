Welcome to the project_psis wiki!

The goal of the project was to create an image repository, which could be accessed and changed by multiple clients.
The processes present are: Clients, Servers and 1 Gateway.

# Main behavior:

The gateway is running since the beginning, waiting for the connection of the servers and the clients. 1 server needs to contact the gateway before a client can access the repository, if not, the client won't be able to connect to any server.

The server has a specific port, defined by his pid, and contacts the gateway, which keeps the active servers on a list. The connections between the clients and servers to the gateway is made through a socket stream, as is the connection between the clients and the respective server.

The client then can contact the gateway and receive a server address, which can then be used to connect to the assigned server. From then on, the client can send instructions to the server, based on a series of functions corresponding to the API, present in the file library.c and defined in library.h.
The repository of images is implemented through a list, present in all the servers to guarantee that no information is lost.

## Instruction Processing:

When the client sends the server an instruction, the server sends that instruction to the gateway, together with the own address and the client socket number. 
The gateway receives that message and sends it to all the servers, always by the same order to guarantee synchronization. 
The servers then receive the message from the gateway, call the function that executes it and, if the server executing is the server that sent the message in the first place, sends the expected answer to the client, identified by the client socket number.



gw: 
gcc -g gw.c gw_library.c list.c -o gw -lpthread

server: 
gcc -g server.c server_library.c list.c -o server -lpthread

client: 
gcc -g client.c library.c -o client