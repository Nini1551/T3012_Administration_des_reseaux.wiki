# Creation d'espace de stockage

## Espace iSCSI

Datacenter -> Storage -> Add -> iSCSI ->
* Portal -> 10.250.**HYPID**.1
* Nodes -> All
* Target -> Le target correspondant au numéro du groupe

<img src="https://github.com/user-attachments/assets/7f6a5c0a-290d-443f-a566-adf71c5a4044" width="98%"/>
<img src="https://github.com/user-attachments/assets/9b9f7d0c-1f64-4d26-b155-e4fd3f47554f" width="98%"/>

## Espace LVM

Datacenter -> Storage -> Add -> LVM ->
* Base storage -> iSCSI (Espace crée précedemment)
* Base volume -> Choisir le volume avec le numéro du groupe
* Shared -> oui
* Nodes -> All

<img src="https://github.com/user-attachments/assets/9098c71c-7d01-48f3-9e0e-82a25aec3af4" width="98%"/>
<img src="https://github.com/user-attachments/assets/a36b0e80-ad00-4301-9551-88fb705e5d64" width="49%" height="300"/>
<img src="https://github.com/user-attachments/assets/740cac1d-1900-4eaf-9710-9e0b95450454" width="49%" height="300"/>
