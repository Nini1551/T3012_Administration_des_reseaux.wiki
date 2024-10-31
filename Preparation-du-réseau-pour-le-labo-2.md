# Creation de Linux Bridge

## Bridge SAN

Network -> Create ->
* IP -> 10.250.**HYPID**.**GID** (Pour la deuxième machine proxmox : 10.250.**HYPID**.2**GID**)  
* MTU -> 9000
* Bridge port -> interface sur proxmox correspondant a SAN 

<img src="https://github.com/user-attachments/assets/187a0012-a7c1-4cf0-95de-e2c326e8c56b" width="900"/>

<img src="https://github.com/user-attachments/assets/e7cc15af-c17e-4324-80ae-14523a97a382" width="900"/>


## Bridge MIG

Network -> Create ->
* IP -> 10.250.**GID**.**GID** (Pour la deuxième machine proxmox : 10.250.**GID**.2**GID**)
* Bridge port -> interface sur proxmox correspondant a MIG 

<img src="https://github.com/user-attachments/assets/187a0012-a7c1-4cf0-95de-e2c326e8c56b" width="900"/>

<img src="https://github.com/user-attachments/assets/6dd95c20-2e29-4779-9a83-7947047141d9" width="900"/>


## Bridge LAN

Network -> Create ->
* VLAN aware -> oui
* Bridge port -> interface sur proxmox correspondant a LAN 

<img src="https://github.com/user-attachments/assets/187a0012-a7c1-4cf0-95de-e2c326e8c56b" width="900"/>

<img src="https://github.com/user-attachments/assets/c80395ee-024a-4e05-b0fd-c0951ff18e66" width="900"/>
