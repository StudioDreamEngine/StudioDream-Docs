---
title: ClassicObject
description:
icon: studiodream/ClassicObject
---

# :studiodream-ClassicObject: ClassicObject

{{ inherits("Object") }}

{{ inherited_by(["Thing"]) }}

Base class for all objects that use a class system. (https://github.com/rxi/classic)

{{ abstract() }}

{{ notnewable() }}


## Methods

### extend():ClassicObject { method }
``Accessible`` ``Internal``

Extends the class, enabling for more features to be added on top of this class

### is(OtherObject;string):boolean { method }
``Accessible`` ``Internal``

Checks if this object is the same type as OtherObject by comparing metatables

