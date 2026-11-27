# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
## Server.py
~~~
import socket

port = 60000
s = socket.socket()
host = socket.gethostname()

s.bind((host, port))
s.listen(5)

while True:
    conn, addr = s.accept()
    data = conn.recv(1024)
    print('Server received', repr(data))

    filename = r'C:\Users\acer\mytext.txt'
    f = open(filename, 'rb')

    l = f.read(1024)

    while l:
        conn.sendall(l)
        print('Sent ', repr(l))
        l = f.read(1024)

    f.close()
    print('Done sending')

    conn.close()
    break

s.close()
~~~
## Client.py
~~~
import socket

s = socket.socket()
host = socket.gethostname()
port = 60000

s.connect((host, port))
s.send("Hello server!".encode())

with open(r'C:\Users\acer\received_file.txt', 'wb') as f:
    print('Receiving data...')

    while True:
        data = s.recv(1024)

        if not data:
            break

        f.write(data)

print('Successfully received the file')
s.close()
print('Connection closed')
~~~
## OUPUT

## Server
<img width="1032" height="227" alt="image" src="https://github.com/user-attachments/assets/3c09a98b-c12a-4ed2-882c-c637d132cf1d" />

## client

<img width="1038" height="182" alt="image" src="https://github.com/user-attachments/assets/2936c49b-3d72-41e0-bcdd-753a2aed4ae3" />

## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
