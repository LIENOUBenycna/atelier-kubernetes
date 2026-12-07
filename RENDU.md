# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :*LIENOU Benycna*
**Groupe :*RS1*

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >Trois noeuds : k3d-lab-agent-0, k3d-lab-agent-1 et k3d-lab-server-0. k3d-lab-server-0 est le control-plane (le noeud maître),et les deux autres sont des workers. 
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >Docker PS affiche 4 conteners :  k3d-lab-serverlb, k3d-lab-agent-1, k3d-lab-agent-0,  k3d-lab-server-0, à l'état up. 

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Un Deployment (deployment.apps/web) : l'objet de haut niveau qui définit la configuration souhaitée pour votre application (image Nginx).
   > Un ReplicaSet (replicaset.apps/web-...) : créé automatiquement par le Deployment pour garantir le maintien du nombre de réplicas demandés.
   > Un Pod (pod/web-...) : l'instance de conteneur en cours d'exécution qui héberge réellement le serveur web.
   > Un Service (service/web) : l'objet réseau interne qui fournit une adresse stable pour accéder au pod.
   > 
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Le pod initial a immédiatement disparu, et un nouveau pod a été recréé instantanément à sa place avec un suffixe de nom différent. Le tunnel (port-forward) s'est interrompu car il était attaché à l'ancien pod.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Le site ne répond plus (le port-forward est cassé car il était attaché directement à l'ancien pod qui vient d'être supprimé).
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le site ne répond plus (le port-forward est cassé car il était attaché directement à l'ancien pod qui vient d'être supprimé).

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create (Impératif) : Demande à Kubernetes de créer une ressource précise à partir d'un fichier ou d'une commande. Si la ressource existe déjà dans le cluster, la commande échoue et renvoie une erreur.
   >kubectl apply (Déclaratif) : Applique l'état désiré décrit dans le fichier de configuration (manifeste YAML). S'il n'existe pas, il le crée ; s'il existe déjà, il met à jour la configuration en faisant un rapprochement (merge) intelligent. C'est la base du fonctionnement en production (GitOps).
   >
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Il permet au Service de savoir exactement à quels Pods router le trafic réseau, en se basant sur leurs labels (par exemple, app: site).

Si aucun pod ne correspond : Le Service est bien créé, mais ses Endpoints restent vides (<none>). Le trafic envoyé vers le Service ne trouvera aucune cible et renverra une erreur de connexion (ex: page inaccessible ou erreur 503).

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
k3d-lab-agent-0, k3d-lab-agent-1, k3d-lab-agent-0, k3d-lab-agent-2
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Statut du pod : ErrImagePull ou ImagePullBackOff (car cette version de Nginx n'existe pas sur le registre de conteneurs).
Commande de diagnostic : kubectl describe pod <nom-du-pod> (la section Events en bas de la sortie indique clairement que le téléchargement de l'image a échoué).

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, Grâce au mécanisme de déploiement progressif (rolling update), Kubernetes ne supprime pas tous les anciens pods d'un coup. Les anciens réplicas fonctionnels (version précédente) continuent de tourner et de servir le trafic tant que les nouveaux réplicas avec l'image cassée ne sont pas prêts. Cela garantit une continuité de service.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
