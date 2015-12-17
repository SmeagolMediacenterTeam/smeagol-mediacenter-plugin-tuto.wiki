# Créer un plugin de base 

## Fichier plugin.json

Le fichier descriptif de votre plugin. On l'appel aussi le fichier metaInfos.

```json
{
	"id":"TutoPlugin",
	"name":"Nom de Tuto",
	"version": "1.0.0",
	"authors": [ "SmeagolWorms4" ],
	"main":"TutoPlugin"
}
```

* **id** : l'identifiant unique du plugin (deux plugin ne doivents pas avoir le même id.
* **name**: Nom du plugin
* **version**: Numéro de version du plugin (MAGEUR,MINOR,BUILD)
* **main**: Class plugin à instancier

## Fichier TutoPlugin.js

La classe principale de votre plugin.

```javascript
GollumJS.NS(function() {

    this.TutoPlugin = new GollumJS.Class({

        Extends: Server.Plugin,

        enable: function (done) {
            console.log("Enable Tuto plugin"); // Activation du plugin Tuto

            // Must be call on the end enable process
            // Doit être appelé à la fin de l'execution de l'activation
            done();
        },

        disable: function (done) {
            console.log("Disable Tuto plugin"); // Activation du plugin Tuto

            // Must be call on the end disable process
            // Doit être appelé à la fin de l'execution de la desactivation
            done();
        }

    });

});
```

Les méthodes à surcharger possibles sont:
* **beforeProcessEnable**:  Appelé avant chaque activation de plugin.
* **enable**: Appelé à l'activation du plugin.
* **afterProcessEnable**:  Appelé après chaque activation de plugin.
* **beforeProcesDisable**:  Appelé avant chaque désactivation de plugin.
* **disable**: Appelé à la désactivation du plugin.
* **afterProcessDisable**:  Appelé après chaque désactivation de plugin.


## Fichier include.json

Fichier contenant liste des fichiers JS à charger avec le plugin. Pour le moment juste TutoPlugin.js

```json
[
	"TutoPlugin.js"
]
```

## Exemple complet ##

https://github.com/SmeagolMediacenterTeam/smeagol-mediacenter-plugin-tuto/tree/master/MinimalPlugin
