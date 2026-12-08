Q1. Dans l'onglet Actions, comment les jobs api et front sont-ils disposés sur le graphe de l'exécution ? Pourquoi ?
Côte à côte car aucun des deux n'a de needs

Q2. Relevez la couverture globale des lignes et celle des branches. Pourquoi celle des branches est-elle nettement plus basse ?
Lignes 94,33 % et branches 69,56 % et parce que la couverture des branches demande que chaque condition soit testée dans les deux sens

Q3. Dans le rapport HTML, trouvez la ligne rouge de app.js. Quel cas n'est jamais testé ? Quel test faudrait-il écrire ?
La ligne 42 de la route DELETE. On ne teste jamais la suppression d'une tâche qui n'existe pas zr il faudrait un test qui envoie DELETE /api/tasks/inconnu et vérifie que la réponse est 404

Q4. Quel message avez-vous obtenu avec le seuil à 75 ? Quel code de sortie ? Que se passera-t-il dans le pipeline si la couverture passe sous un seuil ?
Message : « ERROR: Coverage for branches (69.56%) does not meet global threshold (75%) ». Code de sortie 1 et dans le pipeline si l'étape échoue le job passe au rouge et les jobs suivants ne s'exécutent pas

Q5. Pourquoi l'étape de publication porte-t-elle if: always() ? À quoi sert retention-days: 7 ?
if: always() publie le rapport même si les tests ont échoué et retention-days: 7 supprime le rapport au bout de 7 jours pour ne pas garder les fichiers indéfiniment

Q6. Décrivez en une phrase ce que vérifie chacun des deux scénarios. Pourquoi le titre de la tâche créée contient-il Date.now() ?

Q7. Pourquoi le job e2e dépend-il des jobs api et front ? Que se passerait-il, en temps et en minutes de calcul, sans ce needs ?
Parce qu'il est lent. Sans needs il démarrerait en même temps que les autres

Q8. Lors de l'échec, quelles étapes du job e2e se sont exécutées après « Lancer Cypress » ? Expliquez pourquoi chacune s'est exécutée ou non.

Q9. Pourquoi règle-t-on le nombre d'approbations requises à 0, alors qu'en entreprise on en exige au moins une ?
Parce que je suis seul sur le projet et que GitHub ne permet pas d'approuver sa propre pull request

Q10. Après avoir créé la règle, vous renommez le job « API - lint et tests » en « API ». Que devient votre prochaine pull request ? Comment corriger ?
La PR reste bloquée, il faut modifier le ruleset pour remplacer l'ancien nom du check par le nouveau