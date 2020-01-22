# Welcome to the 3DePRINT wiki!
Un site web qui va permettre de déposer un fichier 3D (.STL) et de l'imprimer.
Le site aura une partie client et une partie gestion du site.
## Partie client
Le client devra créer un compte client pour avoir accès à son espace afin de déposer son fichier et de selectionner la matière et couleur de l'impression proposées. Il devra renseigner au minimum son adresse mail.
Un devis sera envoyé par mail et il aura la possibilité de le valider dans son espace client. Il devra renseigner son adresse et effectuer le paiement.
## Partie gestion
Liste des demandes affiché avec plusieurs status (A verifier, a quoter, a imprimer)
Les demandes reçues seront testées via une api externe pour verifier la validité du fichier 3D.
Si nok envoi d'un mail expliquant l'impossibilité d'impression.
Si ok réalisation du devis et envoi du mail.
Quand paiement effectuer, imprimer, archiver demande et préparer envoi (facture + BL)
## Choix de la stack
### Partie Front : Angular
Angular est un framework à part entière et fournit donc nativement tout le nécessaire pour produire une application complète avec une configuration standard :
* Configuration de build et d'optimisation complète.
* Module d'animations.
* Module de "routing".
* Module de formulaires.
* Debug.
* Tests unitaires et end-to-end.
Avec Angular, la majorité des applications ont la même structure de projet et la même "stack" d'outils.
Les applications Angular sont donc homogènes. Dans la plupart des cas, les problèmes de compatibilité de dépendances sont évités et l'on tombe donc plus rarement sur des "cas particuliers".
Angular profite de la rigueur et flexibilité du langage TypeScript.
Angular fournit nativement le nécessaire pour produire des Progressive Web Apps.
On peut donc rapidement produire des applications webs donnant l'illusion d'une application native tout en restant résilient aux problèmes de connexion.
Angular fournit des couches d'abstraction à tous les niveaux. Cela évite par exemple de manipuler directement le DOM.
Angular permet de mieux séparer les responsabilités avec une approche MVC (Model / View / Controller) et l'injection de dépendances.
Angular dispose d'un ecosystème très riche et d'une large communauté d'utilisateurs.
Angular fournit tous les outils nécessaires pour faciliter l'implémentation des tests unitaires et de tests e2e.
Angular impose une approche mieux structurée à base de composants et une façon plus clair d'échanger les données entre les composants.
Angular encourage une implémentation générique ("framework agnostic") permettant de réutiliser plus facilement du code Angular dans d'autres contextes.
Angular est un framework très déclaratif qui permet de mieux comprendre le fonctionnement de l'application avant son exécution permettant alors d'optimiser la construction de l'application.
Au fil des mises à jour d'Angular, nous obtenons donc des applications de plus en plus performantes sans changer le code ou en éliminant les usages dépréciés.

