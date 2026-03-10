# Fidelity.Desktop

Unified desktop application API for Fidelity applications.

## Overview

Fidelity.Desktop provides a **platform-agnostic API** for building desktop applications. It defines common abstractions that are implemented by platform-specific backend packages.

```
Your Application
       │
       ▼
Fidelity.Desktop          ← Unified API (this library)
       │
       ├─► Fidelity.Desktop.GTK   ← GTK4 backend
       └─► Fidelity.Desktop.Qt    ← Qt6 backend (future)
```

## Design Principles

1. **No platform lock-in**: Switch backends by changing a dependency
2. **Compile-time selection**: Backend chosen via `.fidproj`, not runtime
3. **FFI packages, not intrinsics**: Compiler stays UI-agnostic
4. **Minimal API**: Only common operations that all backends support

## Usage

1. **Add unified dependency**:

```toml
# In your .fidproj
[dependencies]
Fidelity.Desktop = { path = "../Fidelity.Desktop" }
Fidelity.Desktop.GTK = { path = "../Fidelity.Desktop.GTK" }  # Backend
```

2. **Use the unified API**:

```fsharp
open Fidelity.Desktop

let main () =
    Application.init ()

    let window = Window.create "My App"
    Window.setSize window 800 600
    Window.show window

    Application.run ()
```

## API Surface

### Application Lifecycle

```fsharp
module Application =
    val init: unit -> unit
    val run: unit -> unit
    val quit: unit -> unit
```

### Window Management

```fsharp
module Window =
    val create: title:string -> WindowHandle
    val setTitle: WindowHandle -> string -> unit
    val setSize: WindowHandle -> width:int -> height:int -> unit
    val show: WindowHandle -> unit
    val hide: WindowHandle -> unit
    val close: WindowHandle -> unit
```

### Events

```fsharp
module Events =
    val onClose: WindowHandle -> (unit -> unit) -> unit
    val onResize: WindowHandle -> (int -> int -> unit) -> unit
```

## Backend Implementation

Each backend package implements the Fidelity.Desktop interfaces using platform-specific calls:

### GTK Backend

```fsharp
// Fidelity.Desktop.GTK
module WindowImpl =
    let create title =
        let gtkWindow = GTK.windowNew ()
        GTK.windowSetTitle gtkWindow title
        { NativePtr = gtkWindow }
```

### Qt Backend (Future)

```fsharp
// Fidelity.Desktop.Qt
module WindowImpl =
    let create title =
        let qWidget = Qt.QWidget_new ()
        Qt.QWidget_setWindowTitle qWidget title
        { NativePtr = qWidget }
```

## Related Projects

- **Fidelity.Platform**: Low-level OS bindings
- **Fidelity.WebView**: WebView widget integration
- **Fidelity.Signal**: Reactive state management

## Building

```bash
firefly compile Fidelity.Desktop.fidproj
```
