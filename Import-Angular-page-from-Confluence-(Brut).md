Astuces

CTRL+SHIFT+M dans Confluence pour formatter du texte façon code

CTRL+SHIFT+P dans VS Code pour accéder à la recherche avancée des menus/options

CTRL+SHIFT+K pour supprimer une ligne dans VS code

SHIFT+ALT+F pour formater le fichier

Ctrl+P Quick Open, Go to File… 

 CTRL + SHIFT + F : Faire une recherche dans tous les fichiers 

Ctrl+, User Settings 

Ctrl+K Ctrl+S Keyboard Shortcuts

SHift+ALT + arrow down ou up : copy line (en-dessous ou au-dessus)

Configuration de la completion CSS ou SCSS ? 

https://code.visualstudio.com/docs/editor/intellisense

Après lequel choisir dans https://code.visualstudio.com/docs/languages/css   ?

je prends le premier et le plus téléchargé a priori… : https://marketplace.visualstudio.com/items?itemName=ecmel.vscode-html-css 

ne semble pas fonctionner pour mon cas

idem pour SCSS Intellisense…

j’essaie SCSS everywhere… : celui-là marche !! 

VS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=gencer.html-slim-scss-css-class-completion 

Completion Angular : 

Angular Language ServiceId: angular.ng-templateDescription: Editor services for Angular templatesVersion: 11.2.14Publisher: AngularVS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=Angular.ng-template  

Ressources

Livre Angular : Deviens un Ninja avec Angular    (https://ninja-squad.fr/projects#Angular ) 

prix libre

mises à jour gratuites avec les évolutions du langage 

3 formats fournis : epub, PDF et HTML  

versions Anglaise et Française fournies

de qualité ? (à lire mais bonne première impression) 

   (2 millions de vues)

Construction d’une application de shopping basique

why angular 

Module pattern

Prototype pattern

reusable code

more testable

clean structure

métaphore du port et d’un porte container pour expliquer Http endpoint, request et data

séparation de la partie presentation logic et de la partie Business Logic

Installation de node : execution du javascript ailleurs que dans le navigateur

npm : node packet manager 

angular cli : command line interface

npm install -g @angular/cli

vérification de l’installation : ng --version

création d’un premier projet : ng new hello-world

prend un certain temps (donwloads)

Visual studio comme éditeur

aller dans le répertoire créé 

$ pwd/c/Users/brien/Documents/Devs/angular/hello/hello-world

et taper : code .   

Ca lance Visual studio code avec le répertoire courant

Lancer l’application démo : ng serve

** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **

e2e ce sont les tests end-to-end pour notre application

question : cucumber et angular ? 

node_modules les librairies 

src source code

app module et component  : une appli a au moins 1 module et 1 component

assets : images etc…

environments : configuration settings pour différents 

index.html : très simple : c’est applicativement que le js et le css est rajouté ensuite

main.ts  : le main de notre application (starting point)la méthode main() étant ici bootstrapModule(AppModule)

polyfills.ts chargé avant app : import certains scripts pour le bon fonctionnement dans les navigateurs

.angular-cli.json : configuration d’angular cli (pas besoin d’y toucher

karma.conf.js : test runner for js (jasmine est mentionné dedans)

package.json :  IMPORTANT dependencies avec les versions 

définit aussi les scripts disponibles 

les librairies angular commencent avec @angular/<librairies>

il y a aussi des devDependencies (pas utiles pour le mode prod)

protractor.conf.js : plus disponible dans ma version d’Angular

README.MD : donne les consignes pour lancer différentes commandes : 

ng serveRun `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files

ng test

ng build

ng e2e

tsconfig.json : définit les propriétés pour la compilation du typescript (Transpilation en JS)

tslint.json : static analysis tool pour le typescript

21' : on ouvre ensuite : src/app/app.component.ts

on modifie le titre de l’appli : automatiquement remplacé (hot reload)

Le code source de la page: 

<body><app-root></app-root><script src="runtime.js" defer></script><script src="polyfills.js" defer></script><script src="styles.js" defer></script><script src="vendor.js" defer></script><script src="main.js" defer></script></body>

27' : Course structure: Essentials puis Advanced topics puis Final project

32' : Fundamental TS 

TS ajoute Strong typing, OO features, Compilation (et donc détection d’erreurs)

installation TS : npm install -g typescript  (je l’avais déjà)

tsc --version 

on crée un répertoire ts-hello et un fichier main.ts (code main.ts)

on peut le transpiler en js : tsc main.ts , ce qui génère un fichier main.js identique 

function log(message) {
    console.log(message);
}
var message = 'Hello World';
log(message);

pour exécuter le code : node main.js

Variables : var  (nearest function) ou let (uniquement dans le bloc)

il vaut mieux utiliser let  même si le transpilateur transforme en var dans le fichier js

let a; //→ type any;
let b: number; //→ type number; 
let c: string;
let d : any;
let e: number[] = [1,2,3];
let f: any[] [1, true, 'a', false];

enum Color {Red = 0, Green = 1, Blue = 2, Purple = 3};

let backgroundColor = Color.Red;

Type assertion : pour typer manuellement une variable de type any par ex.

let msg: any;
let endsWithC = (<string>msg).endsWith('c');
endsWithC = (msg as string).endsWith('c');

première erreur de transpilation: 

main.ts:36:31 - error TS2550: Property 'endsWith' does not exist on type 'string'. Do you need to change your target library? Trychanging the lib compiler option to 'es2015' or later.

36 let endsWithC = (<string>msg).endsWith('c');

→ tsc --target ES6 main.ts  

Lambda expression  ou Arrow function (51’15'')

let log1 = function(message)  {
    console.log(message);
    
}
//equivalent de log1
let doLog = (msg) => console.log(msg);

doLog('titi');

// s'il n'y a pas d'arguments dans la fonction
let doLog1 = () => console.log('default');

doLog1();

Interfaces

inline annotations et interfaces

quand on veut travailler avec qqch qui prend par ex 2 coordonnées x et y

let drawPoint= (x,y) => {
    //....
}
//inline annotation pour forcer l'argument à être du type attendu
let drawPoint= (point: {x: number, y:number}) => {
    //....
}
drawPoint({x:1,y:2});

//meilleure approche : utiliser une interface
interface Point {
  x: number,
  y: number
}
let drawPoint= (point: Point) => {
    //....
}


 

Classes (56’14'')

class Point {
    x: number;
    y: number;
    
    draw() {
      //..
      console.log('X : '+ this.x + ', Y : ' + this.y)
    }
    
    getDistance(another: Point) {
      //..
    }
}

let point: Point = new Point();
point.x=1;
point.y=2;
point.draw();

une classe regroupe des propriétés et des méthodes liées.

Un objet est une instance d’une classe

Objets (1:01:22)

 18h37

on peut ajouter un constructor, et avoir des paramètres optionnels

class Point {
    x: number;
    y: number;

    //x?: number -> x est optionnel
    constructor(x?: number, y?:number) {
      //..
    }
    
    draw() {
      //..
      console.log('X : '+ this.x + ', Y : ' + this.y)
    }
}

Access modifiers (1:08:22)

public (default) , private, protected

class Point {
    private x: number;
    private y: number;
    
    //x?: number -> x est optionnel
    constructor(x?: number, y?:number) {
      //..
    }
    
    draw() {
      //..
      console.log('X : '+ this.x + ', Y : ' + this.y)
    }
    
}

Access Modifiers in Constructor parameters

class Point {

    constructor(private x?: number, private y?:number) {
      //..
      this.x = x;
      this.y = y;
    }
    
    draw() {
      //..
      console.log('X : '+ this.x + ', Y : ' + this.y)
    }
    
    getX() {
      return this.x;
    }
    
    setX(value) {
      if ( value < 0) {
        throx new Error('value connot be less than 0 ');
      }
      this.x=value;
    }
}

Properties (1:12:58)

properties ressemble à un field mais c’est une méthode

class Point {
  //....

    get X() {
      return this.x;
    }
    
    set X(value) {
      if ( value < 0) {
        throx new Error('value connot be less than 0 ');
      }
      this.x=value;
    }
}

Modules (1:18:15)

Chaque fichier .ts est un module globalement

il s’agit de l’extraction de la classe Point dans un fichier point.ts

export class Point {

    constructor(private x?: number, private y?:number) {
      //..
      this.x = x;
      this.y = y;
    }
    
    draw() {
      //..
      console.log('X : '+ this.x + ', Y : ' + this.y)
    }
}

et pour l’importer ailleurs : 

import { Point } from ‘./point’;
let point: Point = new Point(1,2);
point.draw();

pour d’autres librairies ce sera plutôt

import { <name> } from ‘@angular/core’;

Angular Fundamentals (1:23:22)

Components 

Data + Html + logic

NavBar component, Course component, rating component,…

Modules 

Organisation des components ? 

Creating Component

il faut : 

créer le component

le register dans un module

add an element in an HTML Markup

Convention : courses.component.ts ou courses-form.component.ts

création sous app (le module app en fait ?)

Avec nécessité d’une déclaration particulière : 

import { Component } from '@angular/core'

@Component({
    selector: 'courses', // selector au sens HTML/CSS -> ici <courses></courses>
    // MAIS on aurait pu mettre 
    // <div class="courses"> -> ".courses" 
    // <div id="courses"> ->  "#courses"
    template: '<h2>Courses</h2>'
    // PARTOUT où il y aura <courses> , on affichera le template 
})
export class CoursesComponent {

}

puis il faut le déclarer dans le fichier app.module.ts

La complétion dans VS Code permet de rajouter les déclarations qui vont bien en rajoutant simplement dans declarations de @NgModule  CoursesComponent  (grâce en fait à une extension Auto import de VS Code)

import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent } from './app.component';
import { CoursesComponent } from './courses.component';

@NgModule({
  declarations: [
    AppComponent, 
    CoursesComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

en modifiant app.component.html et ajoutant un noeud <courses></courses> j’ai pu voir Courses apparaître à l'écran

Generate Components Using Angular CLI

+ simple que de tout faire à la main: 

ng g c course  (ng generate component course)

$ ng g c course
CREATE src/app/course/course.component.html (21 bytes)
CREATE src/app/course/course.component.spec.ts (626 bytes)
CREATE src/app/course/course.component.ts (275 bytes)
CREATE src/app/course/course.component.css (0 bytes)
UPDATE src/app/app.module.ts (471 bytes)

ce qui donne dans le fichier .ts

import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-course',
  templateUrl: './course.component.html',
  styleUrls: ['./course.component.css']
})
export class CourseComponent implements OnInit {

  constructor() { }

  ngOnInit(): void {
  }

}

Templates (1:41:40)

{{ title }} évalué à la volée ensuite 

@Component({
    selector: 'courses', // <div class="courses"> ".courses" // selector au sens CSS
    template: '<h2>{{ title }}</h2>'
})
export class CoursesComponent {
    title = "List of courses"
}

on peut ajouter des choses 

@Component({
    selector: 'courses', // <div class="courses"> ".courses" // selector au sens CSS
    template: '<h2>{{ "Title : " title }}</h2>'
})
export class CoursesComponent {
    title = "List of courses"
}

ou faire appel à une méthode  (interpolation)

@Component({
    selector: 'courses', // <div class="courses"> ".courses" // selector au sens CSS
    template: '<h2>{{ getTitle() }}</h2>'
})
export class CoursesComponent {
    title = "List of courses";

    getTitle() {
      return this.title;
    }
}

Directives (1:44:08)

arrêt à 19h32  

reprise  17h05

 IMPORTANT : le backtick character : ` (au lieu du ') : permet de mettre sur plusieurs lignes le template

IMPORTANT : les directives permettent de modifier le DOM 

SYNTAXE : elles doivent être préfixées par le * → Exemple : *ngFor 

@Component({
    selector: 'courses', // <div class="courses"> ".courses" // selector au sens CSS
    template: `
        <h2>{{ title }}</h2>
        <ul>
        <li *ngFor="let course of courses"></li>
        </ul>
    `
})
export class CoursesComponent {
    title = "List of courses";
    courses = ["course1", "course2", "course3"];
}

Services (1:47:34)

On pourrait faire l’appel http dans le component mais ce n’est pas conseillé  

pb notamment pour faire des tests unitaires

et aussi si on veut utiliser à plusieurs endroits CoursesComponent

C'est ici que les services interviennent

@Component({
    selector: 'courses', // <div class="courses"> ".courses" // selector au sens CSS
    template: `
        <h2>{{ title }}</h2>
        <ul>
            <li *ngFor="let course of courses">
                {{ course }}
            </li>
        </ul>
    `
})
export class CoursesComponent {
    title = "List of courses";
    courses = ["course1", "course2", "course3"];

    //logic for calling an HTTP service (pas le mieux!)
    // pb notamment pour faire des tests unitaires
    // et aussi si on veut utiliser à plusieurs endroits CoursesComponent
    // C'est ici que les services interviennent
}

Création d’un “service” avec la convention : courses.service.ts sous app

export class CoursesService {
    getCourses() {
        return ["course1", "course2", "course3"];
    }
}

et dans le component on verra pour appeler ce service dans le chapitre suivant

Au moins on a découpé les choses (ce qui facilitera notamment les tests unitaires).

Dependency injection (1:52:02)

constructor dans CoursesComponent

export class CoursesComponent {
    title = "List of courses";
    courses;

    constructor() {
        let service = new CoursesService();
        this.courses = service.getCourses();
    }
}

on obtient bien la même chose qu’avant : 

Pb : on a couplé notre component avec le CoursesService 

de même si on rajoute un argument dans CoursesService on va impacter CoursesComponent

On va donc déléguer à Angular la création d’un CoursesService de la manière suivante : 

    constructor(service: CoursesService) {
        this.courses = service.getCourses();
    }

Dans cette situation, ajouter un paramètre au constructeur de CoursesService n’aura pas d’incidence

Et dans les tests unitaires, on pourra passer une fake instance de CoursesServices

 on a découplé les 2 classes

Il reste maintenant à ce que Angular instancie un CoursesService : via dependency injection

On retourne alors dans le decorator @NgModule du fichier app.module.ts

providers → on doit register toutes les dépendances dont les components vont dépendre

 Ici : CoursesComponent dépend de CoursesService

Rque  Si on ne le fait pas : on a une page blanche et dans la console on a l’erreur 

ERROR NullInjectorError: R3InjectorError(AppModule)[CoursesService -> CoursesService -> CoursesService]: 
  NullInjectorError: No provider for CoursesService!
    at NullInjector.get (http://localhost:4200/vendor.js:22146:27)

@NgModule({
  declarations: [
    AppComponent, 
    CoursesComponent, CourseComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [
    CoursesService
  ],
  bootstrap: [AppComponent]
})

On a donc injecté la dépendance …  

Generating Services Using Angular CLI (1:59:22)

ng g s email   (pas besoin de mettre .service)

brien@DESKTOP-M92PFMG MINGW64 ~/Documents/Devs/angular/hello/hello-world (master)
$ ng g s email
CREATE src/app/email.service.spec.ts (352 bytes)
CREATE src/app/email.service.ts (134 bytes)

fin de la vidéo : 2:02:41

  17h46

Ce que je n’ai pas vu (Cf. Course Structure)

Essentials

Template-driven forms

Reactive forms

Consuming HTTP Services

Routing and navigation

Authentication and authorization

Deployment

Building real-time, serverless applications with Firebase

Advanced Topics

Animations

Angular Material

Redux

Unit Testing

Integration Testing

Final Project

   : 15$  : ca vaut le coup je pense…

Autres ressources

Mises à jour Angular : majeures tous les 6 mois avec 1 à 3 maj mineures. Et des correctifs chaque semaine

Concept/pattern  Redux ? (NgRX)

Animations ?

Accessibilité ? (ARIA enabled component)

La doc officielle : http://angular.io  

https://angular.io/guide/architecture 

Angular from scratch (A to Z) (Français 4h22min )

 

80k vues 

date du 23/07/2018

Pas découpé par chapitres  

ng new decouverte 

utilise du SCSS  

installation d’augury sous chrome  

Styles bootstrap utilisé pour un rendu simple et rapide

nmp new mon-projet-angular --style=scss --skip-tests=true

npm install bootstrap@3.3.7 --save  (--save pour l’ajouter au package.json du projet)

et ensuite dans .angular-cli.json angular.json il faut ajouter les styles bootstrap

"styles": [
              "node_modules/bootstrap/dist/css/bootstrap.min.css",
              "src/styles.scss"
            ],

Arrêt à 8’20   18h23

reprise  19h10

balise app-root → app.component.html + app.comonent.ts

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent {
  title = 'mon-projet-angular';
}

ng generate component appareil(ou ng g c appareil)

ensuite liaison des données

soit du code TS vers le template

soit du template vers le code (via des évènements)

ajout d’un nœud <app-appareil> dans la page d’accueil app.component.html 

Style boostrap : class="list-group-item"

utilisation de l’interpolation : 

<li class="list-group-item">
    <h4>Appareil : {{ appareilName }} </h4>
</li>

et dans le code

export class AppareilComponent implements OnInit {
  appareilName = 'Machine à laver';
 
  constructor() { }

  ngOnInit(): void {
  }
}

Property binding (liaison par propriété) 

 modification d’un élément du dom 

modification du AppComponent : ajout de la propriété isAuth

et du bouton “Tout allumer” qu’on va lier sur le disabled : 

<button class="btn btn-success" [disabled]="!isAuth">Tout allumer</button>

et le code pour changer la propriété au bout de 4 secondes (4000 ms) 

 code modifié par rapport à la vidéo…

export class AppComponent {
  title = 'mon-projet-angular';
  isAuth = false;

  constructor() {
    setTimeout(() => { this.isAuth = true; }, 4000);
  }

}

 19h48 - arrêt   (25’21 sur la vidéo)

 19h24 reprise

event Binding (26:20)

26’20 → on va regarder la liaison dans l’autre sens : régair à des évènements du DOM comme des clicks sur un bouton 

  <button class="btn btn-success" 
    [disabled]="!isAuth" 
    (click)="onAllumer()">Tout allumer</button>

par convention c’est onAllumer pour réagir à un évènement

et dans app.component.ts on traite juste un log dans la console :

onAllumer() {
  console.log("Tout Allumer");
}

Dans la console du Navigateur on voit apparaître “Tout Allumer”

pause :  19h32

Two-way bindings (29’09)

reprise :  6h45

il faut intégrer le forms module dans app.module.ts

import { FormsModule } from '@angular/forms'

et  ajouter FormsModule dans la liste des imports

Dans le template html de appareil, on rajoute un champ input.

Comme on lie à la fois la propriété (avec les []) et l'évènement (avec les ())

on aura la syntaxe [()]  autour de ngModel

<li class="list-group-item">
    <h4>Appareil : {{ appareilName  }} - Statut : {{getStatus()}}</h4>
    <input type="text" class="form-control" [(ngModel)]="appareilName"/>
</li>

Et quand on modifie l’input, le texte au-dessus est également modifié

Propriétés personnalisées (32')

 On peut créer des propriétés personnalilsées dans les composants plutôt que d’utiliser les propriétés HTML de base

Classe appareil.component.ts AVANT: 

import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-appareil',
  templateUrl: './appareil.component.html',
  styleUrls: ['./appareil.component.scss']
})
export class AppareilComponent implements OnInit {

  appareilName = 'Machine à laver';
  appareilStatus = 'éteint';

//..
}

APRES

import { Component, Input, OnInit } from '@angular/core';

@Component({
  selector: 'app-appareil',
  templateUrl: './appareil.component.html',
  styleUrls: ['./appareil.component.scss']
})
export class AppareilComponent implements OnInit {

  @Input() appareilName: string;
  appareilStatus = 'éteint';

//..

}


Et désormais dans app.component.html on peut écrire

  <app-appareil appareilName="Télé"></app-appareil>
  <app-appareil appareilName="HIFI"></app-appareil>
  <app-appareil appareilName="Lave-vaisselle"></app-appareil>

Mais on a spécifié en dur ces valeurs → on va les mettre en dynamique depuis des variables du app.component.ts

  appOne = "Télé";
  appTwo = "Hifi";
  appThree = "Lave-vaisselle";

et dans le html

  <app-appareil [appareilName]="appOne"></app-appareil>
  <app-appareil [appareilName]="appTwo"></app-appareil>
  <app-appareil [appareilName]="appThree"></app-appareil>

Même chose pour appareilStatus

appareilStatus = 'éteint';

devient

@Input() appareilStatus: string;

 Remarque : attention au simple quote ' qui entourait ‘éteint’ : c’est ainsi qu’on définit une chaîne de caractères en js  

On doit donc bien le remettre ainsi ci-après

<app-appareil [appareilName]="appOne" [appareilStatus]="'éteint'"></app-appareil>
  <app-appareil [appareilName]="appTwo" [appareilStatus]="'éteint'"></app-appareil>
  <app-appareil [appareilName]="appThree" [appareilStatus]="'éteint'"></app-appareil>

Directives (37')

pour structurer le document

Directives sont leus par Angular

Directives structurelles ou Directives  par attribut

Directives structurelles

elles modifient la structure du document

ngIf

on va afficher un carré rouge en fonction du statut de l’appareil

appareil.component.html

<li class="list-group-item">
    <div style="width:20px;height:20px;background-color: red;"
    *ngIf="appareilStatus === 'éteint'"></div>
    <h4>Appareil : {{ appareilName  }} - Statut : {{getStatus()}}</h4>
    <input type="text" class="form-control" [(ngModel)]="appareilName"/>
</li>

Résultat

Rque : la div n’est même pas présente pour l’appareil allumé

idéalement on devrait coder une méthode qui retourne le true ou false

ngFor

dans app.component.ts on définit un tableau

appareils = [
    {
      name: 'Télévision',
      status: 'éteint'
    },
    {
      name: 'Hifi',
      status: 'allumé'
    },
    {
      name: 'Lave-vaisselle',
      status: 'éteint'
    }
  ];

dans app.component.html

<div class="content" role="main">
  <h2>MES APPAREILS</h2>
  <ul class="list-group">
    <app-appareil *ngFor="let appareil of appareils"  
                  [appareilName]="appareil.name" 
                  [appareilStatus]="appareil.status"></app-appareil>
  </ul>
  <button class="btn btn-success" 
    [disabled]="!isAuth" 
    (click)="onAllumer()">Tout allumer</button>
</div>

On retrouve le même résultat que précédemment

Directives par attribut

permettent de modifier le comportement des component qui sont déjà dans le document

ngModel en est une.

on va voir ngStyle et ngClass (même s’il y en a d’autres bien évidemment)

ngStyle

on va modifier la couleur du texte d’un appareil selon son statut

on lie ngStyle donc on le met entre [] dans appareil.component.htmlet on spécifie la couleur à partir d’une méthode getColor() qu’on va ajouter dans notre appareil.component.ts

<h4 [ngStyle]="{color: getColor()}">Appareil : {{ appareilName  }} - Statut : {{getStatus()}}</h4>

getColor() {
    if (this.appareilStatus === 'allumé') {
      return 'green';
    } else if (this.appareilStatus === 'éteint') {
      return 'red';
    }
  }

ngClass

<li [ngClass]="{'list-group-item': true, 
                'list-group-item-success' : appareilStatus === 'allumé', 
                'list-group-item-danger' : appareilStatus === 'éteint' }">
    <div style="width:20px;height:20px;background-color: red;"
        *ngIf="appareilStatus === 'éteint'"></div>
    <h4 [ngStyle]="{color: getColor()}">Appareil : {{ appareilName  }} - Statut : {{getStatus()}}</h4>
    <input type="text" class="form-control" [(ngModel)]="appareilName"/>
</li>

Pipes (50')

pause :  7h44

reprise:  06h34

Données → transformation dans le pipe → affichage dans le DOM

intérêt : personnaliser l’affichage des données sans en modifier la nature

Exemple : avec un   lastUpdate = new Date();

si on affiche avec <p>mise à jour : {{lastUpdate }} </p>

on obtient : 

et si on utilise | date

<p>mise à jour : {{lastUpdate | date }} </p> on obtient alors

on peut mettre des paramètres : 

date: 'short'

date: 'dd-MMMM-yyyy'

etc… (cf.doc officielle)

on peut enchaîner les pipes 

{{lastUpdate |date: 'dd-MMMM-yyyy' | uppercase}}

 ATTENTION : l’ordre des pipes est important

Si on avait inversé les 2 pipes uppercase et date on aurait eu une erreur

pipe async 

on écrit ce code dans app.component.ts

 //écriture avec une Promise
  lastUpdate = new Promise((resolve, reject) => {
    setTimeout(() => {
      console.log("Async Work Complete");
      const date = new Date();
      resolve(date);
    }, 2000);
  });

on a dans la console un bug : 

core.js:6210 ERROR Error: InvalidPipeArgument: 'Unable to convert "[object Promise]" into a date' for pipe 'DatePipe'

Pour prendre en compte cela, il faut appliquer le pipe async avant le reste

<p>mise à jour : {{lastUpdate |async |date: 'dd-MMMM-yyyy' | uppercase}} </p>

et là ça marche !

FIN DE LA PREMIERE PARTIE

SECONDE PARTIE : enrichissement avec les services, le routing et RxJs (58’32)

pause :  07h05

reprise  22h33

Services

3 niveaux d’injection: 

app.module.ts : service disponible partout et 1 seule instance du service

app.component.ts : service pour tous les components et 1 seule instance du service

autre component : service pour dispo pour ce component et ses enfants et autant d’instances que de component

Création d’un dossier services et d’un fichier appareil.service.ts (par convention)

export class AppareilService { 
}

ajout dans app.module.ts dans la partie providers du AppareilService créé (import automatique avec VS Code) : c’est là qu’on injecte le service

providers: [
    AppareilService
  ],

Et dans app.component.ts 

import {AppareilService} from './services/appareil.service'; pour l’import

et dans le constructor

constructor(private appareilService: AppareilService) {
    setTimeout(() => { this.isAuth = true; }, 4000);
  }

On va déporter dans ce service la logique qui était ailleurs.

→ MAIS AVANT je fais une sauvegarde dans Github dans un nouveau repo angular1  

on place  le tableau appareils dans le service

on doit garder une déclaration dans app.component.ts

Comme il faut que le component aille chercher les données via une méthode dans le service, il faut implémenter la méthode ngOnInit  (depuis angular/core)

export class AppComponent implements OnInit {
...
ngOnInit() {
  this.appareils = this.appareilService.appareils;
}
...

On implémente les méthodes switchOnAll() et switchOffAll() dans le service qui change le status 

Dans app.component.html on crée un nouveau bouton pour tout éteindre qui appelera les méthode du app.component.ts  onEteindre() qui dans son corps fait appel à la méthode  switchOffAll() 

Désormais on peut tout éteindre ou tout allumer

Dans app.component.ts

onAllumer() {
  console.log("Tout Allumer");
  this.appareilService.switchOnAll();
}
onEteindre() {
  this.appareilService.switchOffAll();
}

et dans le service

switchOnAll() {
    for (let app of this.appareils) {
        app.status = 'allumé';
    }
}

switchOffAll() {
    for (let app of this.appareils) {
        app.status = 'éteint';
    }
}

et dans app.component.html

 <button class="btn btn-danger"  
    (click)="onEteindre()">Tout éteindre</button>

Maintenant on va voir comment faire communiquer les components entre eux

dans app.component.html, Angular permet de rajouter une variable i qui récupère l’index de la boucle for

   <app-appareil *ngFor="let appareil of appareils; let i=index"  
                  [appareilName]="appareil.name" 
                  [appareilStatus]="appareil.status"></app-appareil>

dans appareil.component.ts

  @Input() indexOfAppareil: number;

et en utilisant le property binding, on lie indexOfAppareil avec index de la boucle

<app-appareil *ngFor="let appareil of appareils; let i=index"  
                  [indexOfAppareil] = "i"
                  [appareilName]="appareil.name" 
                  [appareilStatus]="appareil.status"></app-appareil>

ajout de bouton ensuite pour éteindre ou allumer 1 seul composant

→ commit  1h15’29''

Angular → SPA : Single Page Application

les changements d’URL ne déclenchent pas un nouveau chargement de la page

mais qui modifient les components ou les données dans les components

et tout ceci grâce au routing

Actuellement notre application n’a qu’une seule view et elle est intégrée à app.component

→ pas possible de faire un routing correct avec ça

Création d’un nouveau component

ng g c auth

+ 1 component avec la view actuelle : ng g c appareil-view

on déplace ensuite ce qui est dans app.component.ts pour le loger dans appareil-view.component.ts

 attention au nettoyage et aux imports 

idem pour la partie html

Tout fonctionne comme avant.

commit   1h18’37''

Dans app.module on ajoute les routes : 

const appRoutes: Routes = [
  { path: 'appareils', component: AppareilViewComponent} 
]

ici on dit que tout ce qui est en /appareils doit charger AppareilViewComponent

Routes est une class de @angular/router

Et on ajoute les autres : 

const appRoutes: Routes = [
  { path: 'appareils', component: AppareilViewComponent},
  {path: 'auth', component: AuthComponent},
  {path: '', component: AppareilViewComponent}
]

Ici les routes sont créées mais pas intégrées à l’application

dans @NgModule dans imports il faut ajouter des choses

  imports: [
    BrowserModule,
    FormsModule, 
    RouterModule.forRoot(appRoutes)
  ],

ce qui dit (au RouterModule d’Angular) que toutes les routes qu’on veut enregistrer sont dans la constante appRoutes

Et pour faire afficher ces routes correctement , on utilise router-outlet

 <!--<app-appareil-view></app-appareil-view>--> 
  <router-outlet></router-outlet>

L’appli fonctionne et on peut tester les autres routes /auth et /appareils

(/nimportekoi → donne une erreur qui sera traité plus tard)

commit  1h22’20'

pause :  23h52

reprise :  16h50

Intégration de la navigation dans l’application

dans app.component.html

<nav class="navbar navbar-default">
  <div class="container-fluid">
    <ul class="nav navbar-nav">
      <li><a href="auth">Authentification</a></li>
      <li><a href="appareils">Appareils</a></li>
    </ul>
  </div>
</nav>

Mais tel qu'écrit ci-dessus, on a un rechargement de la page à chaque fois

Donc à la place du href, on utilise router-link

 mais ça ne fonctionne pas  

En fait la syntax a légèrement changé : c’est routerLink 

      <li><a routerLink="auth">Authentification</a></li>
      <li><a routerLink="appareils">Appareils</a></li>

Et il n’y a plus de rechargement de page.

et l’attribut routerLinkActive permet de surligner le menu

commit  1h26'00''

Ajout du service auth (1h26)

Création de AuthService

 Eclaircir pourquoi une promise sur signIn 

export class AuthService {

    isAuth = false;

    signIn()  {
        return new Promise (
            (resolve,reject) => {
                setTimeout(
                    () => {
                        this.isAuth=true;
                        resolve(true);  
                    }, 2000
                );
            }
        );
    }

    signOut() {
        this.isAuth=false;
    }
}

Il faut enregistrer le Service dans app.module.ts

et utiliser ce service dans notre AuthComponent

 avec 2 nouvelles méthodes.

utilisation du .then car on a codé une promise pour signIn

import { Component, OnInit } from '@angular/core';
import { AuthService } from '../services/auth.service';

@Component({
  selector: 'app-auth',
  templateUrl: './auth.component.html',
  styleUrls: ['./auth.component.scss']
})
export class AuthComponent implements OnInit {

  authStatus: boolean;
  
  constructor(private authService: AuthService) { }

  ngOnInit(): void {
    this.authStatus = this.authService.isAuth;
  }

onSignIn() {
  this.authService.signIn.then(
    () => {
      console.log('Connexion réussie');
      this.authStatus = this.authService.isAuth;
    }
  )

  onSignOUt() {
    this.authService.signOut();
    this.authStatus = this.authService.isAuth;
  }
}

}


Et ajout de boutons connexion et déconnexion dans auth.component.html

<h2>Authentification</h2>
<button class="btn btn-success" *ngIf="!authStatus" 
    (click)="onSignIn()">Se connecter</button>
<button class="btn btn-danger" *ngIf="authStatus" 
    (click)="onSignOut()">Se déconnecter</button>

Lorsqu’on clique sur le bouton, au bout de 2 secondes, il change en “Se déconnecter”

→ 

commit  1h33

Rque : git config --global core.autocrlf false

 Idée : au moment de la connexion rediriger l’utilisateur vers les appareils après la connexion

dans AuthComponent, ajout d'un Router dans le constructor

constructor(private authService: AuthService, private router: Router) { }
//...
console.log('Connexion réussie');
        this.router.navigate(['appareils']);

on est redirigé au bout de 2 secondes vers la “page” appareils

commit  1h34

Next Step - passage de paramètre au chgt de route (1h34)

idée : pouvoir cliquer sur la liste des appreils pour accéder à un détail d’appareil

création d’un component single-appareil

ng g c single-appareil

et ajout de la route vers cette page dans app.module

  {path: 'appareils/:id', component: SingleAppareilComponent},

 le  :id  va permettre d’exploiter ce fragment d’URL par le suite 

export class SingleAppareilComponent implements OnInit {

  name: string = 'Appareil';
  status: string = 'Status';

  constructor(private appareilService: AppareilService) { }

  ngOnInit(): void {
  }

}


<h2>{{ name}}</h2>
<p>Statut : {{status }}</p>
<a routerLink="/appareils">Retour à la liste</a>

A ce niveau la route fonctionne mais on n’affiche pas grand chose: 

http://localhost:4200/appareils/m

Pour récupérer le fragment :id, on injecte route: ActivatedRoute dans SingleAppareilComponent

Cet objet ActivatedRoute contient les informations de la route, y compris le paramètre id

  constructor(private appareilService: AppareilService,
    private route: ActivatedRoute) {
  }

  ngOnInit(): void {
    this.name = this.route.snapshot.params['id']
  }


ce qui permet d’afficher dans la page le paramètre

commit  1h39

on va modifier ensuite notre AppareilService pour ajouter des id et retourner l’objet appareil par son id

export class AppareilService {

  appareils = [
    {
      id: 1,
      name: 'Télévision',
      status: 'éteint'
    },
    {
      id: 2,
      name: 'Hifi',
      status: 'allumé'
    },
    {
      id: 3,
      name: 'Lave-vaisselle',
      status: 'éteint'
    }
  ];

getAppareilById(id: number) {
  const appareil = this.appareils.find(
    (appareilObject) => {
      return appareilObject.id === id;
    }
  )
  return appareil;
}
//....

Rque  : utilisation de la méthode find qui prend un predicate pour trouver l’objet correspondant à l’id

single-appareil.component.ts


  ngOnInit(): void {
    // this.name = this.route.snapshot.params['id'];
    const id = this.route.snapshot.params['id'];
    this.name = this.appareilService.getAppareilById(+id).name;
    this.status = this.appareilService.getAppareilById(+id).status;
  }

 ATTENTION au +id afin de le “caster” en string car c’est un number à la base…

et quand on utilise /2 l’URL on accède au deuxième appareil  

commit  1h43

Next step - rattacher les bons id d’appareils et ajouter un lien détail (1h43)

modifications de : 

appareil-view.component.html

<app-appareil *ngFor="let appareil of appareils; let i=index"  
                    [indexOfAppareil] = "i"
                    [appareilName]="appareil.name" 
                    [appareilStatus]="appareil.status"
                    [id]="appareil.id"></app-appareil>
 

appareil.component.ts

  @Input() id: number;

appareil.component.html

 <a [routerLink]="[id]">Détail</a>

 impression que le routerlink est en relatif ? 

 à creuser ces modifs pour bien cimenter l’utilisation du property binding, du @Input etc…

commit  1h45

Next step : Routing - La redirection (1h45)

  pause  18h45

reprise   17h15

Redirection en cas d’erreur de route (404)

ng c g four-o-four

 important de mettre le path ** à la fin dans app.module, car les routes sont lues dans l’ordre de déclaration  

//...  
 { path: 'not-found', component: FourOFourComponent},
  { path: '**', redirectTo: '/not-found'}

si on tape une route qui n’existe pas on est redirigé vers /not-found

commit  1h47

Next step : les Guards (1h47)

c’est un service qu’on va donc placer dans le dossier service

Création d’un auth-guard.service.ts

si l’utilisateur est authentifié, on l’autorise, et sinon on le redirige vers la page /auth

utilisation de CanActivate (qui s’importe depuis @anuglar/router) qui est une interface qui oblige un certain format : 

une méthode canActivate qui prend en paramètre 

route

state

et qui doit retourner 

soit un Observable<boolean> (rxjs/Observable)

soit un Promise<boolean> 

soit un boolean

 Pour injecter un service dans un autre Service, il faut ajouter le décorateur  @Injectable()  (d’angular/core)

Reste à l’ajouter notre service dans la ou les routes qu’on veut protéger  

et ne pas oublier de déclarer le service dans les providers

const appRoutes: Routes = [
  { path: 'appareils', canActivate: [AuthGuard], component: AppareilViewComponent },
  { path: 'appareils/:id', canActivate: [AuthGuard], component: SingleAppareilComponent },
  { path: 'auth', component: AuthComponent },
  { path: '', component: AppareilViewComponent },
  { path: 'not-found', component: FourOFourComponent },
  { path: '**', redirectTo: '/not-found' }
]
//....
providers: [
    AppareilService,
    AuthService,
    AuthGuard
  ],

Quand on accède aux routes /appareils, on est redirigé vers /auth tant qu’on ne s’est pas connecté

Commit  1h54

Apprendre à réagir aux évènements asynchrones - Observables, Subscription et Subjects (1h54)

Observable : un objet qui émet des informations dans le temps 

par exemple 

champ texte

progression du chargement d’un fichier

communications http 

…

on va faire une sorte de compteur en Observable (from rxjs) 

 ATTENTION : le code de la vidéo n’est plus valable dans la version + récente

il faut directement importer interval de rxjs

import { Component, OnInit } from '@angular/core';
import { Observable } from 'rxjs';
import { interval } from 'rxjs';


@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent {

  constructor() {}

  ngOnInit() {
    const counter = interval(1000);
  }

}

Dans app.component.html on va afficher le nb de secondes

    <div class="navbar-left">
      <p>Vous êtes connecté depuis {{ secondes }}</p>
    </div>

et dans app.component.ts on va faire en sorte “d'observer” le counter

la méthode subscribe prenant 3 paramètres 

export class AppComponent {

  secondes: number;

  constructor() { }

  ngOnInit() {
    const counter = interval(1000);
    counter.subscribe(
      (value: number) => {
        this.secondes = value;
      },
      () => {
        console.log('Un erreur s\'est produite');
      },
      () => {
        console.log('Observable complétée');
      }
    );
  }

}

On compte alors jusqu'à l’infini  

Ce genre de comportement “infini” peut poser de graves problèmes 

Commit  1h59

pause  18h12  (1h59)

reprise  9h54 

pour éviter le comportement, on va stocker dans un objet Subscription (Rxjs)

dans app.component on aura alors 

  ngOnInit() {
    const counter = interval(1000);
    this.counterSubscription = counter.subscribe(
      (value: number) => {
        this.secondes = value;
      }
    );

ce qui donne le même comportement.

Mais on peut “détruire” la souscription quand on veut.

on va implémenter OnDestroy (destruction du component) et implémenter la méthode ngOnDestroy de l’interface

  ngOnDestroy() {
    this.counterSubscription.unsubscribe();
  }

commit  2h01

Autre type d’Observable qui permet de recevoir les infos, mais également de choisir les infos à traiter : le Subject

Le Subject (2h01)

Subject pour ajouter un niveau d’abstraction par rapport aux données.

Utile pour des applications + complexes

A Subject is a special type of Observable that allows values to be
multicasted to many Observers. Subjects are like EventEmitters.

on rend private la liste des appareils pour qu’on ne puisse pas les manipuler directement.

et on crée une méthode emitAppareilSubject pour que l’objet Subject émette la liste des appareils.

(en gros pour pouvoir y accéder depuis l’extérieur….)

 appareilSubject = new Subject<any[]>(); // les objets émis seront de type any[]

  private appareils = //...
  
  //...
emitAppareilSubject() {
  this.appareilSubject.next(this.appareils.slice()); // next force le subject à émettre l'argument passé
}

Rque : méthode slice : Returns a copy of a section of an array. For both start and end, a negative index can be used to indicate an offset from the end of the array. For example, -2 refers to the second to last element of the array.

Et on doit désormais émettre un évènement pour chaque méthode qui allume ou éteint les composants

et dans appareil-view.component, on n’a plus accès directement à la liste des appareils, mais à appareilsSubscription

 et là faudra que je comprenne un jour pourquoi cette écriture pour récupérer appareilsSubscription…-> en fait on souscrit au subject qui émet un array de type any contenant les appareils qu’on va stocker dans notre variable locale

ngOnInit() {
  //this.appareils = this.appareilService.appareils;
  this.appareilsSubscription = this.appareilService.appareilSubject.subscribe(
    (appareils: any[]) => {this.appareils = appareils;}
  )
 this.appareilService.emitAppareilSubject();
}

et on a ajouté un premier appel à emitAppareilSubject() car sinon on n’a pas la liste des appareils

commit  2h06

Il existe beaucoup d’autres observbales → cf. doc Rxjs

Les opérateurs (2h06)

Les opérateurs se placent entre l’Observable et la souscription

Ils permettent d'éditer ou filtrer les données émises par l’observable avant qu’elles n’arrivent à la souscription

opérateur map()

modifie chaque valeur émise par un observable selon une fonction déclarée 

opérateur filter()

filtre les données émises

opérateur throttleTime()

impose un délai minimum entre 2 valeurs reçues

opérateur scan() et reduce()

réunissent toutes les valeurs émises par un Observable selon une fonction définie

Par exemple, vous pouvez faire la somme de toutes les valeurs reçues.

reduce : rend le résultat uniquement

scan : rend toutes les étapes avant le résultat

Gestion des données utilisateurs (2h08)

jusqu'à présent on avait codé les valeurs en dur

2 façons de créer des templates

Méthode Template (+ simple)

créer le formulaire dans le template 

Angular l’analyse et vous met à disposition les différents inputs 

Méthode réactive (+ complexe mais + dynamique)

Créer le formulaire dans le template et dans le code TypeScript

puis brancher les 2 ensemble

Formulaires : Méthode Template 

ng g c edit-appareil

(rque : installation d’une extension html CSS dans VSCode)

pause  11h08  (2h09’57'')

reprise  12h10 

création du formulaire html

<div class="row">
    <div class="col-sm8 col-sm-offset-2">
        <form>
            <label for="name">Nom de l'appereil</label>
            <div class="form-group">
                <label for=""></label>
                <input type="text" id="name" class="form-control">
            </div>
            <div class="form-group">
                <label for="status">Etat de l'appareil</label>
                <select id="status" class="form-control">
                    <option value="allumé">Allumé</option>
                    <option value="éteint">Eteint</option>
                </select>
            </div>
            <button class="btn btn-primary"></button>
        </form>
    </div>
</div>

mais il y a besoin de petites choses supplémentaires pour Angular : 

la directive ngModel dans le input et le select

un name dans ces champs

un type submit sur le bouton

et dans le formulaire, un référence marqué #f='ngForm' qu’on passe à la méthode onSubmit(f) qui est la méthode qui sera appelée pour l'évènement/directive (ngSubmit(f))

<div class="row">
    <div class="col-sm8 col-sm-offset-2">
        <form  (ngSubmit)="onSubmit(f)" #f='ngForm'>
            <label for="name">Nom de l'appereil</label>
            <div class="form-group">
                <label for=""></label>
                <input type="text" id="name" class="form-control" name="name" ngModel>
            </div>
            <div class="form-group">
                <label for="status">Etat de l'appareil</label>
                <select id="status" class="form-control" name="status" ngModel>
                    <option value="allumé">Allumé</option>
                    <option value="éteint">Eteint</option>
                </select>
            </div>
            <button type="submit" class="btn btn-primary"></button>
        </form>
    </div>
</div>

Dans EditAppareilComponent on écrit la méthode onSubmit()

Ajout d’un path dans app.module (protégé par AuthGuard)

  { path: 'edit', canActivate: [AuthGuard], component: EditAppareilComponent },

et dans app.component.html ajouter le lien pour éditer/créer un nouvel appareil l’appareil

      <li routerLinkActive="active" ><a routerLink="edit">Nouvel Appareil</a></li>

Pour l’instant juste un log console : on voit qu’on a le nouveau menu et qu'à la soumission du formulaire, on écrit dans la console les entrées utilisateurs

commit  2h15

Validation du formulaire 

par ex : si l’utilisateur n’a pas rempli les champs requis

pause  12h34 (2h15)

reprise  15h00 (2h15)

required est une directive Angular qu’on peut ajouter dans l’input (on est dans un formulaire Angular ngForm

et au niveau du bouton, ajouter [disabled]=”f.invalid”

ici le bouton est désactivé tant qu’on n’a pas commencé à renseigner un nom d’appareil

2h17

pou s’assurer qu’il y aura un status pour chaque appareil créé, on va créer une nouvelle propriété dans EditAppareilComponent qu’on va initialiser par défaut à ‘éteint’

export class EditAppareilComponent implements OnInit {
  defaultOnOff = 'éteint';

et on va lié cette propriété à la directive ngModel du select : 

<select id="status" class="form-control" name="status" [ngModel]="defaultOnOff">

 

commit  2h18

création de l’appareil: 

dans onSubmit() on récupère les données du formulaire

  onSubmit(form: NgForm) {
    //console.log(form.value);
    const name = form.value['name'];
    const status = form.value['status'];
  }

Dans appareil.service.ts

ajout de la méthode addAppareil

addAppareil(name: string, status: string) {
  const appareilObject = {
    id: 0,
    name: '',
    status: ''
  };
  appareilObject.name = name;
  appareilObject.status =status;
  appareilObject.id = this.appareils[(this.appareils.length -1)].id +1;
  this.appareils.push(appareilObject);
  this.emitAppareilSubject();
}

Ajout du service dans le component

  constructor(private appareilService: AppareilService,
    private router: Router) {
  }

on ajoute aussi router pour pouvoir changer de page une fois le composant ajouté

et donc on modifie la méthode onSubmit()

onSubmit(form: NgForm) {
    //console.log(form.value);
    const name = form.value['name'];
    const status = form.value['status'];
    this.appareilService.addAppareil(name, status);
    this.router.navigate(['/appareils']);
  }

et désormais, l’ajout fonctionne.

commit  2h22

Formulaires : Méthode réactive (2h22)

on crée nous-même l’objet formulaire dans notre code typescript en plus du template

Mais avant il faut préparer le terrain

Création d’une nouvelle section dans l’application: pouvoir créer un profil pour les utilisateurs

models dans le répertoire app

on ajoute user.model.ts 

export class User {

    // moyen classique d'initialiser les champs
    // firstName: string;
    // lastName: string;

    // constructor(firstName: string, lastName: string) {
    //     this.firstName = firstName;
    //     this.lastName = lastName;
    // }

    //raccourci TypeScript
    // avec le mot clé public, les propriétés de l'objet USer seront 
    // directement créées avec les noms donnés dans le constructeur
    constructor(public firstName: string,
        public lastName: string,
        public email: string,
        public drinkPreference: string,
        public hobbies?: string[]
    ) {
    }

}

user.service.ts 

avec la méthode Subject  

tableaux de users

création du component user-list

ng g c user-list

dans notre userListComponent on va souscrire au Subject comme vu dans le chapitre dédié

ne pas oublier le emitUsers

ne pas oublier d’implémenter l’interface OnDestroy 

et donc la méthode ngOnDestroy avec le unsubscribe()

niveau template : juste une liste des users

Rque : il manque pour moi dans VS Code la completion sur les objets angular…

peut-être encore une extension à chercher ?? 

Name: Angular Language Service  Id: angular.ng-templateDescription: Editor services for Angular templatesVersion: 11.2.14Publisher: AngularVS Marketplace Link: https://marketplace.visualstudio.com/items?itemName=Angular.ng-template 

Attention à l’ajout de nouveaux services et components → à déclarer dans app.module

+ Ajout d’une nouvelle route (/users)

Et pour préparer la partie formulaire ‘Reactive’ on ajoute dans app.module le ReactiveFormsModule

commit  2h33

Il reste donc à créer le component qui va permettre d’ajouter un nouvel utilisateur en utilisant la nouvelle méthode

ng g c new-user

on va utiliser des classes FormBuilder et FormGroup

import { FormBuilder, FormGroup } from '@angular/forms';

export class NewUserComponent implements OnInit {

  userForm: FormGroup;

  constructor(private formBuilder: FormBuilder) { }

  ngOnInit(): void {
    this.initForm();
  }

  initForm() {
    this.userForm = this.formBuilder.group(
      {
        firstName: '',
        lastName: '',
        email: '',
        drinkPreference: ''
      }
    );
  }

}

La déclaration au niveau html change : 

<form [formGroup]="userForm" (ngSubmit)="onSubmitForm()">
        <div class="form-group">
            <label for="firstName">Prénom</label>
            <input type="text" class="form-control" id="firstName" formControlName="firstName">
        </div>
<!-- ... -->

on lie notre   userForm: FormGroup; de notre new-user.component avec [formGroup]="userForm"

on écoute l'évènement Submit sans avoir besoin de préciser une référence de formulaire

(ngSubmit)="onSubmitForm()"

directive formControlName="firstName"  qui doit correspondre au contrôle qu’on a créé dans les controlsConfig de la méthode group de l’objet formBuilder 

cf. 

initForm() {
    this.userForm = this.formBuilder.group(
      {
        firstName: '',
        lastName: '',
        email: '',
        drinkPreference: ''
      }
    );
  }

onSubmitForm() : il faut créer la méthode dans notre new-user.component.ts

  onSubmitForm() {
    const formValue = this.userForm.value;
    const newUser = new User(
      formValue['firstName'],
      formValue['lastName'],
      formValue['email'],
      formValue['drinkPreference']
    );
    this.userService.addUser(newUser);
    this.router.navigate(['/users']);
  }

Sans oublier les ajouts dans le constructeur du service  et  du Router

constructor(private formBuilder: FormBuilder,
    private userService: UserService,
    private router: Router) { }

2h43 : ajout de validateurs avant de terminer 

ça s’importe depuis angular/forms

dans nos ControlConfigs  passés dans initForm() : 

initForm() {
    this.userForm = this.formBuilder.group(
      {
        firstName: ['', Validators.required],
        lastName: ['', Validators.required],
        email: ['', [Validators.required, Validators.email]],
        drinkPreference: ''
      }
    );
  }

 pour email on a utilisé un tableau de Validators pour le rendre required et avoir une validation de la forme de l’email

lier la possibilité de soumettre le formulaire aux contrôles : 

<button class="btn btn-primary" type="submit" [disabled]="userForm.invalid">
Soumettre 
</button>

Ajout de la route afin d’accéder au formulaire new-user

  { path: 'new-user', component: NewUserComponent },

et d’un seul lien dans la liste des utilisateurs (user-list.component.html)

<a routerLink="/new-user">Nouvel Utilisateur</a>
<ul class="list-group">
//...

  des erreurs de casse dans mes LastName ou lieu de lastName ou drinkPrference au lieu de drinkPreference

 Comment faire une recherche dans tous les fichiers avec VS Code ?  : CTRL + SHIFT + F

Avantage de la méthode Reactive : les validateurs (on put créer ses propres validateurs)

commit   2h48

pause   16h43 (2h48)

reprise  18h41

on va ajouter des contrôles dynamiques au formulaire

on va utiliser un formArray

pour les hobbies : this.formBuilder.array([])

et on ajoute un controle de required dans new-user.component.ts

 // pour des raisons de typage strict
  getHobbies() {
    return this.userForm.get('hobbies') as FormArray;
  }

  onAddHobby() {
    const newHobbyControl = this.formBuilder.control('', Validators.required);
    this.getHobbies().push(newHobbyControl);
  }

on modifie ensuite le templat pour pouvoir ajouter ses hobbies

<div formArrayName="hobbies"></div>

cette directive lie le html avec le FormArray que l’on a créé précédemment.

pour le formControlName, comme on se lie à une variable, il faut rajouter les crochets

<input type="text" class="form-control" [formControlName]="i">

 par contre, contrairement à la vidéo (2h53) ça ne marchait pas comme prévu.

le onAddHobby() n'était pas appelé lors du click sur le bouton ajouter un Hobby : c'était directement la soumission du formulaire (et donc l’enregistrement de l’utilisateur) qui était fait.

J’ai ajouté un formulaire sans le onSubmitForm juste avec le code onAddHobby et ça semble fonctionner 

y compris le fait de ne pas pouvoir soumettre si on a cliqué sur le bouton Ajouter un hobby mais qu’on n’a rien renseigné ( c’est ça l’ajout de contrôle dynamique, car si on ne clique pas sur le bouton, un utilisateur correctement renseigné pourra être ajouté)

    <form [formGroup]="userForm">
        <div formArrayName="hobbies">
            <h3>Vos Hobbies</h3>
            <div class="form-group" *ngFor="let hobbyControl of getHobbies().controls; let i = index">
                <input type="text" class="form-control" [formControlName]="i">
            </div>
            <button class="btn btn-success" (click)="onAddHobby()">Ajouter un hobby</button>
        </div>
    </form>

 

commit  2h53

 19h20

Next step - interagir avec un serveur  (2h55)

Service : HTTP client - proposé par Angular

on va utiliser le service firebase de Google qui permet d’accéder à un serveur avec stockage

GO firebase 

→ authentification, base de données et stockage de fichier

pause :  19h22 

reprise  17h22

Création de http-client-demo-mpa (mpa : mon-projet-angular)

https://console.firebase.google.com/project/http-client-demo-mpa/ 

BDD démarrée en mode test (ouvert jusqu'au 12/06/2021) 

https://http-client-demo-mpa-default-rtdb.europe-west1.firebasedatabase.app/

Dans app.module.ts

import { HttpClientModule } from '@angular/common/http';
//...
 imports: [
    BrowserModule,
    FormsModule,
    ReactiveFormsModule,
    RouterModule.forRoot(appRoutes),
    HttpClientModule
  ],

Ca rend le service disponible à l'échelle de l’application

et dans appareil.service.ts

@Injectable()
export class AppareilService {
//....
constructor(private httpclient: HttpClientModule) { }

Ajout d’une méthode dans le service qui permettra d’enregistrer les appareils sur le serveur

this.httpClient.post(...) retourne un Observable auquel on subscribe pour traiter les cas succès et error (juste des logs dans notre cas)

  saveAppareilToServer() {
    this.httpClient.post(
      'https://http-client-demo-mpa-default-rtdb.europe-west1.firebasedatabase.app/appareils.json',
      this.appareils).subscribe(
        () => {
          console.log('enregistrement terminé');
        },
        (error) => {
          console.log('Erreur de sauvegarde ! : ' + error);
        }
      );
  }

et dans appareil-view.component.html, on va ajouter un bouton pour sauvegarder nos données

      <button class="btn btn-success" (click)="onSave()">Enregistrer</button>

et dans appareil-view.component.ts  on crée la méthode onSave()

  onSave() {
    this.appareilService.saveAppareilToServer();
  }

et désormais, on a un bouton “Enregistrer” qui apparaît et qui sauvegarde nos données dans la base

 Si on laisse la méthode post , 1 deuxième enregistrement va générer 1 deuxième objet en BDD.

Ce n’est pas ce qu’on souhaite.

La méthode put d’HttpClient permet de résoudre cela 

Désormais, on n’aura plus qu’un seul objet appareils

commit  3h02

on est capable de pousser des données sur le serveur

Maintenant, on va voir comment récupérer des données sur le serveur.

Nouvelle méthode de récupération

si on fait le get sans caster en <any[]>, on a le message d’erreur suivant : 

Error: src/app/services/appareil.service.ts:100:11 - error TS2696: The 'Object' type is assignable to very few other types. Did you mean toher types. Did you mean to use the 'any' type instead?
  Type 'Object' is missing the following properties from type '{ id: number; name: string; status: string; }[]': length, pop, push, concat,
length, pop, push, concat, and 26 more.

100           this.appareils = response;

getAppareilsFromServer() {
    this.httpClient.get<any[]>(
      'https://http-client-demo-mpa-default-rtdb.europe-west1.firebasedatabase.app/appareils.json')
      .subscribe(
        (response) => {
          this.appareils = response;
          this.emitAppareilSubject(); // A NE PAS OUBLIER
        },
        (error) => {
          console.log('Erreur de chargement ! : ' + error);
        }
      );
  }

 ne pas oublier le this.emitAppareilSubject(); // A NE PAS OUBLIER A CREUSER..

car sinon on ne verra pas le changement

ajout d’un bouton “Charger” avec méthode onFetch

Lorsqu’on clique sur ce bouton, on voit qu’on récupère l'état “initial” (=sauvegardé) de nos appareils

On peut même supprimer l’initialisation de notre tableau d’appareils dasn appareil.service.ts  

commit  3h07

Prochain et dernier chapitre : Nouvelle application complète avec Angular

qqs nouveautés sur firebase notamment

Appli sur livres de bibliothèque

pause : 3h08   18h18

 je vais regarder la vidéo mais plus forcément noter…

