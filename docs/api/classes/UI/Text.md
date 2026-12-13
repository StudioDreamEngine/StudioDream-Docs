---
title: Text
description:
icon: studiodream/Text
---

# :studiodream-Text: Text

{{ inherits("Square") }}

{{ inherited_by(["TextButton", "TextInput"]) }}

An thing that display a text


## Properties

### TextSize:number { property }
``Accessible``

The size of the text that will be displayed

### TextScale:boolean { property }
``Accessible``

If this option is true, the text will be scale acording to the square size

### Text:boolean { property }
``Accessible``

Text that will be displayed on text thing

### Aling:Vector2 { property }
``Accessible``

Aligns the text on, center, left, right, top or down

### RenderClass:Vector2 { property }
``Accessible``

Object that handles rendering a piece of text


## Methods

### AttemptWrap(Size;Vector2):void { method }
``Accessible`` ``Internal``

Attempts wrap on text

### SetText(Text;Vector2):void { method }
``Accessible`` ``Internal``

Set text on Text thing

