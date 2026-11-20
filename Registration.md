# Registration

COM servers are registered in `HKEY_CLASSES_ROOT`, so registration needs an elevated prompt.

```bash
regsvr32 "C:\LOBridge\native\bin\LOBridge.dll"
```

To remove it:

```bash
regsvr32 /u "C:\LOBridge\native\bin\LOBridge.dll"
```

Two ProgIDs are registered. The CLSIDs and IIDs match the .NET Framework library, but the ProgIDs are new. Code that creates objects by ProgID must use the new names:

| ProgID | CLSID | Class |
| --- | --- | --- |
| `LOBridge.Writer.App` | `{596EF499-A61F-4977-A257-D06A8C8D8E03}` | `WriterApp` |
| `LOBridge.Calc.App` | `{65ED3120-936C-4BEA-996E-C6C9CF35B179}` | `CalcApp` |

## Deploying to another machine

The DLL does not need the SDK at run time. Copy:

1. `LOBridge.dll`
2. The Visual C++ 2022 x64 redistributable, if the VC runtime is missing
3. Install LibreOffice 26.8.x on the target machine
4. Register the DLL with `regsvr32`

LOBridge finds LibreOffice in this order:

1. The `LIBREOFFICE_PROGRAM` environment variable
2. The `HKLM\SOFTWARE\LibreOffice\UNO\InstallPath` registry value
3. `C:\Program Files\LibreOffice\program`

---