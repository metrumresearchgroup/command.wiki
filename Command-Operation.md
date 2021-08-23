# Why do we need command?

The base `*exec.Cmd` in the standard library is difficult to wire up correctly. With the addition of IO convenience functions, we can do a lot more to extend `Cmd` into something that is transparent back to the original, while being easier to set up.

`cmd` seeks to smooth those quirks over and provide a simpler interface.

## Using with IO

`*cmd.Cmd` provides the functionality of `*exec.Cmd`, but it provides I/O wiring tools. It supports `Run`, `CombinedOutput`, and `Start`/`Wait` functions through embedding. 

Every other action you can take on an `exec.Cmd` is also possible through this embedded pass-through.

To run a program with interactive IO, you simply invoke this:

```go
	c := cmd.Command("vi")
	cmd.InteractiveIO().Apply(c)
	_ = c.Start() // ignoring err for demonstration purposes
	_ = c.Wait() 
```

To partially wire inputs and outputs, you can pass them into `WireIO` and it will handle the copies:

```go
	reader, writer, _ := os.Pipe()
	c := cmd.Command("vi")
	cmd.WireIO(reader, os.Stdout, os.Stderr).Apply(c)
	_ = c.Start()
	_, _ = fmt.Fprintln(writer, ":q!")
	_ = c.Wait()
```

## Process Control

It also adds a few `Kill` functions in the wrapper:

* `Kill()` kills immediately by first trying to cancel the context (if available), then sending a kill signal to the process if not.
* `KillTimer(d time.Duration)` waits on a `Sleep` before killing the process.
* `KillAfter(t time.Time)` waits until the specified time is reached before closing.

