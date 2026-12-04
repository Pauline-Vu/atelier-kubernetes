# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** VU Pauline
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Trois. Il y a un noeud server control plane et deux nœuds agents workers.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > Il montre un conteneur par noeud. Dans k3d, un nœud est donc un conteneur Docker qui exécute k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande a crée un objet pod, un objet deployment et un objet replicaset.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >l'ancien pod s'est arrêté (Terminating vers Completed) et un nouveau pod a démarré (Running) car le replicaset garde toujours 1 pod actif et recrée automatiquement celui qui manque.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non il n'a pas survécu car la modification a été faite directement dans le système de fichiers temporaire du conteneur (tmp). Quand le pod est supprimé, ce conteneur est détruit et remplacé par un nouveau pod propre créé à partir de l'image nginx d'origine.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Parce que port-forward ouvre un tunnel direct vers le pod précis qui était actif

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée la ressource et échoue si elle existe déjà (approche impérative) et kubectl apply : crée la ressource si elle n'existe pas, ou la met à jour si elle existe déjà (approche déclarative).
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Il filtre les pods selon leurs labels afin de savoir vers quels pods le Service doit envoyer le trafic réseau. S'il ne correspond à aucun pod : le Service existe quand même et garde son IP/nom, mais n'a aucune cible. 

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-7bd745c459-fx4db   1/1     Running   0          8s    10.42.0.7   k3d-lab-agent-0    <none>           <none>
   site-7bd745c459-j4fvb   1/1     Running   0          8s    10.42.2.7   k3d-lab-server-0   <none>           <none>
   site-7bd745c459-vfb9j   1/1     Running   0          14m   10.42.1.6   k3d-lab-agent-1    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod avait le statut ImagePullBackOff avec la commande kubectl describe pod
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Oui, car on a plusieurs replicas.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://organic-spoon-9p6474q49jp3p5w6-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >On a retrouver avec kubectl get deploy mario -o yaml. Portainer et kubectl parlent tous les deux à l'API Server du control plane.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
