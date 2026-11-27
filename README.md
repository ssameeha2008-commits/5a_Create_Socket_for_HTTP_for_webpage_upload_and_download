# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
## Sever.py
```
import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()
    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()
```
## Client.py
```
import socket
s = socket. socket()
s.connect(("localhost",8081))
ch = input("1.Download 2.Upload : ")
if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())
    data = s.recv(4096)
    print(data.decode())
else:
    msg = input("Enter data to upload: ")
    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s. send(req.encode())
    data = s.recv(1024)
    print(data.decode())
s.close()
```
## Index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Computer Networks</title>
</head>

<body>

    <h1>Welcome to My HTTP Server</h1>

    <p>This webpage is transferred using Python socket programming.</p>

    <h2>HTTP Webpage Upload and Download</h2>

    <p>Computer Networks Laboratory</p>

</body>
</html>
```

## OUTPUT
## Server
<img width="1517" height="535" alt="image" src="https://github.com/user-attachments/assets/a5991487-acaa-4ca2-9852-6225fa6d2883" />
## Client
<img width="1497" height="765" alt="image" src="https://github.com/user-attachments/assets/401f9263-9a58-4884-b052-43474474dcfd" />


## Result
Thus the socket for HTTP for web page upload and download created and Executed
