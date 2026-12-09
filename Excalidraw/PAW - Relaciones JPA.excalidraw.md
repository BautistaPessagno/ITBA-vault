---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
JPA: relaciones User ↔ Issue ^rjsW9SNG

@Entity User

@OneToMany(mappedBy="createdBy",
  LAZY, orphanRemoval=true)
List<Issue> createdIssues

@OneToMany(mappedBy="assignedTo",
  LAZY, orphanRemoval=false)
List<Issue> assignedIssues ^eMdSFOps

@Entity Issue
@Id + @SequenceGenerator
@Column(length=1024, nullable=false) description

@ManyToOne(EAGER, optional=false) createdBy
@ManyToOne(EAGER, optional=true) assignedTo

@Enumerated(STRING) Priority priority ^FyofD5hS

createdBy: 1 obligatorio
assignedTo: 0..1 ^8lk15LvL

Lado DUEÑO de la relación = @ManyToOne
(la FK vive en la tabla issue) ^hhgl0RH8

Lado INVERSO = mappedBy
(no tiene columna propia) ^u7YMAmbu

Peligro: EAGER trae todo siempre
→ auditar las queries en los logs
(con miles de filas, cae la performance) ^aUwJ8OSe

Contexto de persistencia: dentro de @Transactional
las entidades están manejadas: un cambio ("dirty")
se guarda solo al salir, sin llamar al DAO ^n3cfxes0

Si la entidad vino de afuera del contexto:
user.getXxx() LAZY → LazyInitializationException ^PWPNKpxN

%%
## Drawing
```json
{
 "type": "excalidraw",
 "version": 2,
 "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
 "elements": [
  {
   "id": "rjsW9SNG",
   "type": "text",
   "x": 0,
   "y": -60,
   "width": 369.6,
   "height": 30.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 252326274,
   "version": 1,
   "versionNonce": 1220835964,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "JPA: relaciones User ↔ Issue",
   "rawText": "JPA: relaciones User ↔ Issue",
   "originalText": "JPA: relaciones User ↔ Issue",
   "fontSize": 24,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "j4tii0NE",
   "type": "rectangle",
   "x": 0,
   "y": 0,
   "width": 330,
   "height": 200,
   "angle": 0,
   "strokeColor": "#1971c2",
   "backgroundColor": "#a5d8ff",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 1151924987,
   "version": 1,
   "versionNonce": 2031413092,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "eMdSFOps"
    },
    {
     "type": "arrow",
     "id": "WdoyloxR"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "eMdSFOps",
   "type": "text",
   "x": 5,
   "y": 21.25,
   "width": 320,
   "height": 157.5,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 1919745611,
   "version": 1,
   "versionNonce": 981149748,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "@Entity User\n\n@OneToMany(mappedBy=\"createdBy\",\n  LAZY, orphanRemoval=true)\nList<Issue> createdIssues\n\n@OneToMany(mappedBy=\"assignedTo\",\n  LAZY, orphanRemoval=false)\nList<Issue> assignedIssues",
   "rawText": "@Entity User\n\n@OneToMany(mappedBy=\"createdBy\",\n  LAZY, orphanRemoval=true)\nList<Issue> createdIssues\n\n@OneToMany(mappedBy=\"assignedTo\",\n  LAZY, orphanRemoval=false)\nList<Issue> assignedIssues",
   "originalText": "@Entity User\n\n@OneToMany(mappedBy=\"createdBy\",\n  LAZY, orphanRemoval=true)\nList<Issue> createdIssues\n\n@OneToMany(mappedBy=\"assignedTo\",\n  LAZY, orphanRemoval=false)\nList<Issue> assignedIssues",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "j4tii0NE",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "j84exwLa",
   "type": "rectangle",
   "x": 560,
   "y": 0,
   "width": 360,
   "height": 200,
   "angle": 0,
   "strokeColor": "#2f9e44",
   "backgroundColor": "#b2f2bb",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 1103981321,
   "version": 1,
   "versionNonce": 283040882,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "FyofD5hS"
    },
    {
     "type": "arrow",
     "id": "WdoyloxR"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "FyofD5hS",
   "type": "text",
   "x": 565,
   "y": 30.0,
   "width": 350,
   "height": 140.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 1675614217,
   "version": 1,
   "versionNonce": 2122592830,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "@Entity Issue\n@Id + @SequenceGenerator\n@Column(length=1024, nullable=false) description\n\n@ManyToOne(EAGER, optional=false) createdBy\n@ManyToOne(EAGER, optional=true) assignedTo\n\n@Enumerated(STRING) Priority priority",
   "rawText": "@Entity Issue\n@Id + @SequenceGenerator\n@Column(length=1024, nullable=false) description\n\n@ManyToOne(EAGER, optional=false) createdBy\n@ManyToOne(EAGER, optional=true) assignedTo\n\n@Enumerated(STRING) Priority priority",
   "originalText": "@Entity Issue\n@Id + @SequenceGenerator\n@Column(length=1024, nullable=false) description\n\n@ManyToOne(EAGER, optional=false) createdBy\n@ManyToOne(EAGER, optional=true) assignedTo\n\n@Enumerated(STRING) Priority priority",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "j84exwLa",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "WdoyloxR",
   "type": "arrow",
   "x": 560,
   "y": 100.0,
   "width": 230,
   "height": 0.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 2
   },
   "seed": 576293261,
   "version": 1,
   "versionNonce": 1710706378,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "points": [
    [
     0,
     0
    ],
    [
     -230,
     0.0
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "j84exwLa",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "j4tii0NE",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "8lk15LvL",
   "type": "text",
   "x": 352.6,
   "y": 59.0,
   "width": 184.8,
   "height": 35.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 1276192147,
   "version": 1,
   "versionNonce": 1386036446,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "createdBy: 1 obligatorio\nassignedTo: 0..1",
   "rawText": "createdBy: 1 obligatorio\nassignedTo: 0..1",
   "originalText": "createdBy: 1 obligatorio\nassignedTo: 0..1",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "nR4veaz6",
   "type": "rectangle",
   "x": 560,
   "y": 250,
   "width": 360,
   "height": 80,
   "angle": 0,
   "strokeColor": "#f08c00",
   "backgroundColor": "#ffec99",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 814201920,
   "version": 1,
   "versionNonce": 1102037126,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "hhgl0RH8"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "hhgl0RH8",
   "type": "text",
   "x": 565,
   "y": 272.5,
   "width": 350,
   "height": 35.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 232603928,
   "version": 1,
   "versionNonce": 1034653561,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Lado DUEÑO de la relación = @ManyToOne\n(la FK vive en la tabla issue)",
   "rawText": "Lado DUEÑO de la relación = @ManyToOne\n(la FK vive en la tabla issue)",
   "originalText": "Lado DUEÑO de la relación = @ManyToOne\n(la FK vive en la tabla issue)",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "nR4veaz6",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "QKaXBNxm",
   "type": "rectangle",
   "x": 0,
   "y": 250,
   "width": 330,
   "height": 80,
   "angle": 0,
   "strokeColor": "#f08c00",
   "backgroundColor": "#ffec99",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 169909625,
   "version": 1,
   "versionNonce": 1653449990,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "u7YMAmbu"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "u7YMAmbu",
   "type": "text",
   "x": 5,
   "y": 272.5,
   "width": 320,
   "height": 35.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 1194414069,
   "version": 1,
   "versionNonce": 8820448,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Lado INVERSO = mappedBy\n(no tiene columna propia)",
   "rawText": "Lado INVERSO = mappedBy\n(no tiene columna propia)",
   "originalText": "Lado INVERSO = mappedBy\n(no tiene columna propia)",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "QKaXBNxm",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "Wf5JjKLM",
   "type": "rectangle",
   "x": 0,
   "y": 380,
   "width": 430,
   "height": 110,
   "angle": 0,
   "strokeColor": "#e03131",
   "backgroundColor": "#ffc9c9",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 203994162,
   "version": 1,
   "versionNonce": 1984300682,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "aUwJ8OSe"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "aUwJ8OSe",
   "type": "text",
   "x": 5,
   "y": 408.75,
   "width": 420,
   "height": 52.5,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 738871544,
   "version": 1,
   "versionNonce": 10035440,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Peligro: EAGER trae todo siempre\n→ auditar las queries en los logs\n(con miles de filas, cae la performance)",
   "rawText": "Peligro: EAGER trae todo siempre\n→ auditar las queries en los logs\n(con miles de filas, cae la performance)",
   "originalText": "Peligro: EAGER trae todo siempre\n→ auditar las queries en los logs\n(con miles de filas, cae la performance)",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "Wf5JjKLM",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "FZs9FbAM",
   "type": "rectangle",
   "x": 490,
   "y": 380,
   "width": 430,
   "height": 110,
   "angle": 0,
   "strokeColor": "#6741d9",
   "backgroundColor": "#d0bfff",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 758367751,
   "version": 1,
   "versionNonce": 623592259,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "n3cfxes0"
    },
    {
     "type": "arrow",
     "id": "PjXgVAh3"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "n3cfxes0",
   "type": "text",
   "x": 495,
   "y": 408.75,
   "width": 420,
   "height": 52.5,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 1621588336,
   "version": 1,
   "versionNonce": 303197330,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Contexto de persistencia: dentro de @Transactional\nlas entidades están manejadas: un cambio (\"dirty\")\nse guarda solo al salir, sin llamar al DAO",
   "rawText": "Contexto de persistencia: dentro de @Transactional\nlas entidades están manejadas: un cambio (\"dirty\")\nse guarda solo al salir, sin llamar al DAO",
   "originalText": "Contexto de persistencia: dentro de @Transactional\nlas entidades están manejadas: un cambio (\"dirty\")\nse guarda solo al salir, sin llamar al DAO",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "FZs9FbAM",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "x8Q6nAfE",
   "type": "rectangle",
   "x": 240,
   "y": 540,
   "width": 440,
   "height": 80,
   "angle": 0,
   "strokeColor": "#e03131",
   "backgroundColor": "#ffc9c9",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 485552895,
   "version": 1,
   "versionNonce": 1777756437,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "PWPNKpxN"
    },
    {
     "type": "arrow",
     "id": "PjXgVAh3"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "PWPNKpxN",
   "type": "text",
   "x": 245,
   "y": 562.5,
   "width": 430,
   "height": 35.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": null,
   "seed": 1355185042,
   "version": 1,
   "versionNonce": 1009832517,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Si la entidad vino de afuera del contexto:\nuser.getXxx() LAZY → LazyInitializationException",
   "rawText": "Si la entidad vino de afuera del contexto:\nuser.getXxx() LAZY → LazyInitializationException",
   "originalText": "Si la entidad vino de afuera del contexto:\nuser.getXxx() LAZY → LazyInitializationException",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "x8Q6nAfE",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "PjXgVAh3",
   "type": "arrow",
   "x": 705.0,
   "y": 490,
   "width": 245.0,
   "height": 50,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "solid",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 2
   },
   "seed": 1124551855,
   "version": 1,
   "versionNonce": 205541755,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "points": [
    [
     0,
     0
    ],
    [
     -245.0,
     50
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "FZs9FbAM",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "x8Q6nAfE",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  }
 ],
 "appState": {
  "gridSize": null,
  "viewBackgroundColor": "#ffffff"
 },
 "files": {}
}
```
%%