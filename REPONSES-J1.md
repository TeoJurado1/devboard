Q1. Quels sont les trois dossiers ou fichiers principaux du projet, et le rôle de chacun ?
Api, front et docker-compose
Q2. Lisez front/nginx.conf. Quand le navigateur demande /api/tasks, à qui nginx transmet-il la requête ? Et pour / ?
Il est transmis au conteneur de l’API et pour / il est servi directement par nginx
Q3. Que signifie l'état healthy affiché pour le service api ? Quelle ligne de docker-compose.yml le produit ?
healthy veut dire que l'API répond correctement à sa vérification de santé. La ligne test: ["CMD", "wget", "-qO-", "http://127.0.0.1:3000/api/health"]
Q4. Pourquoi le service front attend-il que l'API soit healthy avant de démarrer ?
Parce que le front a besoin de l'API pour fonctionner
Q5. Les tâches survivent à docker compose down mais pas à docker compose down -v. Pourquoi ?
Parce qu’avec -v ça supprime aussi le volume donc les données
Q6. Le fichier front/Dockerfile contient deux instructions FROM. À quoi sert la première étape, et que contient l'image finale ?
La première étape utilise Node pour compiler le front et l'image finale ne contient que nginx et les fichiers compilés
Q7. À l'étape 5, la version a changé sans toucher au code. Quel est l'intérêt de passer la configuration par des variables d'environnement ?
Pour changer la configuration sans modifier le code ni reconstruire l'image
Q8. Quelle différence entre npm ci et npm install ? Pourquoi npm ci convient-il mieux à un pipeline ?
npm install peut mettre à jour les versions des paquets et npm ci installe les versions du package-lock.json en partant de zéro
Parce que dans un pipeline on a toujours les mêmes versions et le même résultat
Q9. Quels codes de sortie avez-vous obtenus à l'étape 3 ? Comment un outil de CI s'en sert-il ?
Avec 0 elle continue et avec 1 elle s’arrête
Q10. Les tests de l'API (api/tests/) et ceux du front (front/tests/unit/) ne testent pas la même chose. Pour chacun, dites ce qui est testé et s'il s'agit de tests unitaires ou d'intégration.
Pour le api/tests/ il test les routes de l’API et ce sont des tests d’intégration.
Pour le front ils testent un composant Vue et ce sont des tests unitaires