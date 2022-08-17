**PFsense installation in proxmox**

1. Create two VMs in proxmox **without** **network adapters** network adapters will be added **After** the creation of VMs.
2. Download pfsense **ISO** file from their Official website. 
3. Load the pfsense ISO file in one **VM**.
4. Load the windows file on second **VM**.
5. Add another **linux bridge adapter** in node NT.
6. Now add two adapters in pfsense machine / one adapter that will be working as **LAN** in pfsense.
7. Add the second adapter in windows machine and **uncheck** the **firewall option** while adding the network adatper.

**Note:**  If you want to **change** the **LAN IP** you have to change the IP of **network adapter** to **static** in **windows** and add the **IP** you **changed** in **PFsense** subnet mask and same **LAN IP** as **gateway** and **DNS server** otherwise you won't be able to access Web Interface in windows after that open your **Web Interface** with **New LAN address**.

8. After that go back to your **network adapter IP configuration** and change it to **Dynamic** and then **Disable** and Renable it. 
9. Install pfsense and windows in VMs
10. pfsense will be taking one adapter as **WAN** and the other one as **LAN** you can change the **LAN IP** address by selecting option **2**.
11. When it will ask to enable DHCP server input **"n"**.
12. pfsense and windows will be installed in both VMs.

**PFsense configuration in Proxmox**

1. In **windows** VM open the web browser and login to your pfsense **Web Interface** with the **LAN IP** address by default it will be **192.168.1.1**.
2. Default user name is **admin** and default password is **pfsense**.
3. Go back to the pfsense VM machine and select option **2** select everything same as before and enter **y** when it asks for **DHCP** server.
4. It will ask if you want to **enable** **DHCP server** for **WAN** or **LAN** chose **LAN**
5. Enter **starting** range and **closing** range of **DHCP server** addresses 
Press enter at the end
6. Now in **Web Interface** go to **services/dhcpserver/Lan**

**Note:** you will not be having an internet access unless you enable **DHCP server** in windows machine and add **DNS server 8.8.8.8** your first DNS will be the **LAN IP** of Pfsense

7. Add **both DNS servers** and save in **Web Interface** 
8. Now you have your network connection through **Pfsense** firewall. 
