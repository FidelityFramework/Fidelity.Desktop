# Fidelity.Desktop

[Fidelity.Desktop.App](src/App.clef) opens a Wayland window for a splash screen or demo on Linux x86-64. Its `run` function takes a title, a background and two widgets. It sets up the display, presents the widgets and processes events until the window closes.

## Project files

[Fidelity.Desktop.fidproj](Fidelity.Desktop.fidproj) depends on [Fidelity.Desktop.Wayland.fidproj](Fidelity.Desktop.Wayland.fidproj). The Wayland project lists the Clef source and references two sibling projects.

- **Fidelity.Platform** supplies the Linux display connection, surfaces and graphics device.
- **Fidelity.UI** supplies the widgets, styling and renderer.

The current implementation supports Wayland only. A cross-platform window API remains a design goal.
