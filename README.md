# 2b IMPLEMENTATION OF SLIDING WINDOW PROTOCOL
## AIM
## ALGORITHM:
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
developed by : Shanmuga priya K
register no: 212225040401
# server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Waiting for connection...")

c, addr = s.accept()
print("Connected to", addr)

while True:
    data = c.recv(1024).decode()
    if not data:
        break
    print("Frames received:", data)
    ack = "ACK for " + data
    c.send(ack.encode())

c.close()
```
# client.py
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

n = int(input("Enter number of frames: "))
w = int(input("Enter window size: "))

frames = list(range(1, n+1))
i = 0

while i < n:
    send_frames = frames[i:i+w]
    msg = " ".join(map(str, send_frames))
    print("Sending frames:", msg)

    s.send(msg.encode())

    ack = s.recv(1024).decode()
    print("Received:", ack)

    i += w

s.close()
```
## OUPUT
<img width="1917" height="1071" alt="image" src="https://github.com/user-attachments/assets/34252ff6-86bc-49d8-9790-65026479537d" />


## RESULT
Thus, python program to perform stop and wait protocol was successfully executed
