# Troubleshooting

## `Class not registered` (0x80040154)

The DLL is not registered. Run `regsvr32` from an elevated prompt (see [[Registration]]).

## `Retrieving the COM class factory ... failed`

The registered DLL path points to a file that has moved or been deleted. Unregister with `regsvr32 /u` using the old path, then register the new one.

## The test or sample hangs at start

LibreOffice may not be listening on port 2083, and the automatic start has not been verified from a clean state. Start it manually:

```powershell
"C:\Program Files\LibreOffice\program\soffice.exe" --headless --accept="socket,host=localhost,port=2083;urp;StarOffice.ServiceManager"
```

## `URE_BOOTSTRAP` crashes

Long paths in `URE_BOOTSTRAP` crash the bootstrap. LOBridge uses the 8.3 short path of `fundamental.ini` to avoid this. Keep LibreOffice in its default folder, or set `LIBREOFFICE_PROGRAM`.

## The PowerShell `-File` argument does not exist

The path is relative to the current folder. Use the full path to the script, in quotes.

## Stopping the office

```powershell
Get-NetTCPConnection -LocalPort 2083 -State Listen | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

More entries are in the repository's `docs/TROUBLESHOOTING.md`.

---