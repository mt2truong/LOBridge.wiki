# Architecture

```text
 .NET 10 caller (early-bound or dynamic)
        │  COM (dual interfaces, IDispatch)
        ▼
 LOBridge.dll                         (native/)
   src/com/      class factories, DllRegisterServer, type library
   src/writer/   Writer classes, one .h/.cpp per class
   src/calc/     Calc classes, one .h/.cpp per class
   src/uno/      Session: office connection (StartSession, EndSession)
   src/common/   COM plumbing, appSettings, ZIP and DEFLATE reader
        │  UNO C++ API (cppu, cppuhelper, sal)
        ▼
 soffice.exe (separate process, socket port 2083)
```

## Key decisions

- **One DLL, out-of-process office.** An office started inside the DLL crashed in this environment, so LOBridge always connects to a separate `soffice.exe`.
- **Contract from IDL.** `idl\LOBridge.idl` defines every interface, and `midl` generates the C++ declarations and the embedded type library. Dispatch goes through the type library, so there is no hand-written dispatch table.
- **Stable identifiers.** IIDs and CLSIDs match the .NET Framework library, so existing COM type information still applies. The ProgIDs changed to `LOBridge.Writer.App` and `LOBridge.Calc.App`, so callers must update the ProgID they use.
- **Names follow LibreOffice.** C++ namespaces are `writer` and `calc`, and COM interfaces are `IWriter*` and `ICalc*`. Nothing in the names refers to the .NET Framework application.
- **Session.** `Session` holds the three UNO objects every method needs: the component context, the Desktop and its loader. `StartSession` builds it. See [[Understanding LOBridge]].

## Folder layout

| Folder | Contents |
| --- | --- |
| `native/idl/` | IDL contract, `.def` exports, `.rc` resource |
| `native/src/common/` | COM plumbing, configuration, ZIP reader |
| `native/src/uno/` | Office connection |
| `native/src/com/` | DLL entry points |
| `native/src/writer/` | Writer classes |
| `native/src/calc/` | Calc classes |
| `native/tests/native/` | C++ smoke test |
| `samples/net/` | .NET 10 sample |
| `tests/net/` | .NET 10 test project and fixtures |
| `docs/` | Documentation |

---