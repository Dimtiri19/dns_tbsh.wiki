_Dimitri Meeùs_
<details>
<summary>Troubleshooting 1</summary>

**Première étape :** Tentez de faire un ping vers "www.google.com" pour vérifier le bon fonctionnement du résolveur.

On peut voir que cela n'a pas fonctionné comme prévu. En utilisant la commande `dig` et en spécifiant l'adresse IP du résolveur, nous obtenons une réponse pour "www.google.com". Cela confirme le bon fonctionnement du résolveur.

En exécutant la commande `dig` avec l'adresse IP du résolveur spécifiée, nous obtenons une réponse pour "www.google.com". Cela confirme que le résolveur fonctionne correctement.

Il est ainsi apparent que le problème réside dans le DHCP, et il est nécessaire d'ajouter l'option "domain-name-servers 192.168.0.1" pour spécifier l'adresse IP du résolveur par défaut.

Suite à la relance du serveur DHCP, nous sommes en mesure de faire un ping vers "www.google.com" depuis le client sans aucun problème. Attention, utilisez la commande `dhcpclient -r` et puis `dhcpclient` dans le directeur pour abandonner son IP et refaire une demande au DHCP.
</details>

<details>
<summary>Troubleshooting 2</summary>

En premier lieu, nous avons effectué un ping et constaté qu'il fonctionne sans aucun problème.

Cependant, lors de la tentative de ping vers "www.formation.lab", il est notable que cela échoue, et aucune requête DNS n'apparaît dans la capture Wireshark. Néanmoins, nous constatons que la requête parvient effectivement jusqu'au résolveur.

Il est observable que lors de l'utilisation de la commande `dig` en spécifiant l'adresse IP du SOA pour vérifier son bon fonctionnement, nous obtenons une réponse et constatons une requête DNS vers le SOA dans la trace Wireshark. Par conséquent, le problème semble être attribuable au résolveur.

En examinant le fichier `named.conf` du résolveur, nous constatons l'absence d'une zone qui redirige les requêtes vers "formation.lab".

Nous procédons ensuite à l'ajout de la zone de transfert direct ("forward zone") et de la zone de transfert inverse ("reverse zone") dans le fichier `named.conf` du résolveur.

Suite à cette addition, nous constatons que le ping vers www.formation.lab fonctionne désormais correctement. Mais aussi que la zone reverse fonctionne en utilisant un `nslookup`.
</details>

<details>
<summary>Troubleshooting 3</summary>

Pour débuter, nous effectuons un ping pour vérifier le bon fonctionnement du résolveur, et nous constatons que la requête aboutit avec succès. La capture Wireshark témoigne également de la présence de la requête DNS.
![ping_google](https://github.com/Dimtiri19/image/blob/main/pingg.PNG)
![wireshark_google](https://github.com/Dimtiri19/image/blob/main/google.PNG)

Le `nslookup` de l'adresse IP 192.168.0.4 renvoie en effet le nom de domaine correspondant, démontrant ainsi que la zone inverse du SOA fonctionne correctement.
![nslookup](https://github.com/Dimtiri19/image/blob/main/nslookup.jpg)

Lors d'un ping vers "www.formation.lab", nous pouvons effectivement observer la requête du résolveur vers le serveur SOA à travers la trace Wireshark. Cependant, aucune réponse correcte n'est reçue.
![failure_formation.lab](https://github.com/Dimtiri19/image/blob/main/fail.PNG)
![erreur_wireshark_formation.lab](https://github.com/Dimtiri19/image/blob/main/erreur.PNG)

Il semble donc que le problème réside dans la zone de transfert direct ("forward zone") du SOA.
Dans le fichier `named.conf` du SOA, il semble que la configuration de la zone de transfert direct ("forward zone") soit correcte.
![zone_master](https://github.com/Dimtiri19/image/blob/main/zone_master.jpg)

Nous regardons alors dans le fichier zone forward et voyons ces deux erreurs. Il manque des points après les “soa.formation.lab”.
![bad_zone_formation.lab](https://github.com/Dimtiri19/image/blob/main/bad_zone.jpg)

Après modification:
![good_zone_formation.lab](https://github.com/Dimtiri19/image/blob/main/goo_zone.jpg)

Maintenant, avec la correction apportée dans le fichier de la zone de transfert direct ("forward zone"), nous constatons que la requête DNS fonctionne correctement lors d'un ping.
![ping_formation.lab](https://github.com/Dimtiri19/image/blob/main/pingf.PNG)
![wireshark_formation.lab](https://github.com/Dimtiri19/image/blob/main/Capture.PNG)

</details>

