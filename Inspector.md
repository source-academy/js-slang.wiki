# Inspector
This is the debugger module in js-slang. Unfortunately, it does not remove bugs for you. It does however allow you to inspect them. We aimed to have this quite frontend agnostic. 

## Breakpoints
The mental model we are using is: A breakpoint means that the interpreter will stop right before it. Whatever is highlighted is going to be evaluated next. And whatever is in the context right now will be exposed to the frontend.

## Setting breakpoints
Refer to `setBreakpointAtLine(lines[])` in `stdlib/inspector.ts`. `lines[]` would be an array (hash table is more appropriate), and if `lines[thisline] !== undefined` then it will break at `thisline`! In short this just means if you want to break on line 5 then just
```
lines = []
lines[5] = 'b'
setBreakpointAtLine(lines)
```

## Other functions
The only other function of note is `manualToggleDebugger`. This forces a pause and also wraps the context up nicely. You may not always need this. The current front end does use this to enforce stopping 

## `debugger;`
This is just achieved by enabling the statement and putting an entry inside `interpreter.ts` that just sets `context.runtime.break = true`.

## Scheduler
This is where the actual breaking happens. What happens is that the scheduler goes through each line, evaluating everything. The interpreter does the checking for breakpoints, and if there is a breakpoint then it will tell the scheduler, which will promptly just stop. It saves its state with the inspector module, which we can do because the whole of slang is in beautiful CPS and generator functions, and then returns with `suspended` mode. Do note that as far as slang is concerned, it is done. There is no way to unpause! The way you do it is actually by jump starting it with the saved state. Preferably you would have access to the context somewhere in the frontend and saved that. There is a convenient `resume()` function in js-slang you may want to look into. It is located in `index.ts`.

## Future work
- Stepping line by line?
- Increasing granularity to statement level? See chrome debugger
- Step in/out

