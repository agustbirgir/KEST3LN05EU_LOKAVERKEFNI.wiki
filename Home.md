1. Install and configure the server1, client1 and client2 with hostnames and domain as ddp.is
* server side
![image](https://user-images.githubusercontent.com/54802234/206167148-7fdf5028-0dff-4534-a1b0-eca87f6404fc.png)
- client 1 side 

![image](https://user-images.githubusercontent.com/54802234/206170712-de6dced3-de81-4471-8c7c-0474e42276ec.png)

* client 2 side

![cli2](https://user-images.githubusercontent.com/54802234/206171040-d63f1ed2-4622-405c-8508-46fa85cc099b.png)

2. configure the server1 with static IP Address, from the IP Address block 192.168.100.0/24. The server must be configured with the 10th usable IP Address.
![ipconf](https://user-images.githubusercontent.com/54802234/206171755-e084b301-e136-4984-b51c-7f5fa3ecefd6.png)

3. Install and configure DHCP on server1, so both clients get an IP Addresses, Gateway, DNSIP address and domain name automatically via HDCP.

* conf file

![dhcpconf](https://user-images.githubusercontent.com/54802234/206172381-8f11fc92-bd52-4808-8025-c7fee7e97fb2.png)

* status from dhcp

![status from dhcp](https://user-images.githubusercontent.com/54802234/206172751-3c32efca-e9f4-4ca5-b57a-2f540c55f5ba.png)

