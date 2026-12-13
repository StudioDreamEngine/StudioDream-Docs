---
title: TextInput
description:
icon: studiodream/TextInput
---

# :studiodream-TextInput: TextInput

{{ inherits("Text") }}

TextInput is a writable Text Thing


## Properties

### Hovering:boolean { property }
``Accessible``

If the mouse is hovering TextInput, it will be set to true

### FocusStart:Signal { property }
``Accessible``

Send a signal to connected functions if the TextInput starts typing

### FocusEnd:Signal { property }
``Accessible``

Send a signal to connected functions if the TextInput ends typing

### Placeholder:Signal { property }
``Accessible``

Placeholder is a text that is gonna be shown while you type nothing on TextInput


## Methods

### HandleKeys():void { method }
``Accessible`` ``Internal``

Removes a letter of text in TextInput if pressed or is holding Backspace key

