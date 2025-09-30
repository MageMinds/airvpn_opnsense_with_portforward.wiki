# Configuration de AirVPN
## Création du VPN Device
Connectez vous à votre compte AirVPN et rendez vous dans la section **Client Area**  
Cliquez ensuite sur **Manage** dans la section VPN Devices  
Cliquez sur **Add a new device**  
Donnez un nom descriptif à votre device Ex. : **OPNsense-tutoriel**  
![VPN Device](https://github.com/user-attachments/assets/952f373c-9330-468d-908e-825ea1ce90d7)

## Générer la config Wireguard
Revenez à la section **Client Area**  
Cliquez ensuite sur **Config Generator**  
Sélectionnez **Router** (1)  
Sélectionnez/Activez **Wireguard** (2)  
Sélectionnez votre VPN Device, si vous en avez plus d'un (3)  
Choisissez votre serveur ou votre région ou votre continent (4)  
Rendez vous à la fin de la page et cliquez sur **Generate**  
Un fichier .conf sera téléchargé nous aurons besoin des informations qu'il contiens.  
![Config Generator](https://github.com/user-attachments/assets/090f539b-2b11-4c5d-899b-fc7ea02cf836)  
![Chois Serveur](https://github.com/user-attachments/assets/9a9dddd7-2583-464b-9e5d-4696f5adf5ad)  
  
Voici le contenu de mon fichier que j'ai fait pour le tutoriel et nous utiliserons ces paramètres pour configurer OPNsense, nous n'aurons plus besoin du fichier un fois que nous aurons terminé la configuration de OPNsense.  
```
[Interface]
Address = 10.138.242.125/32,fd7d:76ee:e68f:a993:ec19:82af:11c4:a179/128
PrivateKey = gDaPidqoMIYyvYLNsc2TwfUIUYHSGLpCpGgV6Hl1C1I=
MTU = 1320
DNS = 10.128.0.1, fd7d:76ee:e68f:a993::1

[Peer]
PublicKey = PyLCXAQT8KkM4T+dUsOQfn+Ub3pGxfGlxkIApuig+hk=
PresharedKey = z+mEEUDOOnDzlsRNAKRuOq6P2fasFLAvzI86hTJ6kOA=
Endpoint = nl3.vpn.airdns.org:1637
AllowedIPs = 0.0.0.0/0,::/0
PersistentKeepalive = 15
```
## Ajout d'une redirection de port
Revenez à la section **Client Area**  
Ensuite cliquez sur **Manage** Dans la section **Ports**  
Cliquez ensuite sur le bouton ***+*** dans Add a new port, n'entrez rien et laissez AirVPN vous assigner un port libre.  
Dans le port qu'on viens de vous créer choisissez votre **Device** (1) et choisissez **IPv4 only** (2)  
![Ports](https://github.com/user-attachments/assets/04052533-bde2-4b7c-9aa6-90c490930b7e)

# Configuration de OPNsense
Mon OPNsense est en anglais, deal with it!  
## Création d'une Instance Wireguard
Rendez vous sur `VPN -> WireGuard -> Instances`  
Cliquez sur le **+** pour ajouter une nouvelle instance  
Vous allez renseigner les réglages suivants:
* Name
* Private key : que vous récupérez de votre fichier conf téléchargé plus tôt
* Tunnel address : que vous récupérez de votre fichier dans la section `[Interface]`
* **Activez DISABLE ROUTES**, nous allons gérer le routage manuellement plus tard
* **Activez DISABLE ROUTES**
![Création Instance Wireguard](https://github.com/user-attachments/assets/d2cf2f0e-515e-404c-a460-f2be39acda45)
## Création d'un peer wireguard
Pas mal de chose à faire ici, voire l'image c'est juste du copier coller que vous devez faire  
N'oubliez pas de choisir l'instance créée plus tôt pour associer votre peer à cet instance.
![Création du peer Wireguard](https://github.com/user-attachments/assets/06eb4d76-3e6a-4fe0-9e7a-d2dceec55aa4)

Cliquez enfin sur **Apply** dans OPNsense pour appliquer la nouvelle config Wireguard, dès maintenant vous devriez voir dans `VPN -> WireGuard -> Status` que votre instance et votre peer sont en vert.  J'ai plusieurs instance c'est pourquoi vous voyez wg7 sur ma capture ci-bas, mais le numéro wgX n'est pas important.    
![alt](https://github.com/user-attachments/assets/cb1edb07-b373-46b6-963d-a33d75891acf)


