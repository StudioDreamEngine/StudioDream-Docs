---
title: Scheduler
description: Its a script global that schedules tasks, or delay your code
---
Its a script global that schedules tasks, or delay your code

### NewTask(Function;function;):Coroutine { method }

Runs separated from the main script task
#### Example

```lua
local Task = Scheduler.NewTask(function()
    print("Hello!")
end)
```

### QueueTask(Function;function;):Coroutine { method }

Start a new task on the start of the next frame, before anything runs
#### Example

```lua
local Task = Scheduler.QueueTask(function()
    print("Hello!")
end)
```

### NewTaskLoop(Function;function;):Coroutine { method }

Start a new scheduler task on an infinite loop
#### Example

```lua
local Task = Scheduler.NewTaskLoop(function()
    print("Hello! now i play every frame!!")
end)
```

### PauseTask(Coroutine;Coroutine;) { method }

Pauses an started task
#### Example

```lua
local Task = Scheduler.NewTask(function()
    print("Play Start...")
    Scheduler.Yield(3)
    print("Play after 3 seconds..")
end)
Scheduler.Yield(1)
Scheduler.PauseTask(Task) -- doesnt play "Play after 3 seconds.."
```

### CancelTask(Coroutine;Coroutine;) { method }

Cancels task forever
#### Example

```lua
local Task = Scheduler.NewTask(function()
    print("Play Start...")
    Scheduler.Yield(3)
    print("Play after 3 seconds..")
end)
Scheduler.Yield(1)
Scheduler.CancelTask(Task) -- never plays "Play after 3 seconds.."
```

### CreateTask(Function;function;):Coroutine { method }

Creates a new task
#### Example

```lua
local Task = Scheduler.CreateTask(function()
    print("Hello!")
end)
```

### DelayTask(Time;number; ,Function;function;):Coroutine { method }

Play a new task after the given time
#### Example

```lua
local Task = Scheduler.DelayTask(5,function()
    print("Hello! I play only after 5 seconds of my creation!")
end)
```

### IsRunning(Coroutine;Coroutine;):boolean { method }

Checks if a task is still running
#### Example

```lua
local Task = Scheduler.CreateTask(function()
    print("Hello!")
end)

print(Scheduler.IsRunning(Task)) -- true

-- OR

local Task = Scheduler.CreateTask(function()
    print("Hello!")
end)

Scheduler.PauseTask(Task)

print(Scheduler.IsRunning(Task)) -- false
```

### Yield(Time;number;) { method }

Yield task until it can be resumed, basically makes your script wait the given time before running again
#### Example

```lua
print("Hello!")
Scheduler.Yield(5)
print("Hello! (After 5 seconds remix)")
```

### RunTask(Coroutine;Coroutine;) { method }

Unpauses a task that used Scheduler.PauseTask
#### Example

```lua
local Task = Scheduler.CreateTask(function()
    print("Hello!")
    Scheduler.Yield(5)
    print("Hello! But not doing the remix joke")
end)

Scheduler.PauseTask(Task) -- Paused, prints "Hello!" but not "Hello! But not doing the remix joke"
Scheduler.RunTask(Task) -- Unpaused, will print "Hello! But not doing the remix joke" after 5 seconds
```