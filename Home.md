# LOBridge

LOBridge is a native C++ COM server that gives .NET 10 access to LibreOffice's UNO API. It exposes Writer (Word-compatible) and Calc (Excel-compatible) as COM objects, so .NET code can create documents, save `.docx` and export PDF, and read spreadsheets.

**Why native C++?** The managed UNO bridge shipped in the LibreOffice SDK does not work with .NET 5 and later. LOBridge talks to LibreOffice from native code and presents a COM surface that any .NET version can use.

**Status: experimental.** The Writer and Calc test suites pass on the development machine. Automatic start of LibreOffice and registration on other machines are not yet verified. See [[Known Issues]].

## Pages

- [[Getting Started]]: install, build, register and run the sample
- [[Building]]: build the native DLL and generate the .NET interop assembly
- [[Registration]]: register the COM server and deploy it to another machine
- [[Using from .NET]]: a minimal example, plus how the COM objects are used
- [[API Reference]]: every interface and method
- [[Testing]]: the C++ smoke test and the .NET test project
- [[Architecture]]: how the layers fit together
- [[Understanding LOBridge]]: a beginner's guide to COM, UNO and the code
- [[Troubleshooting]]: known problems and their workarounds
- [[Known Issues]]
- [[Contributing]]

---