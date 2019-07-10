![Image de l'application](https://raw.githubusercontent.com/DesignGreg/Projet8-OpenClassRooms/master/Documentations%20-%20%C3%A9tape%204/Doc%20utilisateur/assets/Screenshot%2001.jpg)

Cette application permet à l'utilisateur de créer des tâches les unes à la suite des autres (ToDo List), de les modifier, de les marquer comme complétées, et de les supprimer.

C'est une application simple et rapide réalisée avec JavaScript Vanilla.

Cette documentation technique destinée aux développeurs ([_ici pour la documentation utilisateur_](https://github.com/DesignGreg/Projet8-OpenClassRooms/blob/master/Documentations%20-%20%C3%A9tape%204/Doc%20utilisateur/Documentation%20utilisateur.pdf)) vous permettra de vous approprier le code afin de modifier ou d'améliorer l'application actuelle.

## Présentation rapide des différents fichiers

### 1. [App.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/1.-app.js)

```
/*global app, $on */
(function () {
	'use strict';

	/**
	 * Sets up a brand new Todo list.
	 *
	 * @param {string} name The name of your new to do list.
	 */
	function Todo(name) {
		this.storage = new app.Store(name);
		this.model = new app.Model(this.storage);
		this.template = new app.Template();
		this.view = new app.View(this.template);
		this.controller = new app.Controller(this.model, this.view);
	}

	var todo = new Todo('todos-vanillajs');

	function setView() {
		todo.controller.setView(document.location.hash);
	}
	$on(window, 'load', setView);
	$on(window, 'hashchange', setView);
})();
```

Le code de chaque fichier est inclut au sein d'une fonction IIFE, ainsi le code est propre à chaque fichier et non global.

&#x1F4D8; _App.js utilise les autres fichiers à la manière d'une application Vue._
_Le code visible ici montre l'architecture globale de l'application._

### 2. [Controller.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/2.-controller.js)

```
this.controller = new app.Controller(this.model, this.view);
```

&#x1F4D8; _Logique métier et intermédiaire entre l'interface utilisateur (View.js) et la structure des données (Model.js)._

### 3. [Helpers.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/3.-helpers.js)

&#x1F4D8; _Contient quelques fonctions helpers utilisées dans View.js._

### 4. [Model.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/4.-model.js)

```
this.model = new app.Model(this.storage);
```

&#x1F4D8; _C'est la structure des données, appelle le système de persistance/stockage, ici Store.js._

### 5. [Store.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/5.-store.js)

&#x1F4D8; _Store.js s'occupe de la sauvegarde des tâches (item) qui ajoutées dans le localStorage du navigateur._

### 6. [Template.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/6.-template.js)

&#x1F4D8; _Contient les fonctions qui génèrent le template HTML pour l'application, et est utilisé par View.js_

### 7. [View.js](https://github.com/DesignGreg/Projet8-OpenClassRooms/wiki/7.-view.js)

```
this.view = new app.View(this.template);
```

&#x1F4D8; _View.js gère l'interface utilisateur et le rendu des actions effectuées._

## Schémas expliquant le fonctionnement des actions principales

**[Les schémas sont disponibles ici.](https://github.com/DesignGreg/Projet8-OpenClassRooms/tree/master/Documentations%20-%20%C3%A9tape%204/Doc%20technique%20-%20sch%C3%A9mas)**

![Ajout d'un item](https://raw.githubusercontent.com/DesignGreg/Projet8-OpenClassRooms/master/Documentations%20-%20%C3%A9tape%204/Doc%20technique%20-%20sch%C3%A9mas/Ajout%20d'un%20item.jpg)  
  
***

![Modification d'un item](https://raw.githubusercontent.com/DesignGreg/Projet8-OpenClassRooms/master/Documentations%20-%20%C3%A9tape%204/Doc%20technique%20-%20sch%C3%A9mas/Modification%20d'un%20item.jpg)   
  
***

![Suppression d'un item](https://raw.githubusercontent.com/DesignGreg/Projet8-OpenClassRooms/master/Documentations%20-%20%C3%A9tape%204/Doc%20technique%20-%20sch%C3%A9mas/Suppression%20d'un%20item.jpg)
  
***

![Affichage des items](https://raw.githubusercontent.com/DesignGreg/Projet8-OpenClassRooms/master/Documentations%20-%20%C3%A9tape%204/Doc%20technique%20-%20sch%C3%A9mas/Affichage%20des%20items.jpg)