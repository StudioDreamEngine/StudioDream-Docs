---
title: Drawable3D
description:
icon: studiodream/Drawable3D
---

# :studiodream-Drawable3D: Drawable3D

{{ inherits("Base3D") }}

Base class for all 3D objects that can be drawn to the screen

{{ abstract() }}

{{ notnewable() }}


## Properties

### Drawable:DreamObject { property }
``Internal``

Internal 3DreamEngine object for this Drawable.

### Outline:boolean { property }
``Serialized``

If this Drawable should have an outline effect

### Scale:Vector3 { property }
``Accessible`` ``Serialized``

The scale of this Drawable

### Size:Vector3 { property }
``Accessible``

The readonly bounding size of this Drawable

