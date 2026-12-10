Q1. Que contient la configuration générée aux lignes listen et proxy_pass ? Pourquoi $proxy_host n'a pas été remplacé ?
listen 80; et proxy_pass http://api:3000;. $proxy_host n'a pas été remplacé parce que seules les variables d'environnement définies dans le conteneur sont remplacées

Q2. À quoi servent les valeurs par défaut du Dockerfile ? Que se passerait-il sans elles dans le job e2e ?
Elles permettent à l'image de marcher sans configuration avec docker compose et dans la CI, sans elles listen et proxy_pass seraient vides

Q3. Pourquoi un utilisateur dédié ? Pourquoi ce n'est pas suffisant s'il est dans le groupe docker ?
Pour limiter les dégâts d'une erreur le runner n'a pas accès à mon compte ni à sudo mais le groupe docker donne en pratique les droits root

Q4. Comment le runner reçoit-il les jobs sans port ouvert ?
C'est lui qui interroge GitHub en continu, par une connexion HTTPS sortante

Q5. Quelle version affiche le pied de page du staging ? À quel commit correspond-elle ?
Le pied de page affiche sha-a0cea76. Elle correspond au dernier commit de main

Q6. Après la seconde fusion, les tâches sont-elles toujours là ? Pourquoi ?
Oui,, elles sont dans le volume devboard-data, le déploiement recrée les conteneurs mais garde le volume

Q7. Pourquoi vérifier la version avec curl après docker compose up --wait ?
--wait vérifie seulement que les conteneurs sont en bonne santé, curl vérifie que c'est bien la nouvelle version qui répond et pas l'ancienne

Q8. Pourquoi créer les services avec le tag main, et non 1.0.0 ?
Parce que l'image front 1.0.0 contient encore l'adresse http://api:3000 en dur et le port 80

Q9. Pourquoi PORT = 10000 sur les deux services ? Comment le front en tient-il compte ?
Render envoie le trafic sur le port 10000, le front l'utilise grâce au modèle nginx

Q10. Les tâches créées avant la v1.1.0 sont-elles toujours là ? Pourquoi ? Que faudrait-il ?
Non. Sur l'offre gratuite de Render le disque n'est pas conservé, il faudrait un disque persistant ou une base de données

Q11. Durée du retour arrière comparée à la v1.2.0 ? Pourquoi ? Pourquoi publier 1.2.1 plutôt qu'une 1.2.0 corrigée ?
Retour arrière 11s. Publication de la v1.2.0 2m14. Le retour arrière est plus rapide parce qu'il ne reconstruit ni ne scanne rien, on publie 1.2.1 parce qu'une version publiée ne change jamais

Q12. Un retour arrière vers la 1.0.0 fonctionnerait-il ?
Non, l'image front 1.0.0 date d'avant la partie 1