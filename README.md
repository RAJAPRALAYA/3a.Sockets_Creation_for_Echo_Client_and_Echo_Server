# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
# Server
```

import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server is waiting for client connection...")

c, addr = s.accept()
print("Client connected:", addr)

while True:
    ClientMessage = c.recv(1024).decode()

    if not ClientMessage:
        break

    print("Client:", ClientMessage)
    c.send(ClientMessage.encode())

c.close()
s.close()
print("Server closed")

```
# Client
```

import socket

s = socket.socket()
s.connect(('localhost', 8000))

print("Connected to server")

while True:
    msg = input("Client> ")

    if msg.lower() == 'exit':
        break

    s.send(msg.encode())

    print("Server>", s.recv(1024).decode())

s.close()

```
## OUPUT
# Server
<img width="1848" height="222" alt="image" src="https://github.com/user-attachments/assets/9574f861-711c-483f-9653-2a817ecfe0b8" />

# Client
<img width="1453" height="238" alt="image" src="https://github.com/user-attachments/assets/98fb5c45-874d-4025-933d-c7df63ec630d" />

## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
