---
title: Base3D
description:
icon: studiodream/Base3D
---

# :studiodream-Base3D: Base3D

{{ inherits("Thing") }}

{{ inherited_by(["Camera", "Drawable3D"]) }}

Base class for all 3D objects

{{ abstract() }}

{{ notnewable() }}


## Properties

### Position:Vector3 { property }
``Accessible`` ``ReadOnly``

The ReadOnly Position of this 3D Object.

### Transform:Transform3D { property }
``Accessible`` ``Serialized``

The Transform of this object.

### Dynamic:boolean { property }
``Accessible`` ``Serialized``

If this object will be simulated by physics

