---
title: Audio
description:
icon: studiodream/Audio
---

# :studiodream-Audio: Audio

{{ inherits("Audio") }}

{{ inherited_by(["Audio"]) }}

Audio thing


## Properties

### DoesLoop:boolean { property }
``Accessible``

Makes the audio loop if true

### Volume:number { property }
``Accessible``

Volume of the Resource audio

### Duration:number { property }
``Accessible``

Total seconds the audio Handles

### TimePosition:number { property }
``Accessible``

Time position of the audio

### StoppedPlaying:Signal { property }
``Accessible``

Send a signal to the connected functions when the audio stops playing


## Methods

### Play():void { method }
``Accessible``

Plays the Resource audio attached

### Stop():void { method }
``Accessible``

Stops the audio and Rewinds it

### Rewind():void { method }
``Accessible``

Make audio seek from the start

### Pause():void { method }
``Accessible``

Pauses the audio

