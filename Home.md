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
## Assignation de l'instance Wireguard à une interface OPNsense
Dans OPNsense les carte réseaux physique ou logique sont appelés des **Devices** l'association d'un device à une **Interface** permet de faire la gestion des paquets de cet interface.  
Nous avons donc besoin d'associer l'instance Wireguard **wgX** à une **Interface** et pour se faire:  
Rendez-vous sur `Interfaces -> Assignments`  
Dans le bas Choisissez le device correspondant à votre instance WireGuard et donnez lui une description et cliquez sur **Add**  
![Ajout Interface OPNsense](https://github.com/user-attachments/assets/16678d0a-287b-4e86-8a57-f7bbf9312057)
## Activation de l'interface
Cliquez sur votre nouvelle interface cocherz **Enable** et laissez tous les autres réglages tel quel.  
Sauvegardez et Appliquez les réglages.  
![Activer l'interface](https://github.com/user-attachments/assets/e8f06843-57d8-40e1-bdc0-1ad235fd7361)
## Création d'une passerelle
Rendez vous sur `System -> Gateways -> Configuration`  
Nous devons changer les priorités des passerelles qui sont déjà existante pour donner une plus grande priorité ;a votre connexion à votre FAI.  
Plus le chiffre de la priorité est petit plus haute est la priorité, c'est en verlen vous êtes habitués !  
J'ai choisi de mettre toutes les passerelles existante avec une priorité de 200.  
![Changer la priorité](https://github.com/user-attachments/assets/71758277-50e7-4638-a41e-a4f953519ecd)
Quand toutes vos priorité sont refaite, cliquez sur **+** pour ajouter une nouvelle passerelle.  
Entrez un nom, j'aime que mes passerelle soient descritives : WAN_AirVPN_Netherlands_IPv4  
Choisissez l'interface AirVPN  
Entrez la priorité 255, la plus basse priorité  
Entrez l'IP de la passerelle sur le tunnel qui est une ip fixe pour AirVPN à 10.128.0.1  
Cochez **Far Gateway**  
Décochez **Disable Gateway Monitoring**  
Save and Apply  
![Création de la passerelle](https://github.com/user-attachments/assets/3efa841f-a056-46f3-af5c-df1b6b723777)
## Configuration du Outbound NAT
Rendez vous sur `Firewall -> NAT -> Outbound`
Choisissez **Hybrid outbound NAT rule generation** dans le haut et cliquez sur **Save**.  
Dans la section **Manual rules** Cliquez sur le **+** en haut à droite.  
Choisissez simplement l'interface AirVPN et sauvegardez et appliquez.  
![Outbound NAT](https://github.com/user-attachments/assets/4aab1fed-cabd-4cbc-a10f-05b4929ceef1)
## Création d'un alias
Nous allons créer un alias dans OPNsense pour faciliter le ciblage des hôtes sur le réseau à forcer par le VPN.  
Rendez vous sur `Firewall -> Aliases` et cliquez sur le **+** pour ajouter un nouvel alias.  
Donnez lui un nom descriptif : hotes-route-airvpn  
Type : Host(s)  
Content : les IP des hôtes que vous voulez forcer à travers le tunnel.  
![Alias OPNsense](https://github.com/user-attachments/assets/d865d965-157d-4dcd-a047-d77ae89cf851)
## Création des règles de parefeu qui font la magie!
Dans OPNsense on crée des rèfles de parefeu, pour filtrer les paquets habituellement, mais dans le cas qui nous occupe, nous nous en servirons pour identifier et réaiguiller les paquets. Nous allons donc créer des règle pass pour changer le gateway et nous allons aussi tagguer ces paquets pour créer une killswitch et éviter que les paquets sortent en ClearNET si le tunnel tombe en panne.  
  
Rendez vous `Firewall -> Rules -> LAN` et ajoutez une règle et réglez comme suit, une capture d'écran est assez difficile à faire, donc suivez ça attentivement.
* Action : Pass  
* Source : **hote_route_airvpn** (l'alias que l'on viens de créer)  
* Gateway : WAN_AirVPN_Netherlands_IPv4  
* Set local tag (dans les réglages avancés) : NO_WAN_EGRESS  

Save  
**IMPORTANT** : Déplacez cette règle au tout début de la liste des règles.  
Apply  
  
Nous avons besoin de créer une règle qui bloque les paquets marqués NO_WAN_EGRESS qui tente de se sauver par le WAN standar quand AirVPN est en panne. Pour se faire:  
Rendez vous sur `Firewall -> Rules -> WAN` ajoutez une règle et soyez très attentif!  
* Action : **Block**  
* Direction : **out** <------- IMPORTANT  
* Description : **Don't let traffic headed for VPN out the WAN**  
* Match local tag (dans les réglages avancés) : NO_WAN_EGRESS  

Save  
**IMPORTANT** : Déplacez cette règle au tout début de la liste des règles.  
Apply  
## Portforward
N'oublions pas le port forward pour rendre vos torrents connectables par exemple...  
Rendez vous sur `Firewall -> NAT -> Port Forward` cliquez sur **+** pour ajouter une nouvelle règle.  
* Destination : **AirVPN Address**  
* Destination port range : **<Port assigné par AirVPN plus tôt>**  
* Redirect target IP : L'adresse IP LAN qui exécute qBittorrent par exemple et qui est aussi inclus dans l'alias, cependant veuillez utiliser l'adresse IP et non l'alias, car une seul IP peut recevoir les paquets et non la liste de tout ceux qui sont dans votre alias.  

Save and Apply!  
  
N'oubliez pas d'ajuster votre port de qBittorrent à ce que AirVPN vous a assigné. Dans le cas d'un autre service il serait possible de garder le port de AirVPN, exemple 60222 et dans OPNsense lors de la création du port forward de rediriger de port "externe" vers un port différent à l'interne exemple 8096. Cependant pour les torrents il ne faut pas faire ça, car le client de torrent doit connaitre le port externe qui sera utilisé pour bien s'annoncer aux traqueurs.