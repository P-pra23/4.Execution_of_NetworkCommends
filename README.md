# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>


## Program:
## ping server:
```

import socket
from pythonping import ping

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

while True:
    hostname = c.recv(1024).decode()

    if not hostname:
        break

    try:
        result = ping(hostname, verbose=False, count=1)
        c.send(str(result).encode())

    except Exception:
        c.send("Not Found".encode())

c.close()
s.close()
```
## ping client:
```

import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    hostname = input("Enter hostname (or exit): ")

    if hostname.lower() == 'exit':
        break

    s.send(hostname.encode())

    result = s.recv(1024).decode()
    print("Server:", result)

s.close()
```

## PIP :
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    ip = input("Enter the website you want to ping: ")

    if ip.lower() == 'exit':
        break

    s.send(ip.encode())

    result = s.recv(4096).decode()
    print("Ping Result:", result)

s.close()
```
## PING5:
```

from ping3 import ping

website = "google.com"
total_time = 0
count = 5
successful = 0

print("Pinging", website, "...\n")

for i in range(count):
    response = ping(website, timeout=2)

    if response is not None:
        print(f"Reply {i+1}: {response * 1000:.2f} ms")
        total_time += response
        successful += 1
    else:
        print(f"Reply {i+1}: Request timed out")

if successful > 0:
    average = (total_time / successful) * 1000
    print("\nAverage ping time:", round(average, 2), "ms")
else:
    print("\nWebsite is unreachable")

```

## Output:
## PING SERVER AND CLIENT:
<img width="1917" height="1198" alt="image" src="https://github.com/user-attachments/assets/70db89e5-dd6e-4238-92cf-c071e84310ba" />
<img width="1917" height="1030" alt="image" src="https://github.com/user-attachments/assets/a41b5b4d-a081-4e3a-b804-11c17ed04150" />


## PIP:
<img width="1917" height="1165" alt="image" src="https://github.com/user-attachments/assets/f35fd177-bd99-4a05-885f-c6ebd6082b9e" />
<img width="1891" height="1065" alt="image" src="https://github.com/user-attachments/assets/af00ebe8-83a4-4477-8d1b-5af7417f71a3" />


## PING 5:
<img width="1917" height="1142" alt="image" src="https://github.com/user-attachments/assets/eb857f9d-7517-4ed1-9dbd-20fd32a1a362" />



## Result
Thus Execution of Network commands Performed 
