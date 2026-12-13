---
title: BaseScript
description:
icon: studiodream/BaseScript
---

# :studiodream-BaseScript: BaseScript

{{ inherits("Thing") }}

{{ inherited_by(["RequirableScript", "Script"]) }}

This is the base class for all scripts

{{ abstract() }}

{{ notnewable() }}


## Properties

### ScriptContents:Vector2 { property }
``Internal``

Content inside the script.

### ScriptTask:Task { property }
``Internal``

The current task object the script is running under.

### Require:table { property }
``Internal``

Script contents after initalization.


## Methods

### Load():ScriptContents { method }
``Accessible`` ``Internal``

Initalize the script and return a table.

