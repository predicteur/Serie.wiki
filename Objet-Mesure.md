# Objet Mesure
L'objet Mesure se compose de la liste des données qui définissent une mesure.

## Principe de representation
L'objet Mesure est composé des attributs suivants :
* **Nom :** Chaine de caractères (nom de la mesure)
* liste d'objets Serie definie par
   * **Series :** liste des objets Serie
   * **NbSer :** Nombre d'objets Serie de la liste
   * **LenSer :** Nombre de valeurs qui composent les Serie de la liste
* liste des attributs (String) définis par
   * **Strs :** liste de String
   * **NameStrs :** liste de String (nom de chaque String)
   * **NbStr :** Nombre des attributs de type String
* liste des attributs (Float) définis par
   * **Atts :** liste de Float
   * **NameAtts :** liste de String (nom de chaque Float)
   * **NbAtt :** Nombre des attributs de type Float

## Fonctions de création et de lecture
* **constructeur :** Plusieurs modes de création sont possibles
    * Mesure vide
    * Mesure avec le nombre et longueur des données mais sans les noms
    * Mesure complète (avec nombre, longueur et noms)

* **operateurs :** L'opérateur [] est utilisé pour accéder aux valeurs de la série

* **mise à jour :** Les fonctions sont les suivantes :
    * **refresh()**: Ajoute une nouvelle valeur à toutes les Serie et supprime la dernière
    * **init()** : initialisation des noms et valeurs
    * **initNoms()**: initialisation des noms 
    * **initSeries()** : initialisation de la liste des valeurs des séries
    * **setVal()**: initialisation des valeurs des attributs string et float
    
* **consultation :** Les fonctions sont les suivantes :
    * **getString()**: valeur de l'attribut string
    * **getFloat()**: valeur de l'attribut float
    * **getNom()**: nom des series

## Fonctions d'analyse d'une Mesure
* **pr()**: affichage de la Mesure
* **json()**: affichage de la Mesure au format Json

## Utilisation
Voir les exemples donnés sur l'utilisation de l'objet Mesure.