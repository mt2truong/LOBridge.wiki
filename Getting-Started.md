# Getting Started

## Requirements

| Component | Version | Needed for |
| --- | --- | --- |
| Windows 10 or 11, x64 | | Everything |
| LibreOffice | 26.8.x | Running and building |
| LibreOffice SDK | 26.8.x | Building only |
| Visual Studio 2022 or newer, with C++ tools (x64) | | Building |
| .NET SDK | 10.0 | The sample and tests |

The SDK is not needed to run LOBridge. See [[Building]] for why.

## Steps

1. **Clone the repository.**

2. **Build the native DLL** (see [[Building]]):

   ```powershell
   cd LOBridge\native
   powershell -ExecutionPolicy Bypass -File build.ps1
   ```

3. **Register the DLL** from an elevated prompt (see [[Registration]]):

   ```powershell
   regsvr32 "C:\path\to\LOBridge\native\bin\LOBridge.dll"
   ```

4. **Generate the .NET interop assembly:**

   ```powershell
   powershell -ExecutionPolicy Bypass -File samples\net\tools\Generate-Interop.ps1
   ```

5. **Run the sample:**

   ```powershell
   cd samples\net\LOBridge.Sample
   dotnet run -c Release -- C:\temp\lobridge-out sample.csv
   ```

The sample writes `sample.docx` and `sample.pdf` to the output folder and prints the CSV contents.

---
