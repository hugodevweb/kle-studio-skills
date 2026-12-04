# Skills Claude de Kle Studio

Des skills gratuits pour les conciergeries et les hôtes de location courte durée, proposés par [Kle Studio](https://kle.studio), le logiciel des conciergeries.

Un skill est un dossier d'instructions que Claude charge quand la tâche s'y prête : il lui apprend une méthode de travail, ici celle d'une conciergerie.

## Les skills

| Skill | Ce qu'il fait |
| --- | --- |
| [`redaction-annonce-location`](redaction-annonce-location/SKILL.md) | Rédige ou réécrit une annonce Airbnb, Booking.com ou de site direct à partir de la fiche du logement : titres dans la limite de la plateforme, description, règles, traductions, et la liste de ce qui manque. Rien d'inventé. |

## Installer un skill

### Dans claude.ai ou l'appli Claude

1. Téléchargez ce dépôt (bouton « Code », puis « Download ZIP ») et gardez le dossier `redaction-annonce-location`.
2. Compressez ce dossier seul en un fichier zip.
3. Vérifiez que l'exécution de code est activée (Settings, Capabilities, « Code execution and file creation »).
4. Customize, Skills, « + », « Create skill », « Upload a skill », et choisissez le zip.

Puis demandez : « Rédige l'annonce de mon appartement à Lyon », avec la fiche du logement ([modèle](redaction-annonce-location/fiche-logement.md)).

### Dans Claude Code

Copiez le dossier `redaction-annonce-location` dans `~/.claude/skills/`.

Le format suit la spécification des Agent Skills : un dossier avec un fichier `SKILL.md`.

## Ce que le skill ne fait pas

Il rédige un brouillon : il ne publie rien sur Airbnb ni sur Booking.com et ne se connecte à aucun compte. L'hôte relit l'annonce, vérifie chaque fait et la colle lui-même.

## Licence

MIT : utilisez-le, modifiez-le, partagez-le.
