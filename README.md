<p align="center"><img src=".github/header.svg" alt="blood-clicks: Right, middle and side mouse clicks" width="100%"></p>

# blood-clicks

[![CI](https://github.com/msalexms/blood-clicks/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-clicks/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-clicks?color=d3202f)](https://github.com/msalexms/blood-clicks/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20X11-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-clicks.svg)](https://bloodpkg.org/pkg/msalexms/blood-clicks/)

**Clicks of the right, middle and side buttons of the mouse, for [Blood](https://github.com/anomalyco/blood) programs.**

For a window made by a toolkit that doesn't tell about all of them. Blood's own `ui` tells about the right and the middle one since 0.0.26, but not about the side ones: see [below](#with-bloods-ui). With it a program can have context menus, paste with the right button or close tabs with the middle one, while the toolkit's window and connection stay as they were.

## Features

- Right, middle, back and forward buttons, with the place of the click and whether Shift or Ctrl were down.
- Windows, and Linux with X11.
- Works under window managers that ask for the same buttons on the windows, such as Openbox.
- Several windows at once.
- The window in front of the program, for when the toolkit doesn't tell its handle.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.2.1`](https://github.com/msalexms/blood-clicks/tree/v0.2.1); with Blood 0.0.19, [`v0.2.0`](https://github.com/msalexms/blood-clicks/tree/v0.2.0). Those two only work as a package of your workspace: Blood refuses them as a `.Git` dependency. Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep {
        name: "clicks",
        source: .Git { url: "https://github.com/msalexms/blood-clicks", tag: "v0.2.3" },
        allow_ffi: true,
        allow_callbacks: ["blood_clicks_proc"],
    },
]
```

Then `blood pkg lock`. Provide `clicks.ClickSys` in `main`. On Linux it links with `libxcb` (`libxcb1-dev` in Debian and Ubuntu), which Blood's `ui` needs too.

## Quick start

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

## Guide

A click is a button that goes down and up inside the window, and is told when it goes up. `x` and `y` are pixels from the top left corner of its inside: divide them by the scale of the window if your toolkit measures in points.

### Waking up

On Windows a click is a message to the window, so a loop that waits for messages wakes up with it. On Linux it comes by another connection to the X server, so a loop that waits has to look now and then: 50 ms is not noticed.

### With Blood's `ui`

Since Blood 0.0.26, `ui` also tells the scene about the right and the middle button. On Windows a click of them then arrives twice, here and there, and the scene may do something with it, such as closing a list that is open. If you take them here and your program reads the events of the window itself, leave these out before they get to the scene:

```blood
/// Whether it is the right or the middle button, which this program takes with `clicks`.
fn is_other(ev: ui.engine.HostEvent) -> bool {
    (ev.kind == ui.engine.EV_DOWN || ev.kind == ui.engine.EV_UP) && (ev.mods & ui.engine.BUTTON_MASK) != 0
}
```

On Linux with X11 they only arrive here. If the right and the middle button are all you need, use those of `ui`: they work on Wayland too.

### How it works

- **Windows:** `watch` adds a procedure of its own to the window with `SetWindowSubclass`, which leaves the toolkit's in place. It keeps up to eight clicks as properties of the window, so there is nothing global, and the messages go on to the toolkit.
- **Linux:** `open` connects to the X server on its own, and `watch` asks it with `GrabButton` for those buttons on the window. The toolkit's connection isn't touched. When the window manager has them already, as Openbox does, it asks on an invisible window inside it instead. `front` finds the window with `_NET_WM_PID`, which the toolkit has to set.

## API

| API | What it does |
| --- | --- |
| `open()` | Starts. `None` where these clicks can't be known |
| `Clicks.front()` | The window of this program that has the keyboard, or 0 |
| `Clicks.watch(window)`, `Clicks.watches(window)` | Watches an `HWND` on Windows, or a window of the X server on Linux |
| `Clicks.take()` | The next `Click`: `window`, `button`, `x`, `y`, `shift` and `ctrl` |
| `Clicks.forget(window)`, `Clicks.keep(windows)` | Stops watching one, or all but those |
| `Clicks.close()` | Stops everything |
| `Button` | `Middle`, `Right`, `Back`, `Forward` |

## Platforms

| System | Support |
| --- | --- |
| Windows | Yes |
| Linux with X11 | Yes |
| Linux with Wayland only | No: `open` returns `None` |
| macOS | No: `open` returns `None` |

## Limits

- Not on Wayland: there a program only gets the mouse through the connection that made the window, which the toolkit keeps. With an X server too, `open` works but finds nothing.
- On Windows the window must be one of the calling thread.
- At most eight clicks wait on a Windows window; more than these are lost.
- On Linux, under a window manager such as Openbox, a window made of smaller ones loses its left clicks on those: watch the small one. Blood's `ui` makes only one.
- On Linux a click with Alt or the Windows key goes to the window manager, not here.
- On Linux a program that runs in the window and asked X for these buttons doesn't get them any more.

## Development

```sh
blood test
```

The tests that click on hidden windows need Windows; the ones that read X11 events run anywhere. In GitHub Actions, on Linux, [`examples/follow`](examples/follow) also gets real clicks, with and without a window manager.

## Related

- [blood-filedrop](https://github.com/msalexms/blood-filedrop): files dropped on a window from the Windows Explorer.
- [blood-frameless](https://github.com/msalexms/blood-frameless): windows without the title bar of the system.
- [blood-frost](https://github.com/msalexms/blood-frost): acrylic or mica behind a translucent window.

## Licence

MIT, see [LICENSE](LICENSE).
