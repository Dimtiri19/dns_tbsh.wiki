_Dimitri Meeùs_
<details>
<summary>Troubleshooting 1</summary>

**Première étape :** Tentez de faire un ping vers "www.google.com" pour vérifier le bon fonctionnement du résolveur.

![ping_google](https://github.com/Dimtiri19/image/blob/main/unknowgg.PNG)
![aucune_trace](https://github.com/Dimtiri19/image/blob/main/nothing.PNG)

On peut voir que cela n'a pas fonctionné comme prévu. En analysant la trace wireshark, on remarque qu'aucune requête n'a été faite au resolver, cela peut signifier que le client ne connait peut-être pas l'ip du resolveur.
En exécutant la commande dig avec l'adresse IP du résolveur spécifiée, nous obtenons une réponse pour "www.google.com". Cela confirme que le résolveur fonctionne correctement. 

![dig_gg](https://github.com/Dimtiri19/image/blob/main/dig_resolver.jpg)

Il est ainsi apparent que le problème réside dans le DHCP. En analysant le contenu du fichier dhcpd.conf on remarque qu'il n'est pas comlet. Il est nécessaire d'ajouter l'option "domain-name-servers 192.168.0.1" pour spécifier l'adresse IP du résolveur par défaut.

![dhcpd.conf](https://github.com/Dimtiri19/image/blob/main/dhcpd.jpg)

Attention, après avoir relancer le dhcp, utilisez la commande `dhclient -r` et puis `dhclient` dans le client pour abandonner son IP et refaire une requête au DHCP afin de recevoir aussi l'IP du resolver.

![dhclient](https://github.com/Dimtiri19/image/blob/main/dhclient.PNG)
![dora](https://github.com/Dimtiri19/image/blob/main/dora.PNG)

On observe bien dans le trace wireshark le release (l'abandon de l'IP) donc le `dhclient -r`, et puis les 4 étapes (Discover, Offer, Request, Acknoledgment) pour récupérer à nouveau une IP au près du dhcp.

Suite à la relance du serveur DHCP, nous sommes en mesure de faire un ping vers "www.google.com" depuis le client sans aucun problème. 
![ping_google](https://github.com/Dimtiri19/image/blob/main/gg.PNG)
![wireshark_gg](https://github.com/Dimtiri19/image/blob/main/wgg.PNG)

</details>

<details>
<summary>Troubleshooting 2</summary>

En premier lieu, nous avons effectué un ping et constaté qu'il fonctionne sans aucun problème.

Cependant, lors de la tentative de ping vers "www.formation.lab", on peut constater que cela échoue.

![ping formation.lab](https://github.com/Dimtiri19/image/blob/main/formquery.PNG)

On peut observer 3 choses dans la trace wireshark:
1. La requête est bien effectuer au resolver
2. Le résolver ne connait pas la zone et va donc demander au NS root
3. Personne ne connait le nom formation.lab

![3 points wireshark](https://github.com/Dimtiri19/image/blob/main/1234.PNG)

on peut en conclure que le problème vient du fichier de configuration named.conf.
En examinant le fichier `named.conf` du résolveur, nous constatons l'absence d'une zone qui redirige les requêtes vers "formation.lab".

![named.conf](https://github.com/Dimtiri19/image/blob/main/named.jpg)

Nous procédons donc à l'ajout de la zone de transfert direct ("forward zone") et de la zone de transfert inverse ("reverse zone") dans le fichier `named.conf` du résolveur.

![zone](https://github.com/Dimtiri19/image/blob/main/zone.jpg)

Suite à cette cela, nous constatons que le ping vers "www.formation.lab" fonctionne désormais correctement.

![ping formation.lab](https://github.com/Dimtiri19/image/blob/main/pingfor.PNG)
![wireshark_formation.lab](https://github.com/Dimtiri19/image/blob/main/Capture.PNG)

 Mais aussi que la zone reverse fonctionne en utilisant un `dig -x`.

![dig -x](https://github.com/Dimtiri19/image/blob/main/dig%20-x.PNG)
![wireDig-x](https://github.com/Dimtiri19/image/blob/main/wireDig.PNG)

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

Nous regardons alors dans le fichier zone formation.lab et voyons ces deux erreurs. Il manque des points après les “soa.formation.lab”.

![bad_zone_formation.lab](https://github.com/Dimtiri19/image/blob/main/bad_zone.jpg)

Après modification:

![good_zone_formation.lab](https://github.com/Dimtiri19/image/blob/main/goo_zone.jpg)

Maintenant, avec la correction apportée dans le fichier formation.lab, nous constatons que la requête DNS fonctionne correctement lors d'un ping.

![ping_formation.lab](https://github.com/Dimtiri19/image/blob/main/pingf.PNG)
![wireshark_formation.lab](https://github.com/Dimtiri19/image/blob/main/Capture.PNG)

</details>

