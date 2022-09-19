# Virtualisation

![ls](images/logosalad.png)

## Qu'est-ce que la virtualisation?
En termes simples, la virtualisation permet d'exécuter un système d'exploitation (appelé *invité*) à l'intérieur d'un autre système d'exploitation (qu'on nomme *hôte*), comme on le ferait avec un programme "ordinaire". 

Les systèmes d'exploitation (SE) sont, après tout, des logiciels à la base. Cependant ils se distinguent des logiciels ordinaires car ils servent (entre autres) à organiser l'utilisation des ressources matérielles d'un PC: par exemple, lorsque 3 applications ont besoin de lire des données sur le disque, c'est le SE qui leur donne accès à tour de rôle. Pour ce faire, les SE ont besoin d'avoir un accès direct aux ressources matérielles d'un PC. Mais lorsqu'on utilise un SE dans un contexte de virtualisation, c'est l'*hôte* qui a accès au matériel, pas l'*invité*. 

Les logiciels de virtualisation, comme *VMWare Workstation* mais aussi *VirtualBox*, *Parallels* (sur Mac) ou *KVM* (sur linux), servent à donner un accès "virtuel" aux ressources matérielles d'un système informatique: ainsi, les SE invités auront l'impression de parler directement aux composantes matérielles, mais en réalité elles parlent à des composantes matérielles virtualisées par le logiciel. Par exemple, le disque dur d'une machine virtuelle *Windows* invitée sera en réalité un fichier de 20 Go sur le système d'exploitation hôte.

Les usages de la virtualisation sont très nombreux, par exemple:
+ Partager les ressources matérielles d'un système afin des les utiliser à leur maximum (et diminuer les côuts)
+ Tester des logiciels en les isolant du SE hôte
+ Vérifier le fonctionnement d'un programme sur différentes plateformes
+ Faciliter la maintenance des systèmes informatiques

