---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Spring Security: qué pasa con cada request ^OufgIN9O

Request HTTP ^Id8Kj3iX

springSecurityFilterChain
(DelegatingFilterProxy en web.xml, /*) ^Qnqz8dQj

web.ignoring()
/css/** /js/** /img/** /403 ^M2OvM5oS

authorizeRequests()
¡gana la PRIMERA regla que coincide!
1. /login → anonymous()
2. /admin/** → hasRole("ADMIN")
3. /** → authenticated() ^TyqYlQsn

AuthenticationProvider
(form login, remember-me…)
→ obtiene el username ^JwRHwpR6

PawUserDetailsService
loadUserByUsername()
→ User + authorities ^MGtBmOsX

UserService → DAO → DB ^F1CqhwZC

PasswordEncoder
compara la password
(usar BCrypt) ^kkJkGS76

Controller ^AhfS121X

/403 o /login ^4UJeBSNG

recursos estáticos:
no pasan por la cadena ^9yVRF8Vz

¿quién sos? ^xTe5yHMV

permitido ^3SBstQyu

denegado ^K3vbnQYE

%%
## Drawing
```json
{
 "type": "excalidraw",
 "version": 2,
 "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
 "elements": [
  {
   "id": "OufgIN9O",
   "type": "text",
   "x": 0,
   "y": -60,
   "width": 554.4000000000001,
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
   "seed": 1064590412,
   "version": 1,
   "versionNonce": 363044284,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Spring Security: qué pasa con cada request",
   "rawText": "Spring Security: qué pasa con cada request",
   "originalText": "Spring Security: qué pasa con cada request",
   "fontSize": 24,
   "fontFamily": 1,
   "textAlign": "left",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "IqUEBl0T",
   "type": "rectangle",
   "x": 180,
   "y": 0,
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
   "seed": 22848817,
   "version": 1,
   "versionNonce": 83932032,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "Id8Kj3iX"
    },
    {
     "type": "arrow",
     "id": "2hHMXZ5S"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "Id8Kj3iX",
   "type": "text",
   "x": 185,
   "y": 15.0,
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
   "seed": 1620478953,
   "version": 1,
   "versionNonce": 274231936,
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
   "containerId": "IqUEBl0T",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "XyjFYN26",
   "type": "rectangle",
   "x": 130,
   "y": 100,
   "width": 360,
   "height": 70,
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
   "seed": 2135308043,
   "version": 1,
   "versionNonce": 1892519478,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "Qnqz8dQj"
    },
    {
     "type": "arrow",
     "id": "2hHMXZ5S"
    },
    {
     "type": "arrow",
     "id": "SfRAqgvA"
    },
    {
     "type": "arrow",
     "id": "exb8aafy"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "Qnqz8dQj",
   "type": "text",
   "x": 135,
   "y": 115.0,
   "width": 350,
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
   "seed": 182835856,
   "version": 1,
   "versionNonce": 1627406894,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "springSecurityFilterChain\n(DelegatingFilterProxy en web.xml, /*)",
   "rawText": "springSecurityFilterChain\n(DelegatingFilterProxy en web.xml, /*)",
   "originalText": "springSecurityFilterChain\n(DelegatingFilterProxy en web.xml, /*)",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "XyjFYN26",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "ATsedW02",
   "type": "rectangle",
   "x": 700,
   "y": 100,
   "width": 300,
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
   "seed": 1061029447,
   "version": 1,
   "versionNonce": 654092964,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "M2OvM5oS"
    },
    {
     "type": "arrow",
     "id": "SfRAqgvA"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "M2OvM5oS",
   "type": "text",
   "x": 705,
   "y": 115.0,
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
   "seed": 263395267,
   "version": 1,
   "versionNonce": 2072864264,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "web.ignoring()\n/css/** /js/** /img/** /403",
   "rawText": "web.ignoring()\n/css/** /js/** /img/** /403",
   "originalText": "web.ignoring()\n/css/** /js/** /img/** /403",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "ATsedW02",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "89mhSReK",
   "type": "rectangle",
   "x": 100,
   "y": 230,
   "width": 420,
   "height": 150,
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
   "seed": 768407795,
   "version": 1,
   "versionNonce": 966271997,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "TyqYlQsn"
    },
    {
     "type": "arrow",
     "id": "exb8aafy"
    },
    {
     "type": "arrow",
     "id": "KRlKF9yp"
    },
    {
     "type": "arrow",
     "id": "paSXehLd"
    },
    {
     "type": "arrow",
     "id": "czFcO6sq"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "TyqYlQsn",
   "type": "text",
   "x": 105,
   "y": 255.0,
   "width": 410,
   "height": 100.0,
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
   "seed": 1161737491,
   "version": 1,
   "versionNonce": 2144106904,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "authorizeRequests()\n¡gana la PRIMERA regla que coincide!\n1. /login → anonymous()\n2. /admin/** → hasRole(\"ADMIN\")\n3. /** → authenticated()",
   "rawText": "authorizeRequests()\n¡gana la PRIMERA regla que coincide!\n1. /login → anonymous()\n2. /admin/** → hasRole(\"ADMIN\")\n3. /** → authenticated()",
   "originalText": "authorizeRequests()\n¡gana la PRIMERA regla que coincide!\n1. /login → anonymous()\n2. /admin/** → hasRole(\"ADMIN\")\n3. /** → authenticated()",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "89mhSReK",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "o1itHd9g",
   "type": "rectangle",
   "x": 700,
   "y": 240,
   "width": 300,
   "height": 90,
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
   "seed": 1684741130,
   "version": 1,
   "versionNonce": 1983157844,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "JwRHwpR6"
    },
    {
     "type": "arrow",
     "id": "KRlKF9yp"
    },
    {
     "type": "arrow",
     "id": "Xy7P3U2D"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "JwRHwpR6",
   "type": "text",
   "x": 705,
   "y": 255.0,
   "width": 290,
   "height": 60.0,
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
   "seed": 295272591,
   "version": 1,
   "versionNonce": 9616906,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "AuthenticationProvider\n(form login, remember-me…)\n→ obtiene el username",
   "rawText": "AuthenticationProvider\n(form login, remember-me…)\n→ obtiene el username",
   "originalText": "AuthenticationProvider\n(form login, remember-me…)\n→ obtiene el username",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "o1itHd9g",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "hG7epn9P",
   "type": "rectangle",
   "x": 700,
   "y": 380,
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
   "seed": 1837125443,
   "version": 1,
   "versionNonce": 209283932,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "MGtBmOsX"
    },
    {
     "type": "arrow",
     "id": "Xy7P3U2D"
    },
    {
     "type": "arrow",
     "id": "6MvcqCq6"
    },
    {
     "type": "arrow",
     "id": "EiV05rd2"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "MGtBmOsX",
   "type": "text",
   "x": 705,
   "y": 390.0,
   "width": 290,
   "height": 60.0,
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
   "seed": 1696733459,
   "version": 1,
   "versionNonce": 673315037,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "PawUserDetailsService\nloadUserByUsername()\n→ User + authorities",
   "rawText": "PawUserDetailsService\nloadUserByUsername()\n→ User + authorities",
   "originalText": "PawUserDetailsService\nloadUserByUsername()\n→ User + authorities",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "hG7epn9P",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "0Pt8GCgb",
   "type": "rectangle",
   "x": 700,
   "y": 510,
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
   "seed": 1560200158,
   "version": 1,
   "versionNonce": 488792508,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "F1CqhwZC"
    },
    {
     "type": "arrow",
     "id": "6MvcqCq6"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "F1CqhwZC",
   "type": "text",
   "x": 705,
   "y": 525.0,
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
   "seed": 472733279,
   "version": 1,
   "versionNonce": 5849382,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "UserService → DAO → DB",
   "rawText": "UserService → DAO → DB",
   "originalText": "UserService → DAO → DB",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "0Pt8GCgb",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "EgdpGfib",
   "type": "rectangle",
   "x": 1080,
   "y": 380,
   "width": 260,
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
   "seed": 1519215787,
   "version": 1,
   "versionNonce": 2140496452,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "kkJkGS76"
    },
    {
     "type": "arrow",
     "id": "EiV05rd2"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "kkJkGS76",
   "type": "text",
   "x": 1085,
   "y": 390.0,
   "width": 250,
   "height": 60.0,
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
   "seed": 513242700,
   "version": 1,
   "versionNonce": 1034502995,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "PasswordEncoder\ncompara la password\n(usar BCrypt)",
   "rawText": "PasswordEncoder\ncompara la password\n(usar BCrypt)",
   "originalText": "PasswordEncoder\ncompara la password\n(usar BCrypt)",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "EgdpGfib",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "tLN24cq9",
   "type": "rectangle",
   "x": 100,
   "y": 450,
   "width": 190,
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
   "seed": 120282798,
   "version": 1,
   "versionNonce": 1292493514,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "AhfS121X"
    },
    {
     "type": "arrow",
     "id": "paSXehLd"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "AhfS121X",
   "type": "text",
   "x": 105,
   "y": 470.0,
   "width": 180,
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
   "seed": 1555198668,
   "version": 1,
   "versionNonce": 1615670502,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "Controller",
   "rawText": "Controller",
   "originalText": "Controller",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "tLN24cq9",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "0jXDnuba",
   "type": "rectangle",
   "x": 330,
   "y": 450,
   "width": 190,
   "height": 60,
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
   "seed": 525600930,
   "version": 1,
   "versionNonce": 2068652203,
   "isDeleted": false,
   "boundElements": [
    {
     "type": "text",
     "id": "4UJeBSNG"
    },
    {
     "type": "arrow",
     "id": "czFcO6sq"
    }
   ],
   "updated": 1,
   "link": null,
   "locked": false
  },
  {
   "id": "4UJeBSNG",
   "type": "text",
   "x": 335,
   "y": 470.0,
   "width": 180,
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
   "seed": 1371632657,
   "version": 1,
   "versionNonce": 1505973137,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "/403 o /login",
   "rawText": "/403 o /login",
   "originalText": "/403 o /login",
   "fontSize": 16,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "middle",
   "containerId": "0jXDnuba",
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "2hHMXZ5S",
   "type": "arrow",
   "x": 310.0,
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
   "seed": 1528513531,
   "version": 1,
   "versionNonce": 892234471,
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
    "elementId": "IqUEBl0T",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "XyjFYN26",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "SfRAqgvA",
   "type": "arrow",
   "x": 490,
   "y": 135.0,
   "width": 210,
   "height": 0.0,
   "angle": 0,
   "strokeColor": "#1e1e1e",
   "backgroundColor": "transparent",
   "fillStyle": "solid",
   "strokeWidth": 2,
   "strokeStyle": "dashed",
   "roughness": 1,
   "opacity": 100,
   "groupIds": [],
   "frameId": null,
   "roundness": {
    "type": 2
   },
   "seed": 680818483,
   "version": 1,
   "versionNonce": 2092367482,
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
     210,
     0.0
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "XyjFYN26",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "ATsedW02",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "9yVRF8Vz",
   "type": "text",
   "x": 522.4,
   "y": 99.0,
   "width": 145.20000000000002,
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
   "seed": 1114981,
   "version": 1,
   "versionNonce": 78743219,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "recursos estáticos:\nno pasan por la cadena",
   "rawText": "recursos estáticos:\nno pasan por la cadena",
   "originalText": "recursos estáticos:\nno pasan por la cadena",
   "fontSize": 12,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "exb8aafy",
   "type": "arrow",
   "x": 310.0,
   "y": 170,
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
   "seed": 618271133,
   "version": 1,
   "versionNonce": 517613578,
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
    "elementId": "XyjFYN26",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "89mhSReK",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "KRlKF9yp",
   "type": "arrow",
   "x": 520,
   "y": 305.0,
   "width": 180,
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
   "roundness": {
    "type": 2
   },
   "seed": 1151905056,
   "version": 1,
   "versionNonce": 932384723,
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
     180,
     -20.0
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "89mhSReK",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "o1itHd9g",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "xTe5yHMV",
   "type": "text",
   "x": 567.65,
   "y": 271.5,
   "width": 84.7,
   "height": 17.5,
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
   "seed": 620563307,
   "version": 1,
   "versionNonce": 656541039,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "¿quién sos?",
   "rawText": "¿quién sos?",
   "originalText": "¿quién sos?",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "Xy7P3U2D",
   "type": "arrow",
   "x": 850.0,
   "y": 330,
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
   "seed": 1971505876,
   "version": 1,
   "versionNonce": 860897233,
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
    "elementId": "o1itHd9g",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "hG7epn9P",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "6MvcqCq6",
   "type": "arrow",
   "x": 850.0,
   "y": 460,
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
   "seed": 1112480335,
   "version": 1,
   "versionNonce": 1688882792,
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
    "elementId": "hG7epn9P",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "0Pt8GCgb",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "EiV05rd2",
   "type": "arrow",
   "x": 1000,
   "y": 420.0,
   "width": 80,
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
   "seed": 1609568053,
   "version": 1,
   "versionNonce": 1953997594,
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
     80,
     0.0
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "hG7epn9P",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "EgdpGfib",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "paSXehLd",
   "type": "arrow",
   "x": 310.0,
   "y": 380,
   "width": 115.0,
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
   "seed": 2040929932,
   "version": 1,
   "versionNonce": 1294866616,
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
     -115.0,
     70
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "89mhSReK",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "tLN24cq9",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "3SBstQyu",
   "type": "text",
   "x": 217.85,
   "y": 391.5,
   "width": 69.30000000000001,
   "height": 17.5,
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
   "seed": 1269243915,
   "version": 1,
   "versionNonce": 1590270599,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "permitido",
   "rawText": "permitido",
   "originalText": "permitido",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "top",
   "containerId": null,
   "lineHeight": 1.25,
   "autoResize": true
  },
  {
   "id": "czFcO6sq",
   "type": "arrow",
   "x": 310.0,
   "y": 380,
   "width": 115.0,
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
   "seed": 905208577,
   "version": 1,
   "versionNonce": 2088571195,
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
     115.0,
     70
    ]
   ],
   "lastCommittedPoint": null,
   "startBinding": {
    "elementId": "89mhSReK",
    "focus": 0,
    "gap": 4
   },
   "endBinding": {
    "elementId": "0jXDnuba",
    "focus": 0,
    "gap": 4
   },
   "startArrowhead": null,
   "endArrowhead": "arrow",
   "elbowed": false
  },
  {
   "id": "K3vbnQYE",
   "type": "text",
   "x": 336.7,
   "y": 391.5,
   "width": 61.60000000000001,
   "height": 17.5,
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
   "seed": 1957991882,
   "version": 1,
   "versionNonce": 39844684,
   "isDeleted": false,
   "boundElements": [],
   "updated": 1,
   "link": null,
   "locked": false,
   "text": "denegado",
   "rawText": "denegado",
   "originalText": "denegado",
   "fontSize": 14,
   "fontFamily": 1,
   "textAlign": "center",
   "verticalAlign": "top",
   "containerId": null,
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