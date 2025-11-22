- Auteur(s) : Eliott Sauvenière
- Date : 22/11/2025
- Usage des IAGs :

*Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème,...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).*

---

## 1. Bug Report

### Description du problème

Dans le réseau interne **192.168.0.0/24**, les deux PC clients obtiennent correctement une adresse IP via DHCP et peuvent atteindre Internet par adresse IP (testé via **ping 8.8.8.8**).
Cependant, ils ne parviennent pas à résoudre des noms de domaine, ce qui indique un dysfonctionnement du serveur DNS ou de sa configuration.

### Étapes suivies

#### 1. Vérification de l’adresse IP sur les deux PC :
>  ip a
* les 2 PC possèdent bien une adresse IP valide

#### 2. Test de connectivité internet via une adresse IP :
> ping 8.8.8.8
* On a un retour qui nous montre bine que la connection internet fonctionne

#### 3. Test de la résolution DNS :
> ping www.google.com
* On a le message: "_Temporary failure in name resolution_"

### Résultat observé
L'accès internet fonctionne mais nous avons un problème avec la résolution DNS

### Résultat attendu 
Les PC devraient pouvoir ping des nom de domaine comme www.google.com

### Capture d'écran
<img width="1918" height="913" alt="Capture d&#39;écran 2025-11-22 091309" src="https://github.com/user-attachments/assets/e759d422-42d0-4947-9343-066c291ce6bb" />

---

## 2. Collecte des symptômes

### Outils utilisés et résultats 
#### a) _ip a_
* l'objectifs de cette commande est de vérifier si les 2 PC on bien une adresse IP
* Output attendu :
> 192.168.0.x/24

* Output obtenu :
> PC atelier: 192.168.0.10/24<br>
> PC direction: 192.168.0.11/24

#### b) ping 8.8.8.8
* Utiliter pour vérifier la connection internet interne
* Donc on comprend directement que je n'ai aucun problème avec le routage

#### c) ping www.google.com
* Utiliser pour vérifier si le serveur DNS fonctionne
* Je reçois une réponse négative : 
> Temporary failure in name resolution

#### d) je vérifie le fichier named.conf
* Vérifier le contenu du fichier
### Capture d'écran :
<img width="1113" height="778" alt="Capture d&#39;écran 2025-11-22 102626" src="https://github.com/user-attachments/assets/256cec85-c1c7-42c7-add6-f70fcc372bcd" />

#### e) Vérifier avec Wireshark :
* Objectif : l'utiliser pour voir les requêtes DNS
* J'ai pu remarqué que je n'avais aucun retour du serveur DNS

---

## 3. Identification et description du problème

1. Décrivez et expliquez, sur base d’une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé.  
   Il doit y avoir un lien clair entre les indices et l’hypothèse.

### Résumé des symptômes :
* L'IP des PC sont correcte
* L'internet est accèsible
* Échec de la résolutions DNS

2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  
   Allez à présent vérifier dans les fichiers de configuration si elle est correcte.

### Hypothèse :
* Le serveur DNS ne fournis pas de réponses au PC
* Donc les PC ne peuvent pas joindre Google sans le resolveur DNS

### Ouverture du fichier named.conf :
* Je remarque que l'adresse IP qui est autorisé n'est pas la bonne
### Capture d'écran :
<img width="1113" height="778" alt="Capture d&#39;écran 2025-11-22 102626" src="https://github.com/user-attachments/assets/56e6649e-9a6d-4db5-8ece-9d93dd6d92c5" />

---

## 4. Proposition de solution

Une fois le problème identifié, il faut le corriger.

* Il faudrait changer l'adresse IP autorisé 
### Capture d'écran :
<img width="817" height="581" alt="Capture d&#39;écran 2025-11-22 103734" src="https://github.com/user-attachments/assets/75cc55cd-e374-4814-87fe-8fbd8737df45" />

* Après modification je réessaye de ping Google
### Capture d'écran :
<img width="819" height="583" alt="Capture d&#39;écran 2025-11-22 103756" src="https://github.com/user-attachments/assets/d818e73f-4e84-4647-b77a-ff9a0034c2d5" />


