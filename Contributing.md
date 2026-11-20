# Contributing

1. Open an issue before making large changes.
2. Build with `build.ps1 -Test` and confirm `ALL OK`.
3. Keep the IIDs, CLSIDs and ProgIDs unchanged. They are part of the compatibility contract.
4. Update `docs/API.md` when the IDL changes, and regenerate the interop assembly.
5. Run the .NET tests with a registered DLL before opening a pull request.

Pull requests are welcome. Keep each change to one class or one feature so it is easy to review.