## Choix de la stack
### Partie Front : Angular
Angular est un framework à part entière et fournit donc nativement tout le nécessaire pour produire une application complète avec une configuration standard :
* Configuration de build et d'optimisation complète.
* Module d'animations.
* Module de "routing".
* Module de formulaires.
* Debug.
* Tests unitaires et end-to-end.<br>
Avec Angular, la majorité des applications ont la même structure de projet et la même "stack" d'outils.<br>
Les applications Angular sont donc homogènes. Dans la plupart des cas, les problèmes de compatibilité de dépendances sont évités et l'on tombe donc plus rarement sur des "cas particuliers".<br>
Angular profite de la rigueur et flexibilité du langage TypeScript.<br>
Angular fournit nativement le nécessaire pour produire des Progressive Web Apps.
On peut donc rapidement produire des applications webs donnant l'illusion d'une application native tout en restant résilient aux problèmes de connexion.<br>
Angular fournit des couches d'abstraction à tous les niveaux. Cela évite par exemple de manipuler directement le DOM.<br>
Angular permet de mieux séparer les responsabilités avec une approche MVC (Model / View / Controller) et l'injection de dépendances.<br>
Angular dispose d'un ecosystème très riche et d'une large communauté d'utilisateurs.<br>
Angular fournit tous les outils nécessaires pour faciliter l'implémentation des tests unitaires et de tests e2e.<br>
Angular impose une approche mieux structurée à base de composants et une façon plus clair d'échanger les données entre les composants.<br>
Angular encourage une implémentation générique ("framework agnostic") permettant de réutiliser plus facilement du code <br>
Angular est un framework très déclaratif qui permet de mieux comprendre le fonctionnement de l'application avant son exécution permettant alors d'optimiser la construction de l'application.<br>
Au fil des mises à jour d'Angular, nous obtenons donc des applications de plus en plus performantes sans changer le code ou en éliminant les usages dépréciés.

## Partie Back : Java
Java est un langage hautement portable, car il doit être exécuté via une machine virtuelle Java (JVM) compatible multiplate-forme. De plus, le système d’exploitation des applications Android s’exécute dans un environnement de langage Java.<br>
Java a été conçu pour être relativement convivial pour les débutants.C'est un langage de haut niveau, ce qui signifie qu'il résume la plupart des détails complexes tels que la gestion de la mémoire, etc. Ainsi, vous pouvez vous concentrer sur la programmation.<br>
Java est un langage statiquement typé. Le votre code étante vérifié pour détecter les erreurs avant de pouvoir être intégré dans une application, les erreurs sont ainsi plus faciles à localiser. De plus, étant donné que les langages à types statiques sont également plus stricts avec les définitions, il y aura moins d'erreure inattendues, ce qui signifie que le code sera plus facile à gérer à mesure qu’il grandit en taille et en complexité.<br>
En tant que langage à typage statique, Java est plus rapide que les langages à typage dynamique. Lorsque l’application est en cours d’exécution, il n'est utilisé que les ressources strictements nécessaire d'où un gain de performance.
Les versions actuelle de Java sont plus performants grâce aux compilateurs JIT (juste à temps) matures et aux JVM améliorées, car les performances peuvent être optimisées en temps réel pour aider un programme Java à fonctionner plus rapidement. Ceci est très utile lorsque l'application grossit ou doit gérer davantage de processus.<br>
La taille de la communauté est importante car plus une communauté de langage de programmation est large, plus vous aurez de 
Java possède une énorme communauté pour le développement Web et le développement Android, ce qui augmente les chances d’obtenir un soutien rapide et pertinant.

## Partie BDD
Il sera utilisé un SGBDR Sql pour la partie users. En effet, la structure basée sur un schéma prédéfini composé de tables est plus adaptée et plus performante à une gestion CRUD des données.<br>
Pour la partie gestion des fichiers on utilisera MongoDb, un SGBD NoSql. En effet, une collection d'objet, repésentée par une paire clé, valeur est tout à fait adapté ca type de gestion de données. les données seront juste référencées et stockées et aucune modification ne sera faite sur celle-ci.