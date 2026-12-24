# blood-clicks

**Clicks of the right, middle and side buttons of the mouse, for [Blood](https://github.com/anomalyco/blood) programs.** For a window made by a toolkit that only tells about the left button, such as Blood's own `ui`. With it a program can have context menus, paste with the right button or close tabs with the middle one.

```blood
namespace viewer

/// Call it on each turn of the window's loop, with what `clicks.open()` gave.
fn look(mut mouse: clicks.Clicks) needs { clicks.ClickSys, std.sys.Stdio } {
    // The window in front, if it is ours. Watching it again changes nothing.
    let _ = mouse.watch(mouse.front())
    while mouse.take() is .Some(click) {
        let line = "${click.button} at ${click.x}, ${click.y}\n"
        try { std.sys.Stdio.write_out(std.bytes.of_str(line))? } catch { _ => {} }
    }
}
```

## Install

Requires Blood 0.0.19. Add to your `package.blood`:

```blood
deps: [
    Dep {
        name: "clicks",
        source: .Git { url: "https://github.com/msalexms/blood-clicks", tag: "v0.2.0" },
        allow_ffi: true,
        allow_callbacks: ["blood_clicks_proc"],
    },
]
```

Then `blood pkg lock`. Provide `clicks.ClickSys` in `main`. On Linux it links with `libxcb` (`libxcb1-dev` in Debian and Ubuntu), which Blood's `ui` needs too.

## Use

| Function | Does |
| --- | --- |
| `open()` | Starts. `None` where these clicks can't be known |
| `front()` | The window of this program that has the keyboard, or 0. For when the toolkit doesn't tell its windows |
| `watch(window)` | Watches an `HWND` on Windows, or a window of the X server on Linux |
| `take()` | The next click: `window`, `button`, `x`, `y`, `shift` and `ctrl` |
| `forget(window)`, `keep(windows)` | Stop watching one, or all but those |
| `close()` | Stops everything |

A click is a button that goes down and up inside the window, and is told when it goes up. `x` and `y` are pixels from the top left corner of its inside: divide them by the scale of the window if your toolkit measures in points.

**Waking up.** On Windows a click is a message to the window, so a loop that waits for messages wakes up with it. On Linux it comes by another connection to the X server, so a loop that waits has to look now and then: 50 ms is not noticed.

## How it works

- **Windows:** `watch` adds a procedure of its own to the window with `SetWindowSubclass`, which leaves the toolkit's in place. It keeps up to eight clicks as properties of the window, so there is nothing global, and the messages go on to the toolkit.
- **Linux:** `open` connects to the X server on its own, and `watch` asks it with `GrabButton` for those buttons on the window. The toolkit's connection isn't touched. When the window manager has them already, as Openbox does, it asks on an invisible window inside it instead. `front` finds the window with `_NET_WM_PID`, which the toolkit has to set.

## Limits

- **Not on Wayland:** there a program only gets the mouse through the connection that made the window, which the toolkit keeps. `open` returns `None`, or finds nothing if there is an X server too.
- On Windows the window must be one of the calling thread.
- On Linux, under such a window manager, a window made of smaller ones loses its left clicks on those: watch the small one. Blood's `ui` makes only one.
- On Linux a click with Alt or the Windows key goes to the window manager, not here. A program that runs in the window and asked X for these buttons doesn't get them any more.
- macOS: `open` returns `None`.

## Develop

`blood test` clicks on hidden windows on Windows, and reads events of X11 anywhere. In GitHub Actions, `examples/follow` also gets real clicks on Linux, with and without a window manager.
