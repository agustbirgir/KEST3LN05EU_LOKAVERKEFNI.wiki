## 1. Install and configure the server1, client1 and client2 with hostnames and domain as ddp.is
### server side
![image](https://user-images.githubusercontent.com/54802234/206167148-7fdf5028-0dff-4534-a1b0-eca87f6404fc.png)
### client 1 side 

![image](https://user-images.githubusercontent.com/54802234/206170712-de6dced3-de81-4471-8c7c-0474e42276ec.png)

### client 2 side

![cli2](https://user-images.githubusercontent.com/54802234/206171040-d63f1ed2-4622-405c-8508-46fa85cc099b.png)

## 2. configure the server1 with static IP Address, from the IP Address block 192.168.100.0/24. The server must be configured with the 10th usable IP Address.
![ipconf](https://user-images.githubusercontent.com/54802234/206171755-e084b301-e136-4984-b51c-7f5fa3ecefd6.png)

## 3. Install and configure DHCP on server1, so both clients get an IP Addresses, Gateway, DNSIP address and domain name automatically via HDCP.

### conf file

![dhcpconf](https://user-images.githubusercontent.com/54802234/206398690-0d7a3f48-8fa3-4c60-a26c-d34518933cc1.png)


### status from dhcp

![status from dhcp](https://user-images.githubusercontent.com/54802234/206172751-3c32efca-e9f4-4ca5-b57a-2f540c55f5ba.png)

## 5. Create the users accounts using a script, see the Users file

### create user file

![userdfile](https://user-images.githubusercontent.com/54802234/206398977-012b9514-0054-4d8e-aeff-fd3b5bb8c45e.png)

### eftir það skrifar maður ```$ cat /etc/passwd ```

![passwdEtc](https://user-images.githubusercontent.com/54802234/206399572-6b594489-a6cf-4f9f-981b-b91ac42ff5c5.png)


## 7. Due to data loss the company policy requires taking backups weekly,


### conf file from crontab


![crontab](https://user-images.githubusercontent.com/54802234/206400264-1dde450f-348c-45b7-87ae-5bf0e9091fa5.png)

## 8. Install and configure NTP on the server and clients

### ntp status

![ntpstat](https://user-images.githubusercontent.com/54802234/206407484-b831921c-d08e-4742-a1d6-cf5fa44a3e3c.png)

### conf file(hef pool með Eu svo eg er nær ntp servers)

![ntpconf](https://user-images.githubusercontent.com/54802234/206407908-01196619-9b50-49e3-b897-b3a8e51fd8eb.png)

## 9. install and configure syslog server on server1, server1 should get logs from both the clients.

### server syslog 

![serverSyslog](https://user-images.githubusercontent.com/54802234/206400913-73422414-f856-4a37-9f11-f5a37474c82f.png)


### client 1 syslog

![client1 syslog](https://user-images.githubusercontent.com/54802234/206400994-64d1aa9a-9f30-4e6c-bddc-779dcb09931c.png)

### client 2 syslog 

![client2 syslog](https://user-images.githubusercontent.com/54802234/206401059-63b24147-3aff-4fca-afcc-c025138ebd7b.png)
