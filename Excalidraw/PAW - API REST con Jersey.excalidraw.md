---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
API REST con Jersey: orden de filtros y endpoints ^YGcfia27

Request HTTP ^A6OJicnS

OpenEntityManagerInView ^TCLfHNsH

springSecurityFilterChain ^qfAMTPgs

Jersey ServletContainer
(último; forwardOn404=true) ^rOLlX5zE

@Path("users")
UserController (@Component) ^ubmv20mk

GET /users
→ 200 OK + lista (GenericEntity<List<User>>) ^ltHuDa0B

POST /users  (body: UserDTO)
→ 201 Created + header Location: /users/{id} ^xbAJogG7

GET /users/{id}
→ 200 OK + UserDTO   |   404 Not Found ^xshkWs8O

DELETE /users/{id}
→ 204 No Content ^EIiFyHE3

REST = stateless: nada de sesión ni cookie
Autenticar con token en header sobre HTTPS
(JWT u OAuth) o firmar cada request (HMAC) ^pGk7tYa6

%%
## Drawing
```json
{
 "type": "excalidraw",
 "version": 2,
 "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
 "elements": [
  {
   "id": "YGcfia27",
   "type": "text",
   "x": 0,
   "y": -60,
   "width": 646.8000000000001,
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
   "seed": 1132528128,
   "version": 1,
   "versionNonce": 337901701,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "API REST con Jersey: orden de filtros y endpoints",
   "rawText": "API REST con Jersey: orden de filtros y endpoints",
   "originalText": "API REST con Jersey: orden de filtros y endpoints",
   "fontSize": 24,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "1GuEZUHU",
   "type": "rectangle",
   "x": 0,
   "y": 0,
   "width": 300,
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
   "seed": 1665660563,
   "version": 1,
   "versionNonce": 1165902770,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "A6OJicnS"
    },
    {
     "type": "arrow",
     "id": "ejM3drXg"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "A6OJicnS",
   "type": "text",
   "x": 5,
   "y": 15.0,
   "width": 290,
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
   "seed": 130532843,
   "version": 1,
   "versionNonce": 184239620,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Request HTTP",
   "rawText": "Request HTTP",
   "originalText": "Request HTTP",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "1GuEZUHU",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "Dx8vFNjE",
   "type": "rectangle",
   "x": 0,
   "y": 100,
   "width": 300,
   "height": 60,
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
   "seed": 907350494,
   "version": 1,
   "versionNonce": 1424160054,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "TCLfHNsH"
    },
    {
     "type": "arrow",
     "id": "ejM3drXg"
    },
    {
     "type": "arrow",
     "id": "B22oBK6X"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "TCLfHNsH",
   "type": "text",
   "x": 5,
   "y": 120.0,
   "width": 290,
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
   "seed": 1009863103,
   "version": 1,
   "versionNonce": 1566325113,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "OpenEntityManagerInView",
   "rawText": "OpenEntityManagerInView",
   "originalText": "OpenEntityManagerInView",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "Dx8vFNjE",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "vni9Esel",
   "type": "rectangle",
   "x": 0,
   "y": 210,
   "width": 300,
   "height": 60,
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
   "seed": 1544144481,
   "version": 1,
   "versionNonce": 122818536,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "qfAMTPgs"
    },
    {
     "type": "arrow",
     "id": "B22oBK6X"
    },
    {
     "type": "arrow",
     "id": "i3lB0QRZ"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "qfAMTPgs",
   "type": "text",
   "x": 5,
   "y": 230.0,
   "width": 290,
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
   "seed": 2015053821,
   "version": 1,
   "versionNonce": 1572728805,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "springSecurityFilterChain",
   "rawText": "springSecurityFilterChain",
   "originalText": "springSecurityFilterChain",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "vni9Esel",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "4djoUZEl",
   "type": "rectangle",
   "x": 0,
   "y": 320,
   "width": 300,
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
   "seed": 1044392331,
   "version": 1,
   "versionNonce": 1347773887,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "rOLlX5zE"
    },
    {
     "type": "arrow",
     "id": "i3lB0QRZ"
    },
    {
     "type": "arrow",
     "id": "rVU47FaK"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "rOLlX5zE",
   "type": "text",
   "x": 5,
   "y": 340.0,
   "width": 290,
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
   "seed": 1668453302,
   "version": 1,
   "versionNonce": 398895725,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Jersey ServletContainer\n(último; forwardOn404=true)",
   "rawText": "Jersey ServletContainer\n(último; forwardOn404=true)",
   "originalText": "Jersey ServletContainer\n(último; forwardOn404=true)",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "4djoUZEl",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "lRh5U8O8",
   "type": "rectangle",
   "x": 0,
   "y": 450,
   "width": 300,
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
   "seed": 133218486,
   "version": 1,
   "versionNonce": 830166579,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "ubmv20mk"
    },
    {
     "type": "arrow",
     "id": "rVU47FaK"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "ubmv20mk",
   "type": "text",
   "x": 5,
   "y": 470.0,
   "width": 290,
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
   "seed": 869371734,
   "version": 1,
   "versionNonce": 640288942,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "@Path(\"users\")\nUserController (@Component)",
   "rawText": "@Path(\"users\")\nUserController (@Component)",
   "originalText": "@Path(\"users\")\nUserController (@Component)",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "lRh5U8O8",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "ejM3drXg",
   "type": "arrow",
   "x": 150.0,
   "y": 50,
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
   "seed": 1950853383,
   "version": 1,
   "versionNonce": 1773947721,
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
    "elementId": "1GuEZUHU",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "Dx8vFNjE",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "B22oBK6X",
   "type": "arrow",
   "x": 150.0,
   "y": 160,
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
   "seed": 332811803,
   "version": 1,
   "versionNonce": 1759006499,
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
    "elementId": "Dx8vFNjE",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "vni9Esel",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "i3lB0QRZ",
   "type": "arrow",
   "x": 150.0,
   "y": 270,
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
   "seed": 1002935917,
   "version": 1,
   "versionNonce": 309025490,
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
    "elementId": "vni9Esel",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "4djoUZEl",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "rVU47FaK",
   "type": "arrow",
   "x": 150.0,
   "y": 400,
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
   "seed": 220049471,
   "version": 1,
   "versionNonce": 1318517352,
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
    "elementId": "4djoUZEl",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "lRh5U8O8",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "r6GVJ9H2",
   "type": "rectangle",
   "x": 400,
   "y": 0,
   "width": 460,
   "height": 70,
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
   "seed": 1053244540,
   "version": 1,
   "versionNonce": 980718688,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "ltHuDa0B"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "ltHuDa0B",
   "type": "text",
   "x": 405,
   "y": 17.5,
   "width": 450,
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
   "seed": 870719423,
   "version": 1,
   "versionNonce": 1009412663,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "GET /users\n→ 200 OK + lista (GenericEntity<List<User>>)",
   "rawText": "GET /users\n→ 200 OK + lista (GenericEntity<List<User>>)",
   "originalText": "GET /users\n→ 200 OK + lista (GenericEntity<List<User>>)",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "r6GVJ9H2",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "sgkkVE8J",
   "type": "rectangle",
   "x": 400,
   "y": 100,
   "width": 460,
   "height": 70,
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
   "seed": 1628281106,
   "version": 1,
   "versionNonce": 781616,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "xbAJogG7"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "xbAJogG7",
   "type": "text",
   "x": 405,
   "y": 117.5,
   "width": 450,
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
   "seed": 1768918799,
   "version": 1,
   "versionNonce": 1780115050,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "POST /users  (body: UserDTO)\n→ 201 Created + header Location: /users/{id}",
   "rawText": "POST /users  (body: UserDTO)\n→ 201 Created + header Location: /users/{id}",
   "originalText": "POST /users  (body: UserDTO)\n→ 201 Created + header Location: /users/{id}",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "sgkkVE8J",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "lKSx8Bto",
   "type": "rectangle",
   "x": 400,
   "y": 200,
   "width": 460,
   "height": 70,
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
   "seed": 122651625,
   "version": 1,
   "versionNonce": 937205617,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "xshkWs8O"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "xshkWs8O",
   "type": "text",
   "x": 405,
   "y": 217.5,
   "width": 450,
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
   "seed": 1497979610,
   "version": 1,
   "versionNonce": 2102593994,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "GET /users/{id}\n→ 200 OK + UserDTO   |   404 Not Found",
   "rawText": "GET /users/{id}\n→ 200 OK + UserDTO   |   404 Not Found",
   "originalText": "GET /users/{id}\n→ 200 OK + UserDTO   |   404 Not Found",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "lKSx8Bto",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "opwHFIBX",
   "type": "rectangle",
   "x": 400,
   "y": 300,
   "width": 460,
   "height": 70,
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
   "seed": 524937340,
   "version": 1,
   "versionNonce": 2015883248,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "EIiFyHE3"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "EIiFyHE3",
   "type": "text",
   "x": 405,
   "y": 317.5,
   "width": 450,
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
   "seed": 1945603021,
   "version": 1,
   "versionNonce": 1653185554,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "DELETE /users/{id}\n→ 204 No Content",
   "rawText": "DELETE /users/{id}\n→ 204 No Content",
   "originalText": "DELETE /users/{id}\n→ 204 No Content",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "opwHFIBX",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "QJr4Ssbu",
   "type": "rectangle",
   "x": 400,
   "y": 420,
   "width": 460,
   "height": 110,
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
   "seed": 971971597,
   "version": 1,
   "versionNonce": 1751569615,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "pGk7tYa6"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "pGk7tYa6",
   "type": "text",
   "x": 405,
   "y": 448.75,
   "width": 450,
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
   "seed": 247026865,
   "version": 1,
   "versionNonce": 965055547,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "REST = stateless: nada de sesión ni cookie\nAutenticar con token en header sobre HTTPS\n(JWT u OAuth) o firmar cada request (HMAC)",
   "rawText": "REST = stateless: nada de sesión ni cookie\nAutenticar con token en header sobre HTTPS\n(JWT u OAuth) o firmar cada request (HMAC)",
   "originalText": "REST = stateless: nada de sesión ni cookie\nAutenticar con token en header sobre HTTPS\n(JWT u OAuth) o firmar cada request (HMAC)",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "QJr4Ssbu",
   "lineHeight": 1.25,
   "autoResize": true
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