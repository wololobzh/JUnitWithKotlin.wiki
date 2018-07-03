Welcome to the JUnitWithKotlin wiki!

# Présentation

Les tests unitaires permettent de s'assurer du bon fonctionnement d'une unité de programme. Il est indispensable de mettre en place des tests unitaires tout au long du développement d'une application. 
JUnit est le célèbre Framework permettant de réaliser des tests unitaires. 

Par défaut, dans un projet Android, la librairie JUnit est présente dans le fichier de dépendances build.gradle :

```
dependencies {
//...
    testImplementation 'junit:junit:4.12'
//...
}
```

Un projet Android a par défaut trois dossiers dans le dossier src :
* Le dossier main contient les sources de l'application.
* Le dossier Test contient les tests unitaires pouvant être exécutés en local.
* Le dossier AndroidTest qui contient les tests unitaires devant être utilisés sur un appareil mobile ou un émulateur.

# Procédure

Pour créer une classe de test JUnit 4 de base, il est nécessaire de créer une classe Kotlin contenant une ou plusieurs fonctions de test. Les fonctions de test commencent par l'annotation @Test et contiennent les instructions permettant de vérifier une fonctionnalité unique.






