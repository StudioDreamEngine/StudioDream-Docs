---
title: Environment
description:
icon: studiodream/Environment
---

# :studiodream-Environment: Environment

{{ inherits("Container") }}

a container that can be used to display 3D Objects


## Properties

### Viewport:Thing { property }
``Accessible`` ``Internal`` ``ReadOnly``

the Current attached Viewport, Set by the viewport itself.

### Camera:Camera { property }
``Accessible``

the Current attached Camera

### StepPhysics:boolean { property }
``Accessible``

If the physics in this Environment should be stepped each frame.

### Gravity:Vector3 { property }
``Accessible``

The direction and strength of the gravity as a Vector3

### DreamWorld:DreamObject { property }
``Internal``

The 3DreamEngine world object

### PhysicsWorld:btDiscreteDynamicsWorld { property }
``Internal``

The Bullet physics world

### PhysicsBodies:table { property }
``Internal``

List of current bodies within the PhysicsWorld


## Methods

### Raycast(Origin;Vector3,Direction;Vector3):CastResult { method }
``Accessible``

Shoots a raycast based at given origin position and direction position.

### RemoveBody(Child;Drawable3D):void { method }
``Accessible`` ``Internal``

Removes the physics body of the child object

### HandlePhysicsHierachy(Child;Drawable3D):void { method }
``Accessible`` ``Internal``

Handle the addition of this child to the PhysicsWorld if needed

### ManageWorldHierachy():{Drawable3D} { method }
``Accessible`` ``Internal``

Manages general stuff regarding the objects within DreamWorld, PhysicsWorld and PhysicsBodies

### PostStep():void { method }
``Accessible`` ``Internal``

Handles anything that needs to happen after a physics step, usually regarding updating transforms

