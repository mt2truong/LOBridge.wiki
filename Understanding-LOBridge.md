# Understanding LOBridge

A plain-language guide to what happens when a .NET call reaches LibreOffice.

## The three layers

1. **Your C# code** calls `new WriterAppClass()` and `app.NewDoc(...)`.
2. **`LOBridge.dll`** receives the call through COM, turns it into UNO requests and returns the result.
3. **`soffice.exe`** does the work: it creates documents, lays out pages, and saves and exports files.

## Vocabulary

| Term | Meaning |
| --- | --- |
| **COM** | Windows' binary standard for objects shared between languages |
| **CLSID / ProgID** | The identifiers `new` uses to find a COM class in the registry |
| **IDL** | The text file that describes the interfaces |
| **Type library (.tlb)** | Binary description of the interfaces, like .NET metadata |
| **HRESULT** | Status code returned by every COM method. `S_OK` is success |
| **UNO** | LibreOffice's API for documents, text, cells and settings |
| **Service** | A named UNO component, such as `com.sun.star.frame.Desktop` |
| **Component context** | UNO's root object, which gives access to all services |
| **Session** | LOBridge's wrapper around the context, the Desktop and its loader |

## What happens on `new WriterAppClass()`

1. Windows looks up the CLSID in the registry and loads `LOBridge.dll`.
2. The constructor calls `StartSession()`.
3. `StartSession()` connects to `localhost:2083`. If nothing listens there, it starts `soffice.exe --headless` with a private profile and retries for about 60 seconds.
4. It asks the office for the `Desktop` service and stores it in the Session.

## What happens on `Dispose()`

`EndSession()` releases the references. It does not stop the office, so `soffice.exe` keeps running after your program exits. This is deliberate, because the office may be shared with other callers.

## What the build does

| Step | Tool | Output |
| --- | --- | --- |
| Generate UNO headers | `cppumaker` (SDK) | `generated\include\` |
| Compile the IDL | `midl` | Interface headers, IID source, `.tlb` |
| Embed the type library | `rc` | Resource in the DLL |
| Compile sources | `cl` | `build\obj\` |
| Link | `link` | `bin\LOBridge.dll` |

Only the build needs the SDK. The DLL imports the UNO runtime DLLs (`sal3.dll`, `cppu3.dll`, `cppuhelper3MSC.dll`) from the LibreOffice `program` folder.

For a longer explanation, see the repository's `docs/UNDERSTANDING.md`.

---