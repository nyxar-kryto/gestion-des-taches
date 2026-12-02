# INTERFACES ET CONTRATS

## 1. HTML et JavaScript (Membre 1 vers Membre 2)

Identifiants HTML stables :

Id                      Élément 

task-form               formulaire d'ajout et de modification 
task-title              champ titre (obligatoire) 
task-description        champ description (facultatif)
task-list               conteneur des cartes de tâches
task-filters            conteneur des boutons de filtre

Valeurs de filtre : all, pending, completed.

## 2. JavaScript et PHP (Membre 2 et Membre 3)

Tous les échanges sont en JSON.

Action          Méthode     URL                   Corps envoyé              Succès

Lister              GET     /api/tasks.php        aucun                200 + tableau de tâches
Ajouter             POST    /api/tasks.php       {title, description}  201 + tâche créée
Modifier            PUT     /api/task.php?id=ID  {title, description}  200 + tâche modifiée 
Changer le statut   PATCH   /api/task.php?id=ID  {status}              200 + tâche modifiée 
Supprimer           DELETE  /api/task.php?id=ID   aucun                200 + {"message": ".."}

## 3. Format d'une tâche

```json
{
  "id": "identifiant-unique",
  "title": "Texte obligatoire",
  "description": "Texte facultatif",
  "status": "pending",
  "created_at": "2026-12-02T10:00:00+00:00",
  "updated_at": "2026-12-02T10:00:00+00:00"
}
```

Statuts autorisés : pending (en cours), completed (terminée).

## 4. Erreurs

Format : {"error": "message lisible"}

Code     Cas

400      titre vide, statut invalide, JSON invalide 
404      tâche introuvable 
405      méthode non autorisée 
500      erreur serveur (lecture ou écriture du fichier) 

## 5. PHP et Docker (Membre 3 et Membre 4)

- Chemin logique du stockage : storage/tasks.json
- Docker garantit que PHP peut lire et écrire ce fichier
- Un volume persistant conserve les données après l'arrêt du conteneur
- Aucun autre stockage, aucune base de données
- Le dossier storage/ n'est jamais accessible directement depuis le navigateur