# Changelog

## 0.3.5

- Dependencies updated.

## 0.3.4

- On Windows the plugin needs no Visual C++ Redistributable any more: the C runtime is built into it.
- Dependencies updated.

## 0.3.3

- A page's words can never become a tag, and history, bookmarks and form values read back without escapes.
- Needs sicompass 0.2.4.
- Intel macs are not built any more.

## 0.3.2

- On Windows, a Chrome left running on the plugin's profile is ended, and Chrome no longer outlives the plugin, so the browser starts again.

## 0.3.1

- Maintenance release. Nothing changes in the plugin itself.

## 0.3.0

Web Browser is a program of its own now, instead of a sandboxed WebAssembly component.
Sicompass starts it and talks to it, one per tab, and it runs with your rights, so
its entry in the Store says what it does before you install it, and installing it is
your approval.

- It starts your Chrome, Chromium or Edge. A second tab that wants the browser now says it is open in another tab, instead of starting a second Chrome on the same profile.
- One build for each of Linux (x86_64 and arm64, static), macOS (Apple Silicon and
  Intel) and Windows.
- Needs a Sicompass that runs plugin programs. An older Sicompass keeps the 0.2
  version it has.
