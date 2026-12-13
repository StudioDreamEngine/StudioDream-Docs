---
title: Thing
description:
icon: studiodream/Unknown
---

# :studiodream-Unknown: Thing

{{ inherits("ClassicObject") }}

{{ inherited_by(["Base3D", "BaseGui", "BaseScript", "Container", "Material"]) }}

This is the base class for all things

{{ abstract() }}

{{ notnewable() }}


## Properties

### Serializable:boolean { property }
``Internal``

If this object will be saved to a file

### TruelySerializable:boolean { property }
``Internal``

If this object or its parent is Serializable, currently only updated when re-parented

### Parent:Thing { property }
``Accessible`` ``Serialized``

The Parent of this object.

### Proxy:ThingProxy { property }
``Internal``

Useful for things such as the properties tab, script calls, and serialization, more info is provided in the documentation for ThingProxy.

### Name:string { property }
``Accessible`` ``Serialized``

The Name of this object.

### Explorer:table { property }
``Accessible`` ``Internal``

Special Properties for how this object should be displayed in the explorer

### UUID:string { property }
``Accessible`` ``Internal``

The Unique ID given to this object

### NumericalID:number { property }
``Accessible`` ``Internal``

Secondary ID, potentially used for debugging, i forgot why we have this


## Methods

### BindConstraint():void { method }
``Accessible`` ``Internal``

Missing Documentation!

### SetConstraint():void { method }
``Accessible`` ``Internal``

Missing Documentation!

### UnbindConstraints():void { method }
``Accessible`` ``Internal``

Missing Documentation!

### FindConstraintOfType():void { method }
``Accessible`` ``Internal``

Missing Documentation!

### SetAttribute(Name;string,Value;any):void { method }
``Accessible``

Allows you to store extra data in an object as an attribute

### GetAttribute(Name;string):any { method }
``Accessible``

Gets an attribute

### RemoveAttribute(Name;string):void { method }
``Accessible``

Removes an attribute

### GetProperty(Property;string):any { method }
``Accessible`` ``Internal``

Get either the property or the override for it

### FindFirstAncestorWithClass(Class;string):Thing { method }
``Accessible``

Goes up in the tree until it finds a Thing that matches the specified class

### Is():boolean { method }
``Accessible``

Checks if this thing

### GetParentCallback():void { method }
``Accessible`` ``Internal``

Missing Documentation!

### IsSerializable():boolean { method }
``Accessible``

Returns TruelySerializable

### CheckRecursion(NewParent;Thing):string { method }
``Accessible`` ``Internal``

Function used by SetParent to check if parenting to ``NewParent`` will cause a recursive parent to occur

### SetParent(NewParent;Thing):boolean { method }
``Accessible``

Sets the parent of the object

### DescendantOf():boolean { method }
``Accessible``

Missing Documentation!

### IsA(Check;{Thing}):boolean { method }
``Accessible``

Checks if thing class Is A certan class

### GetChildren():{Thing} { method }
``Accessible``

Returns a table of all the children inside the thing, that does not include children inside the children

### GetDescendants():{Thing} { method }
``Accessible``

Returns a table of everything inside the thing

### FindFirstChild(Filter;{Thing}):void { method }
``Accessible``

Missing Documentation!

### ClearAllChildren(Filter;table):void { method }
``Accessible``

Clears all children inside thing

