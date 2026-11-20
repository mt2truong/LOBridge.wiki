# Building

## Build the native DLL

Run from `native\`:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1          # builds bin\LOBridge.dll
powershell -ExecutionPolicy Bypass -File build.ps1 -Test    # also runs the C++ smoke test
```

If your SDK is not at the default location, add `-SdkDir "D:\path\to\LibreOffice\sdk"`.

The script:

1. Loads the x64 Visual Studio environment.
2. Generates the UNO C++ headers into `native\generated\include` (first build only, uses `cppumaker`).
3. Compiles `idl\LOBridge.idl` with `midl`, which produces the C++ interface declarations, the IID definitions and the type library.
4. Embeds the type library with `rc`.
5. Compiles every file under `native\src\` and links `bin\LOBridge.dll`.

## Generate the .NET interop assembly

```powershell
powershell -ExecutionPolicy Bypass -File samples\net\tools\Generate-Interop.ps1
```

This runs the x64 `TlbImp.exe` on `native\generated\LOBridge.tlb` and writes `Interop.LOBridge.dll` into the sample's `lib` folder. Run it again whenever `LOBridge.idl` changes.

## Clean up

- `native\generated`, `native\build` and `native\bin` are rebuilt on the next run and can be deleted.
- To stop the LibreOffice instance used by the bridge (port 2083):

  ```powershell
  Get-NetTCPConnection -LocalPort 2083 -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
  ```

---