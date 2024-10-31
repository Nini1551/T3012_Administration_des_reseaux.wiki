# Creation du cluster

Dans le premier hyperviseur : 

Datacenter -> Cluster -> Create cluster ->
* ID -> cluster-GID
* Network -> mig

<img src="https://github.com/user-attachments/assets/316fade4-31d3-4325-acc6-670822bd2968" width="1000"/>

# Joindre le cluster

Datacenter -> Cluster -> Join information -> copy information

<img src="https://github.com/user-attachments/assets/3c1c9673-3af8-4c8f-a265-f5dc139a4899" width="1000"/>
<img src="https://github.com/user-attachments/assets/839eb06c-7316-461d-8149-f88900470778" width="1000"/>

Dans le deuxième hyperviseur : 

Datacenter -> Cluster -> Join cluster -> collez information du premier cluster

<img src="https://github.com/user-attachments/assets/0752af53-c24a-48c6-a86b-1ecb7bb6aa93" width="1000"/>

# Configuration du cluster 

Datacenter -> Options -> Migration settings -> Network -> 10.250.**GID**.**GID**/24 (mig)

<img src="https://github.com/user-attachments/assets/4329baf4-6494-43a4-8aca-d1c9f25610f0" width="1000"/>
