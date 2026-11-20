# Testing

LOBridge has two test layers.

## C++ smoke test

```powershell
powershell -ExecutionPolicy Bypass -File native\build.ps1 -Test
```

It drives the Writer and Calc classes directly through their C++ interfaces, without COM registration. Expect the last line to read `ALL OK (0 failure(s))`. It needs LibreOffice available to start or connect to.

## .NET test project

`tests\net\LOBridge.Tests` is an xUnit project with 15 tests:

- **Writer:** page size, landscape, paragraph text and font size (with Unicode), `.docx` save, PDF export, opening a fixture, missing-file error
- **Calc:** `.xlsx` and `.csv` open, sheet name, used range, cell text and values, missing-file error
- **Registration:** ProgIDs and CLSIDs resolve to an existing DLL

The tests need the DLL to be registered first (see [[Registration]]). Run:

```powershell
powershell -ExecutionPolicy Bypass -File "C:\path\to\LOBridge\tests\net\tools\Run-Tests.ps1"
```

The script regenerates the interop assembly and runs `dotnet test`. The fixtures in `tests\net\LOBridge.Tests\Fixtures` are committed. To recreate them, run `tests\net\tools\New-Fixtures.ps1`.

---