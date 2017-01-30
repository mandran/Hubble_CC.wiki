Les fonctionnalités de la plateforme Hubble sont déclinées selon les fonctions attendues du système (automatisation des annotations et recherche de scénarios) et selon les trois types d'utilisateurs
**Fonctionnalités globales : **
<p>- décrire des scénarios,  les commenter et les noter par la communauté, avec une notion de score 
=> reprise des informations produites jusqu'à aujourd'hui => à destination d'une BD

<p>- chercher des scénarios par des types d'interrogations divers (full text, ...) 
=> maquettage et vision du catalogue de Mathieu 

<p>- les partager, les faire évoluer, la notion de fork 
=>problème du coté itératif du scénario d'analyse comment faire ? 

<p>- zoomer sur un scénario pour voir l'implémentation dans une plateforme concrète de dépots de données, de traitements et des plateformes d'Alexis (description abstraite des scénario d'analyse) et d'Ines (tableaux de bords) 
 
=> 


=> ML A mon avis, il faudrait faire des diagrammes de cas d’utilisation représentant toutes les fonctionnalités (ou cas d’utilisation). Là on rentre dans le coeur du sujet sur l'annotation automatique sans vraiment voir ce que l'on peut faire, qui sont les acteurs, et quels sont les rôles / droits, les différentes étapes. 
=> NM je les avais fait et on m a demandé de décrire les cas d'utilisation voir ci-dessous...je pense que l'on peut compléter la liste ci-dessous et ensuite on fera les schémas ... 

=> VL : je pense qu'il faut préciser l'action "Accéder aux annotations faites sur des scénarios d'analyses". En effet, il faut poivoir trouver les scénarios soit en cherchant de type d'analyse ("qualité de qcm"), soit en cherchant les données impliqués ("notes des apprenants"), soit le type de dispositif ("analyse sur moodle"), etc...

=> NM c'est bien ce qui est prévu


## Vision Globale
end user : Accéder à des scénarios d'analyse à destination de  ....

##Constitution de la base de données 
Lors de la première annotation d'un scénario, la base de données est remplie à partir de la sémantique affectée aux couleurs (p.ex : données, traitements, analyses ... ).  Lors de la seconde annotation, si des mots sont reconnus à partir de ce qui a été intégré lors de la 1ère annotation dans la BD, ils sont surlignés avec les couleurs correspondantes dans le nouveau texte. L'analyseur de données qui est en cours d'annotation valide les annotations du système. 

![](https://cloud.githubusercontent.com/assets/23455285/21484187/dbffdf5c-cb8e-11e6-8a74-3365d8daf4ed.png)

**=> fonctionnalités du système automatisation des annotations **
<p>1- Ajouter des annotations dans la BD, les données sont réparties selon les annotations => voir comment on fait avec la norme xapi
<p>2- Marquer des nouveaux scénarios d'analyse avec les données existantes dans la BD
<p>3- Annoter des anciens scénarios d'analyse avec les données existantes dans la BD
<p>4- Fournir un accès aux annotations structurées dans la BD pour pouvoir les modifier sous la forme d'un formulaire
<p>5- Faire un catalogue des scénarios d'analyse (prendre le travail de Romain et Mathieu)
<p>6- Lister les scénarios d'analyse extraction à partir des annotations (nuages de mots, co-occurrence des termes, proxémie)
<p> => exemple avec le verbe enseigner => 
<img src="https://cloud.githubusercontent.com/assets/23455285/21497944/b3b61fbc-cc28-11e6-899d-149c10415dea.png" width=400>

## Uses Cases

**=> "Chercheurs en EIAH"**
<p>1- Accéder aux annotations faites sur des scénarios d'analyses 
<P>2- Avoir accès à un catalogue de scénarios d'analyse 
<p>3- Pouvoir naviguer dans les annotations avec un outil de proxémie
<p>4- Pouvoir enrichir l'annotation des scénarios en fonction des compétences EIAH 
<p>5- Accéder aux données, aux codes, aux résultats 
<p>6- Evaluer les différentes composantes des scénarios déposés qualifier la pertinence, l'utilisabilité et la fiabilité
 
**=> "Enseignants-décideurs"**
<p>1- Accéder aux annotations faites sur des scénarios d'analyses 
<P>2- Avoir accès à un catalogue de scénarios d'analyse
<p>3- Pouvoir naviguer dans les annotations avec un outil de type 'proxémie'
<p>4- Evaluer les différentes composantes des scénarios déposés qualifier la pertinence, l'utilisabilité et la fiabilité 




**=> "analyseurs de données"**
<p>1- Saisir en ligne sous forme de rapport  en texte libre un scénario d'analyse de données 
<p>2- Saisir l'information en texte libre dans un cadre pré-structuré avec 4 grandes rubriques : données initiales, pre-traitement opérés sur les données, analyse des données, résultats produits , limites de ces traitements 
<p>3- Annoter les informations rentrées en texte libre à l'aide de surligneurs de couleur => une sémantique par couleur => variables initiales, données initiales, pré-traitement opérés sur les données, analyse des données, résultats produits , limites de ces traitements
<p>4- Accéder aux annotations faites sur ces analyses, les modifier, les supprimer 
<p>5- Accéder aux formulaires pré-remplis après l'annotation 
<p>6- Demander un droit d'accès aux annotations faites sur d'autres analyses
<p>7- Accéder aux annotations faites sur d'autres scénarios d'analyses 
<p>8- Valider les annotations faites par le système avec ce qu'il a appris des annotations précédentes
<p>9- Evaluer les différentes composantes des scénarios déposés (qualifier les données, les opérateurs et les scénarios)





