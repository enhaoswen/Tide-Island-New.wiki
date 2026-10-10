# Tide Island

### What is Tide Island?

Tide Island is a lightweight desktop widget for Wayland, inspired by Apple's Dynamic Island.

### Why are we making a new version?

We want better performance, lower resource usage, and more room for future development.

Unlike the previous Quickshell-based version, the new Tide Island uses a native OpenGL renderer, removing the QML component system, JavaScript runtime, and Qt dependencies.

### Design Philosophy

Tide Island follows a few simple principles:

- **Lightweight:** Minimize unnecessary dependencies and memory usage.
- **Performance:** Use hardware-accelerated rendering and event-driven updates.
- **Flexibility:** Keep the architecture modular and extensible.
- **Simplicity:** Avoid unnecessary abstraction and complexity.

### Architecture

Tide Island is written primarily in modern C++ and uses OpenGL for rendering, Wayland for desktop integration, and FreeType and HarfBuzz for text rendering.

The new architecture gives us more direct control over rendering, animations, memory usage, and resource management.

### Document
