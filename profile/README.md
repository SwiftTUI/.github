# SwiftTUI

**Views, State, Observation, Gestures, and Animations: SwiftUI semantics, drawn in terminal cells.**

![Swift 6.4](https://img.shields.io/badge/Swift-6.4-F05138?logo=swift&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-macOS%20·%20Linux%20·%20Windows%20·%20WASI%20-1E90FF)
![Framework release](https://img.shields.io/badge/framework-0.25.0%20beta-DAA520)

TUI toolkits make you choose between a low-level draw loop and a widget
set with its own novel state story.  
SwiftTUI takes the declarative model SwiftUI has proven — that interface is a function of
state — and aims it at terminal cells. You declare views; the framework owns
layout, focus, redraw, and the terminal itself.

Under the hood, every frame is lowered through a strict, inspectable pipeline
(`resolve → measure → place → semantics → draw → raster → commit`), with no
global solver, virtual DOM, or `curses`. Layout is deterministic and every
frame is snapshot-testable.

**Terminal first, not terminal only.** When you need it, the same authored
`App` (same view tree, same `@State`, same `@FocusState`, etc.) compiles for
the browser as a static WASI bundle, for native macOS and iOS windows, and for Android.  
Hosts display and run the app natively — not through an emulated TTY. No `xterm.js`, no `libghostty`, etc.

## Project index

| What | Where |
| --- | --- |
| **Primary repo**: build a terminal app | [`SwiftTUI/swift-tui`](https://github.com/SwiftTUI/swift-tui) |
| **Run the web demo, read the intro** | <https://swifttui.sh> |
| **Quick-start**: the Counter App demo | [`SwiftTUI/swift-tui-counter-demo`](https://github.com/SwiftTUI/swift-tui-counter-demo) |
| &nbsp; | &nbsp; |
| **Read the documentation** | <https://swifttui.sh/docs/documentation/> |
| **Add feedback and ambient effects** | [`SwiftTUI/swift-tui-effects`](https://github.com/SwiftTUI/swift-tui-effects) |
| **Animate views as they appear and disappear** | [`SwiftTUI/swift-tui-transitions`](https://github.com/SwiftTUI/swift-tui-transitions) |
| **Embed terminal programs** | [`SwiftTUI/swift-tui-terminal-view`](https://github.com/SwiftTUI/swift-tui-terminal-view) |
| **Add charts & dashboards** | [`SwiftTUI/swift-tui-charts`](https://github.com/SwiftTUI/swift-tui-charts) |
| &nbsp; | &nbsp; |
| **Examples**: demo apps across all host platforms | [`SwiftTUI/swift-tui-examples`](https://github.com/SwiftTUI/swift-tui-examples) |
| **Embed in a website** | [`SwiftTUI/swift-tui-web`](https://github.com/SwiftTUI/swift-tui-web) |
| **Embed in SwiftUI** (macOS · iOS) | [`SwiftTUI/swift-tui-swiftui`](https://github.com/SwiftTUI/swift-tui-swiftui) |
| **Embed in Android** | [`SwiftTUI/swift-tui-android`](https://github.com/SwiftTUI/swift-tui-android) |

## Why SwiftTUI

- **State in, screen out.** Views are a pure function of your app's state:
  change a value and the runtime recomputes layout and rewrites exactly the
  cells that changed.
- **Useful components, focus based navigation, open styles.** Buttons, text fields, pickers, sliders,
  scroll views, and charts, with a focus engine, tab traversal, keyboard
  chords. You compose behavior instead of hand-routing key events to widgets.
  Every one of the 28 control and presentation families is an open style
  protocol, so one modifier restyles a control, a subtree, or the whole app.
- **Drawing and motion.** Compose arcs, shape clips, compatible path morphs,
  layered images, and finite GIF playback. Animate state, numeric text, and
  matched geometry on the terminal grid, with reduced-motion support.
- **Scrolling workspaces.** Combine lazy sections and multiple data sources,
  nest scroll panes, and retain authored state across tab switches. Lists and
  tables provide selection, tall rows, and embedded controls.
- **The terminal, negotiated for you.** Truecolor, Kitty and Sixel images,
  OSC 8 hyperlinks, and mouse reporting are probed per session and degrade
  gracefully; one binary is correct in kitty, a bare SSH session, or CI. You
  write views, not escape codes.
- **Developer ergonomics** Your app compiles into a single fast executable with checked
  concurrency. Layout and state are type-checked at build time, and tests render frames
  as integer-cell rasters without a TTY.
- **Batteries included, accessible by default.** Default builds provide accessibility
  flags `--reduce-motion`, `--cursor-follows-focus`, and even `--web` for a browser view.
  Terminal conveniences like `--no-color`, and `--ascii` are similarly bundled.

## Build with us

Explore [what you can build](https://swifttui.sh/capabilities/) and the
[task-oriented guides](https://swifttui.sh/guides/), including adapting a shared
interface to keyboard and touch input.

Development happens on GitHub and [Discord](https://discord.gg/8j35kYDFxn).
Come ask questions, show what you are building, or talk through a contribution.
