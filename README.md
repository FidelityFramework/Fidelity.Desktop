# Desktop

[Desktop.App](src/App.clef) opens a Wayland window for a splash screen or demo on Linux x86-64. Its `run` function takes a title, a background and two widgets. It sets up the display, presents the widgets and processes events until the window closes.

[Issues](https://forge.brdpt.dev/FidelityFramework/Desktop/issues) | [Milestones](https://forge.brdpt.dev/FidelityFramework/Desktop/milestones)

> **Marked for deletion:** This one-off host repository is scheduled for deletion once [FidelityFramework/UI](https://forge.brdpt.dev/FidelityFramework/UI) `M2` absorbs the Linux Wayland host under `UI/src/Hosts/Linux/Wayland/` (tracked in [UI#13](https://forge.brdpt.dev/FidelityFramework/UI/issues/13)).

## Project files

[Desktop.fidproj](Desktop.fidproj) depends on [Desktop.Wayland.fidproj](Desktop.Wayland.fidproj). The Wayland project lists the Clef source and references two sibling projects.

- **Platform** supplies the Linux display connection, surfaces and graphics device.
- **UI** supplies the widgets, styling and renderer.

The current implementation supports Wayland only. A cross-platform window API remains a design goal.
