---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
AOP en Spring: @Transactional con proxy ^X0dkcYDH

UserController ^dG87GNjP

Proxy de UserService
(lo crea Spring)

begin()
→ llama al real
commit()
si hay excepción: rollback() ^QSAfX1Oc

UserServiceImpl
@Transactional ^pepwA2j7

UserDao → DB ^Anyy1m1M

inyectaron el proxy,
no la clase real ^aqnzYSOr

Restricción 1
Solo ve métodos públicos de la interfaz:
la anotación en otro método se ignora ^Z0HPD0kL

Restricción 2
this.otroMetodo() NO pasa por el proxy:
sin transacción ^5uZMMd5q

Alternativa: weaving
(reescribe bytecode al cargar la clase) ^MdwlyriD

Logback: desarrollo vs producción ^hM1pwGTN

logback-test.xml (src/main/resources)
se busca PRIMERO → desarrollo
ConsoleAppender, DEBUG ^PZpeOM3v

logback.xml
producción: archivos rotados por día
maxHistory = 5 ^tt5YzpNn

maven-war-plugin
packagingExcludes **/logback-test.xml ^e9gzVsK2

root
nivel WARN ^5lS76ee9

logger ar.edu.itba
DEBUG
additivity=false ^JzxQI39J

warnings.<fecha>.log ^t3mg4xNF

paw.<fecha>.log ^skkxwIxH

en el war no está →
se usa este ^njcb1win

%%
## Drawing
```json
{
 "type": "excalidraw",
 "version": 2,
 "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
 "elements": [
  {
   "id": "X0dkcYDH",
   "type": "text",
   "x": 0,
   "y": -60,
   "width": 514.8000000000001,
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
   "seed": 1570914652,
   "version": 1,
   "versionNonce": 295505475,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "AOP en Spring: @Transactional con proxy",
   "rawText": "AOP en Spring: @Transactional con proxy",
   "originalText": "AOP en Spring: @Transactional con proxy",
   "fontSize": 24,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "r3OhVpw2",
   "type": "rectangle",
   "x": 0,
   "y": 0,
   "width": 260,
   "height": 60,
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
   "seed": 1544873439,
   "version": 1,
   "versionNonce": 1193893312,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "dG87GNjP"
    },
    {
     "type": "arrow",
     "id": "ukAVZYwF"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "dG87GNjP",
   "type": "text",
   "x": 5,
   "y": 20.0,
   "width": 250,
   "height": 20.0,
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
   "seed": 788098391,
   "version": 1,
   "versionNonce": 754028084,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "UserController",
   "rawText": "UserController",
   "originalText": "UserController",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "r3OhVpw2",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "8S5OxIbR",
   "type": "rectangle",
   "x": 0,
   "y": 130,
   "width": 260,
   "height": 190,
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
   "seed": 1111401692,
   "version": 1,
   "versionNonce": 298820759,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "QSAfX1Oc"
    },
    {
     "type": "arrow",
     "id": "ukAVZYwF"
    },
    {
     "type": "arrow",
     "id": "GtJu0gfi"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "QSAfX1Oc",
   "type": "text",
   "x": 5,
   "y": 155.0,
   "width": 250,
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
   "seed": 529429323,
   "version": 1,
   "versionNonce": 1678369309,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Proxy de UserService\n(lo crea Spring)\n\nbegin()\n→ llama al real\ncommit()\nsi hay excepción: rollback()",
   "rawText": "Proxy de UserService\n(lo crea Spring)\n\nbegin()\n→ llama al real\ncommit()\nsi hay excepción: rollback()",
   "originalText": "Proxy de UserService\n(lo crea Spring)\n\nbegin()\n→ llama al real\ncommit()\nsi hay excepción: rollback()",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "8S5OxIbR",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "StZSdkDV",
   "type": "rectangle",
   "x": 0,
   "y": 400,
   "width": 260,
   "height": 70,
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
   "seed": 1421635824,
   "version": 1,
   "versionNonce": 686639169,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "pepwA2j7"
    },
    {
     "type": "arrow",
     "id": "GtJu0gfi"
    },
    {
     "type": "arrow",
     "id": "jZYa8NV7"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "pepwA2j7",
   "type": "text",
   "x": 5,
   "y": 415.0,
   "width": 250,
   "height": 40.0,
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
   "seed": 1112270616,
   "version": 1,
   "versionNonce": 354982856,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "UserServiceImpl\n@Transactional",
   "rawText": "UserServiceImpl\n@Transactional",
   "originalText": "UserServiceImpl\n@Transactional",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "StZSdkDV",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "2mLtsedJ",
   "type": "rectangle",
   "x": 0,
   "y": 550,
   "width": 260,
   "height": 50,
   "angle": 0,
   "strokeColor": "#495057",
   "backgroundColor": "#e9ecef",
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
   "seed": 965840416,
   "version": 1,
   "versionNonce": 911407380,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "Anyy1m1M"
    },
    {
     "type": "arrow",
     "id": "jZYa8NV7"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "Anyy1m1M",
   "type": "text",
   "x": 5,
   "y": 565.0,
   "width": 250,
   "height": 20.0,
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
   "seed": 1677462180,
   "version": 1,
   "versionNonce": 1016449582,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "UserDao → DB",
   "rawText": "UserDao → DB",
   "originalText": "UserDao → DB",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "2mLtsedJ",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "ukAVZYwF",
   "type": "arrow",
   "x": 130.0,
   "y": 60,
   "width": 0.0,
   "height": 70,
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
   "seed": 1958285174,
   "version": 1,
   "versionNonce": 1444540512,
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
     0.0,
     70
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "r3OhVpw2",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "8S5OxIbR",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "aqnzYSOr",
   "type": "text",
   "x": 138.0,
   "y": 78.2,
   "width": 154.0,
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
   "seed": 1997706635,
   "version": 1,
   "versionNonce": 1379216085,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "inyectaron el proxy,\nno la clase real",
   "rawText": "inyectaron el proxy,\nno la clase real",
   "originalText": "inyectaron el proxy,\nno la clase real",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "GtJu0gfi",
   "type": "arrow",
   "x": 130.0,
   "y": 320,
   "width": 0.0,
   "height": 80,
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
   "seed": 949465158,
   "version": 1,
   "versionNonce": 562300568,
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
     0.0,
     80
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "8S5OxIbR",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "StZSdkDV",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "jZYa8NV7",
   "type": "arrow",
   "x": 130.0,
   "y": 470,
   "width": 0.0,
   "height": 80,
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
   "seed": 1036025637,
   "version": 1,
   "versionNonce": 977960154,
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
     0.0,
     80
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "StZSdkDV",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "2mLtsedJ",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "EFNjPS6H",
   "type": "rectangle",
   "x": 340,
   "y": 130,
   "width": 330,
   "height": 90,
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
   "seed": 1107445107,
   "version": 1,
   "versionNonce": 136362989,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "Z0HPD0kL"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "Z0HPD0kL",
   "type": "text",
   "x": 345,
   "y": 148.75,
   "width": 320,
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
   "seed": 64928377,
   "version": 1,
   "versionNonce": 1762877849,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Restricción 1\nSolo ve métodos públicos de la interfaz:\nla anotación en otro método se ignora",
   "rawText": "Restricción 1\nSolo ve métodos públicos de la interfaz:\nla anotación en otro método se ignora",
   "originalText": "Restricción 1\nSolo ve métodos públicos de la interfaz:\nla anotación en otro método se ignora",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "EFNjPS6H",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "p9QorAfA",
   "type": "rectangle",
   "x": 340,
   "y": 250,
   "width": 330,
   "height": 90,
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
   "seed": 142755937,
   "version": 1,
   "versionNonce": 256815966,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "5uZMMd5q"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "5uZMMd5q",
   "type": "text",
   "x": 345,
   "y": 268.75,
   "width": 320,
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
   "seed": 1825187028,
   "version": 1,
   "versionNonce": 1088927915,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Restricción 2\nthis.otroMetodo() NO pasa por el proxy:\nsin transacción",
   "rawText": "Restricción 2\nthis.otroMetodo() NO pasa por el proxy:\nsin transacción",
   "originalText": "Restricción 2\nthis.otroMetodo() NO pasa por el proxy:\nsin transacción",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "p9QorAfA",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "urisgPlv",
   "type": "rectangle",
   "x": 340,
   "y": 400,
   "width": 330,
   "height": 70,
   "angle": 0,
   "strokeColor": "#495057",
   "backgroundColor": "#e9ecef",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "dashed",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 3
   },
   "seed": 64866136,
   "version": 1,
   "versionNonce": 496192579,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "MdwlyriD"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "MdwlyriD",
   "type": "text",
   "x": 345,
   "y": 417.5,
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
   "seed": 286795613,
   "version": 1,
   "versionNonce": 548735265,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Alternativa: weaving\n(reescribe bytecode al cargar la clase)",
   "rawText": "Alternativa: weaving\n(reescribe bytecode al cargar la clase)",
   "originalText": "Alternativa: weaving\n(reescribe bytecode al cargar la clase)",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "urisgPlv",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "hM1pwGTN",
   "type": "text",
   "x": 760,
   "y": -60,
   "width": 435.6,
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
   "seed": 749129859,
   "version": 1,
   "versionNonce": 878868975,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Logback: desarrollo vs producción",
   "rawText": "Logback: desarrollo vs producción",
   "originalText": "Logback: desarrollo vs producción",
   "fontSize": 24,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "llm9KQwc",
   "type": "rectangle",
   "x": 760,
   "y": 0,
   "width": 360,
   "height": 80,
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
   "seed": 42522470,
   "version": 1,
   "versionNonce": 649915956,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "PZpeOM3v"
    },
    {
     "type": "arrow",
     "id": "HxaViKig"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "PZpeOM3v",
   "type": "text",
   "x": 765,
   "y": 13.75,
   "width": 350,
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
   "seed": 2071686624,
   "version": 1,
   "versionNonce": 1213359824,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "logback-test.xml (src/main/resources)\nse busca PRIMERO → desarrollo\nConsoleAppender, DEBUG",
   "rawText": "logback-test.xml (src/main/resources)\nse busca PRIMERO → desarrollo\nConsoleAppender, DEBUG",
   "originalText": "logback-test.xml (src/main/resources)\nse busca PRIMERO → desarrollo\nConsoleAppender, DEBUG",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "llm9KQwc",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "wK4AJn72",
   "type": "rectangle",
   "x": 760,
   "y": 130,
   "width": 360,
   "height": 80,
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
   "seed": 1218813218,
   "version": 1,
   "versionNonce": 204806714,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "tt5YzpNn"
    },
    {
     "type": "arrow",
     "id": "HxaViKig"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "tt5YzpNn",
   "type": "text",
   "x": 765,
   "y": 143.75,
   "width": 350,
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
   "seed": 1961565602,
   "version": 1,
   "versionNonce": 2096992652,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "logback.xml\nproducción: archivos rotados por día\nmaxHistory = 5",
   "rawText": "logback.xml\nproducción: archivos rotados por día\nmaxHistory = 5",
   "originalText": "logback.xml\nproducción: archivos rotados por día\nmaxHistory = 5",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "wK4AJn72",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "iAG2LRN0",
   "type": "rectangle",
   "x": 760,
   "y": 250,
   "width": 360,
   "height": 60,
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
   "seed": 1328504981,
   "version": 1,
   "versionNonce": 877621379,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "e9gzVsK2"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "e9gzVsK2",
   "type": "text",
   "x": 765,
   "y": 262.5,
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
   "seed": 174565116,
   "version": 1,
   "versionNonce": 1197685155,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "maven-war-plugin\npackagingExcludes **/logback-test.xml",
   "rawText": "maven-war-plugin\npackagingExcludes **/logback-test.xml",
   "originalText": "maven-war-plugin\npackagingExcludes **/logback-test.xml",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "iAG2LRN0",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "g642WmqH",
   "type": "rectangle",
   "x": 760,
   "y": 370,
   "width": 170,
   "height": 90,
   "angle": 0,
   "strokeColor": "#495057",
   "backgroundColor": "#e9ecef",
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
   "seed": 1897159150,
   "version": 1,
   "versionNonce": 488362798,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "5lS76ee9"
    },
    {
     "type": "arrow",
     "id": "bkm3oWc9"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "5lS76ee9",
   "type": "text",
   "x": 765,
   "y": 397.5,
   "width": 160,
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
   "seed": 357538617,
   "version": 1,
   "versionNonce": 1802980092,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "root\nnivel WARN",
   "rawText": "root\nnivel WARN",
   "originalText": "root\nnivel WARN",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "g642WmqH",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "lhgHohzq",
   "type": "rectangle",
   "x": 950,
   "y": 370,
   "width": 170,
   "height": 90,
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
   "seed": 156396123,
   "version": 1,
   "versionNonce": 961328283,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "JzxQI39J"
    },
    {
     "type": "arrow",
     "id": "q5lZL0S0"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "JzxQI39J",
   "type": "text",
   "x": 955,
   "y": 388.75,
   "width": 160,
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
   "seed": 1773896459,
   "version": 1,
   "versionNonce": 1765625660,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "logger ar.edu.itba\nDEBUG\nadditivity=false",
   "rawText": "logger ar.edu.itba\nDEBUG\nadditivity=false",
   "originalText": "logger ar.edu.itba\nDEBUG\nadditivity=false",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "lhgHohzq",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "Ufs98bDY",
   "type": "rectangle",
   "x": 760,
   "y": 520,
   "width": 170,
   "height": 50,
   "angle": 0,
   "strokeColor": "#495057",
   "backgroundColor": "#e9ecef",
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
   "seed": 955154957,
   "version": 1,
   "versionNonce": 1190703357,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "t3mg4xNF"
    },
    {
     "type": "arrow",
     "id": "bkm3oWc9"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "t3mg4xNF",
   "type": "text",
   "x": 765,
   "y": 536.875,
   "width": 160,
   "height": 16.25,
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
   "seed": 979306164,
   "version": 1,
   "versionNonce": 1059949721,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "warnings.<fecha>.log",
   "rawText": "warnings.<fecha>.log",
   "originalText": "warnings.<fecha>.log",
   "fontSize": 13,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "Ufs98bDY",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "wmWvKvnv",
   "type": "rectangle",
   "x": 950,
   "y": 520,
   "width": 170,
   "height": 50,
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
   "seed": 1311904703,
   "version": 1,
   "versionNonce": 892143645,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "skkxwIxH"
    },
    {
     "type": "arrow",
     "id": "q5lZL0S0"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "skkxwIxH",
   "type": "text",
   "x": 955,
   "y": 536.875,
   "width": 160,
   "height": 16.25,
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
   "seed": 557233889,
   "version": 1,
   "versionNonce": 446574114,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "paw.<fecha>.log",
   "rawText": "paw.<fecha>.log",
   "originalText": "paw.<fecha>.log",
   "fontSize": 13,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "wmWvKvnv",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "HxaViKig",
   "type": "arrow",
   "x": 940.0,
   "y": 80,
   "width": 0.0,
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
   "seed": 1251581569,
   "version": 1,
   "versionNonce": 360264058,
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
     0.0,
     50
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "llm9KQwc",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "wK4AJn72",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "njcb1win",
   "type": "text",
   "x": 948.0,
   "y": 88.2,
   "width": 146.3,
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
   "seed": 6103939,
   "version": 1,
   "versionNonce": 497160667,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "en el war no está →\nse usa este",
   "rawText": "en el war no está →\nse usa este",
   "originalText": "en el war no está →\nse usa este",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "bkm3oWc9",
   "type": "arrow",
   "x": 845.0,
   "y": 460,
   "width": 0.0,
   "height": 60,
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
   "seed": 1088712714,
   "version": 1,
   "versionNonce": 405281124,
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
     0.0,
     60
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "g642WmqH",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "Ufs98bDY",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "q5lZL0S0",
   "type": "arrow",
   "x": 1035.0,
   "y": 460,
   "width": 0.0,
   "height": 60,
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
   "seed": 936675410,
   "version": 1,
   "versionNonce": 1947654865,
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
     0.0,
     60
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "lhgHohzq",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "wmWvKvnv",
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