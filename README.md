# 2a_Stop_and_Wait_Protocol
NAME:SAKTHIVEL B

REG NO:212225230240
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
CLIENT:
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    data = s.recv(1024).decode()

    if not data:
        break

    if data.lower() == "exit":
        print("Server disconnected")
        break

    print("Received data:", data)

    ack = "ACK: Data received"
    s.send(ack.encode())

s.close()
```
SERVER:
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server waiting for client...")
c, addr = s.accept()

while True:
    i = input("Enter a data: ")

    if i.lower() == "exit":
        break

    c.send(i.encode())

    ack = c.recv(1024).decode()

    if ack:
        print("Acknowledgement:", ack)
    else:
        break

c.close()
s.close()
```
## OUTPUT
CLIENT:
<img width="1106" height="320" alt="Screenshot 2026-11-27 084956" src="https://github.com/user-attachments/assets/4dea5440-acd3-4c13-a02e-3e7f70e0e9c8" />

SERVER:
<img width="1112" height="317" alt="Screenshot 2026-11-27 084905" src="https://github.com/user-attachments/assets/09dc4068-fc10-4a09-b2b3-9532c36aba5a" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
