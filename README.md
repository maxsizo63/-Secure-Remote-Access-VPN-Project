<h1>🔐 Secure Remote Access VPN Project </h1>

<h2>📌 Overview </h2>
This project demonstrates the design and implementation of a secure enterprise network using **IPSec VPN tunnels**. The architecture connects multiple organizational zones — Office, Substation, Remote, IT, and Monitor — through encrypted communication channels.  

The goal is to ensure:
- Confidentiality and integrity of data across remote links  
- Centralized monitoring and IT administration  
- Secure access for remote users  

---

<h2>🖥️ Network Topology </h2>
The network is segmented into five zones:
- **Office**  
- **Substation**  
- **Remote**  
- **IT**  
- **Monitor**  

Each zone is connected via an **ISR4331 Gateway Router** with an **IPSec Tunnel** providing secure communication.  

<img width="1085" height="415" alt="Network Topology 2026-05-15 164146" src="https://github.com/user-attachments/assets/6096b0d2-f41a-46e0-a391-c8e9f56272e8" />

---

<h2>⚙️ Step 1 DHCP Configuration</h2> 
Dynamic IP allocation ensures efficient management of client devices.

cisco
ip dhcp excluded-address 192.168.2.250 192.168.2.254
ip dhcp excluded-address 192.168.3.250 192.168.3.254

ip dhcp pool OFFICE_POOL
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 192.168.2.250

ip dhcp pool MONITOR_POOL
 network 192.168.3.0 255.255.255.0
 default-router 192.168.3.1
 dns-server 192.168.3.250

<img width="600" height="702" alt="Screenshot 2026-05-15 164207" src="https://imgur.com/DZkU7Cu.png" />

<h2>⚙️ Step 2: IPSec ISAKMP Policy </h2>
Define encryption and authentication parameters for VPN tunnels.

crypto isakmp policy 100
 encr aes 256
 authentication pre-share
 group 5

crypto isakmp key VPNpass address 10.2.2.2
<img width="600" height="693" alt="Screenshot 2026-05-15 175205" src="https://github.com/user-attachments/assets/43519dda-8721-4fa4-8477-06ab2f73bb50" />

<h2>⚙️ Step 3: IPSec Transform Set & Crypto Map </h2>

Configure IPSec encryption and bind it to interfaces.
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

crypto map VPN-MAP 100 ipsec-isakmp
 set peer 10.1.1.2
 set transform-set VPN-SET
 match address 100
<img width="604" height="693" alt="Screenshot 2026-05-15 175243" src="https://github.com/user-attachments/assets/add6e2a4-cd57-4093-819c-26ad11a1e726" />

<h2>⚙️ Step 4: Access Control Lists (ACLs) </h2>

Define traffic permitted through the VPN tunnel.
access-list 100 permit ip 192.168.22.0 0.0.0.255 192.168.3.0 0.0.0.255
<img width="603" height="690" alt="Screenshot 2026-05-15 175308" src="https://github.com/user-attachments/assets/475c7b31-0c16-4e7c-b5d7-20045bf785ba" />


<h2>⚙️ Step 5: VPN Client Configuration </h2>

Remote users authenticate and connect using VPN credentials.
GroupName: remoteoffice
GroupKey: remoteoffice
Host IP: 64.100.1.2
Username: VPNuser
Password: VPNuserspass

<img width="607" height="272" alt="Screenshot 2026-05-15 181914" src="https://github.com/user-attachments/assets/2a977359-7248-41f6-b1d1-682ee1c8fa51" />


<h2>⚙️ Step 6: Connectivity Verification </h2>

Ping and traceroute tests confirm secure communication across zones.
C:\> ping 209.165.200.254
Reply from 209.165.200.254: bytes=32 time=11ms TTL=125

C:\> tracert 192.168.23.240
  1   0 ms   0 ms   0 ms  192.168.3.254
  2   0 ms   0 ms   0 ms  10.1.1.2
  3   0 ms   0 ms   0 ms  192.168.23.240
<img width="608" height="662" alt="Screenshot 2026-05-15 182038" src="https://github.com/user-attachments/assets/496bc250-31de-4188-b82d-5d79fd1e4527" />


<h2>⚙️ Step 7: Security Association Verification </h2>
Check IPSec tunnel status and packet encryption/decryption.
show crypto ipsec sa
<img width="599" height="647" alt="Screenshot 2026-05-15 182014" src="https://github.com/user-attachments/assets/6afc7d0c-8c41-4580-bd59-bd9010f8984c" />
