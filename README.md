# Fidelity.Desktop

[Fidelity.Desktop.App](src/App.clef) opens a Wayland window for a splash screen or demo on Linux x86-64. Its `run` function takes a title, a background and two widgets. It sets up the display, presents the widgets and processes events until the window closes.

## Project

Use [Fidelity.Desktop.Wayland.fidproj](Fidelity.Desktop.Wayland.fidproj) to inspect the Clef implementation. It references two sibling projects.

- **Fidelity.Platform** supplies the Linux display connection, surfaces and graphics device.
- **Fidelity.UI** supplies the widgets, styling and renderer.

The older `Fidelity.Desktop.fidproj` and `Fidelity.Desktop.fsproj` list F# files that are absent from this checkout. The cross-platform window API described by those projects is a design goal. The Wayland implementation has its own entry point and dependencies.
