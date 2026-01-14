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
* On a un retour qui nous montre bien que la connexion internet fonctionne

#### 3. Test de la résolution DNS :
> ping www.google.com
* On a le message : "_Temporary failure in name resolution_"

### Résultat observé
L'accès internet fonctionne mais nous avons un problème avec la résolution DNS

### Résultat attendu 
Les PC devraient pouvoir ping des noms de domaine comme www.google.com

### Capture d'écran
<img width="1200" height="913" alt="Capture d&#39;écran 2025-11-22 091309" src="https://github.com/user-attachments/assets/e759d422-42d0-4947-9343-066c291ce6bb" />

---

## 2. Collecte des symptômes

### Outils utilisés et résultats 
#### a) _ip a_
* l'objectif de cette commande est de vérifier si les 2 PC ont bien une adresse IP
* Output attendu :
> 192.168.0.x/24

* Output obtenu :
> PC atelier: 192.168.0.10/24<br>
> PC direction: 192.168.0.11/24

#### b) ping 8.8.8.8
* Utiliser pour vérifier la connexion internet interne
* Donc on comprend directement que je n'ai aucun problème avec le routage

#### c) ping www.google.com
* Utiliser pour vérifier si le serveur DNS fonctionne
* Je reçois une réponse négative : 
> Temporary failure in name resolution

#### d) Vérifier avec Wireshark :
* Objectif : l'utiliser pour voir les requêtes DNS
* J’ai remarqué que j’ai eu un retour négatif du serveur DNS à la ligne 5 lorsque j’essaie de joindre `www.google.com`

### Capture d'écran :
<img width="1243" height="804" alt="Capture d&#39;écran 2026-01-14 094126" src="https://github.com/user-attachments/assets/8fd0ce58-0246-4474-96a4-4dd910a5a22f" />

#### e) Vérification des processus en cours :

```/ # ps -A
PID   USER     COMMAND
    1 root     /bin/bash
  559 root     /gns3/bin/busybox sh -c while true; do TERM=vt100 /gns3/bin/busy
  565 root     /gns3/bin/busybox sh
  567 root     named -g
  576 root     {ps} /gns3/bin/busybox sh
```
On remarque que le `named -g` est bien allumé.

#### f) Vérification des logs du RESOLVER :
```14-Jan-2026 08:40:32.468 client @0x72ca301b0b98 192.168.0.11#39786 (www.google.com.woodytoys.lab): query (cache) 'www.google.com.woodytoys.lab/AAAA/IN' denied (allow-query-cache did not match)```

Quand nous allons consulter les logs, on peut remarquer que nous avons un problème avec le allow-query. Ce qui empêche une réponse positive du `RESOLVER`

<img width="1013" height="585" alt="Capture d&#39;écran 2026-01-14 094158" src="https://github.com/user-attachments/assets/22933970-b2d6-4040-9ddd-b440147a7a4e" />

---

## 3. Identification et description du problème

1. Décrivez et expliquez, sur base d’une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé.  
   Il doit y avoir un lien clair entre les indices et l’hypothèse.

### Résumé des symptômes :
* L'IP des PC est correcte
* L'internet est accessible
* Échec des résolutions DNS

2. Votre hypothèse devrait vous indiquer une erreur probable dans les configurations.  
   Allez à présent vérifier dans les fichiers de configuration si elle est correcte.

### Hypothèse :
* Le serveur DNS ne fournit pas de réponses au PC
* Donc les PC ne peuvent pas joindre Google sans le `RESOLVER` DNS

### Ouverture du fichier named.conf :
* Je remarque que l'adresse IP qui est autorisée n'est pas la bonne
### Capture d'écran :
<img width="1113" height="778" alt="Capture d&#39;écran 2025-11-22 102626" src="https://github.com/user-attachments/assets/56e6649e-9a6d-4db5-8ece-9d93dd6d92c5" />

---

## 4. Proposition de solution

Une fois le problème identifié, il faut le corriger.

* Il faudrait changer l'adresse IP autorisée 
### Capture d'écran :
<img width="817" height="581" alt="Capture d&#39;écran 2025-11-22 103734" src="https://github.com/user-attachments/assets/75cc55cd-e374-4814-87fe-8fbd8737df45" />

* Après modification je réessaie de ping Google
### Capture d'écran :
<img width="819" height="583" alt="Capture d&#39;écran 2025-11-22 103756" src="https://github.com/user-attachments/assets/d818e73f-4e84-4647-b77a-ff9a0034c2d5" />


