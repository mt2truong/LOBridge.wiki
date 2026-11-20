# Known Issues

- **Automatic start of LibreOffice** is implemented but not verified from a clean machine with no office running.
- **In-process Desktop** crashes in the development environment, so LOBridge uses the out-of-process office only.
- **`CreateShape` and `GetRangeHeight`** are not implemented.
- **`SetTabStops`** writes points where LibreOffice expects 1/100 mm.
- **Behaviour differences** from the .NET Framework library are listed in `docs/API.md`.
- **Only tested on Windows 11 x64** with LibreOffice 26.8.x.

---