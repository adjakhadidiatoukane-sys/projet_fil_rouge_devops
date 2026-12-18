# Preuves : déploiement Kubernetes par Jenkins

## Environnement utilisé

| Élément | Valeur |
|---|---|
| Cluster | kind, cluster `fil-rouge`, 1 nœud `fil-rouge-control-plane` |
| Version Kubernetes | v1.37.0 |
| kubectl | v1.36.1 |
| Jenkins | 2.580.3 (local, port 8081) |
| Docker | 29.9.3 (Docker Desktop) |
| Registre | Docker Hub, utilisateur `adjakkane` |
| Namespace | `fil-rouge` |

## Build réussi

- Job : `fil-rouge-pipeline`
- Build réussi : **#1**, le 16 décembre 2026 à 22:37, durée 2 min 37 s
- Résultat : `Finished: SUCCESS`, toutes les étapes en vert (construction, publication, application des manifestes, attente des déploiements, smoke test)

Captures :

- Étapes du pipeline : ![Stages du build 1](images/build1-stages.png)
- Console avec la notification de succès : ![Console du build 1](images/build1-console-succes.png)

## Images publiées

| Image | Tag (numéro de build) |
|---|---|
| `adjakkane/fil-rouge-backend` | `1` |
| `adjakkane/fil-rouge-frontend` | `1` |

Les deux dépôts Docker Hub sont publics, donc le cluster peut tirer les images sans identifiants. Les Deployments utilisent bien ces images après l'étape « Mise à jour des images ».

## Ressources observées après le build #1

`kubectl get pods,pvc -n fil-rouge` :

```
NAME                           READY   STATUS    RESTARTS   AGE
pod/backend-567b97c89c-jgg4s   1/1     Running   0          18m
pod/backend-567b97c89c-nt277   1/1     Running   0          18m
pod/db-0                       1/1     Running   0          18m
pod/frontend-667d8d6b9-th7tm   1/1     Running   0          18m
pod/frontend-667d8d6b9-zgtwb   1/1     Running   0          18m

NAME                              STATUS   VOLUME        CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/data-db-0   Bound    pvc-8c69...   1Gi        RWO            standard
```

`kubectl get deployment -n fil-rouge -o wide` :

```
NAME       READY   UP-TO-DATE   AVAILABLE   CONTAINERS   IMAGES
backend    2/2     2            2           backend      adjakkane/fil-rouge-backend:1
frontend   2/2     2            2           frontend     adjakkane/fil-rouge-frontend:1
```

- 2 Pods `backend`, 2 Pods `frontend`, 1 Pod `db-0` (StatefulSet)
- Volume persistant `data-db-0` en `Bound` (1 Gi)
- Services : `backend` (5000), `frontend` (80), `db` (headless, 5432)

## Vérifications

- Le smoke test du pipeline interroge `http://backend:5000/api/health`, `http://frontend/` et `http://frontend/api/health` depuis un Pod temporaire. Il a réussi dans le build #1 (réponse `{"status":"ok"}`).
- Test manuel équivalent, avant le pipeline : `{"status":"ok"}` obtenu pour le backend et pour le frontend (qui relaie vers le backend).
- Attente du déploiement : `kubectl rollout status` avec un délai de 180 s ; au-delà, l'étape échoue et le pipeline s'arrête.

## Notification d'échec

Le build #2 a échoué dès l'étape de récupération du code (GitHub injoignable depuis le poste : `Failed to connect to github.com:443`). Le pipeline s'est arrêté immédiatement, aucune étape de publication ni de déploiement n'a été exécutée, et la notification d'échec a été envoyée.

Message reçu par email : ![Email d'échec du build 2](images/build2-mail-echec.png)

```
Job : fil-rouge-pipeline
Build : #2
Résultat : ÉCHEC
Détails : http://localhost:8081/job/fil-rouge-pipeline/2/
```

## Limites connues

- Au moment du build #1, le serveur SMTP n'était pas encore configuré : la notification de succès a été vérifiée dans la console Jenkins (voir capture). La configuration email a été ajoutée ensuite, et c'est elle qui a envoyé le message d'échec du build #2.
- Les secrets sont absents du dépôt et des captures.
