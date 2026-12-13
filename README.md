# Maker napló

Aurél barkács- és tervezési naplója (FreeCAD, Photoshop, 3D nyomtatás). GitHub Pages + Jekyll.

## Új bejegyzés
Új fájl a `_posts/` mappába `ÉÉÉÉ-HH-NN-cim.md` néven, ilyen fejléccel:

```yaml
---
layout: post
title: "Cím"
summary: "Egy mondatos összefoglaló"
cover: /assets/img/kep.jpg   # opcionális
tags: [FreeCAD, 3D nyomtatás]
files:                        # opcionális letöltések
  - name: "Modell (FCStd)"
    path: /assets/files/modell.FCStd
---
```
