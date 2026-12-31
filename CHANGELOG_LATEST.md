# BookCraft v0.5.1

## What is new

- Fixed, data loss: Calibre emptied libraries that BookCraft had created with `init`. New libraries are now built from the schema of your installed Calibre and keep their books. If you made a library with an older BookCraft, do not open it in Calibre; BookCraft refuses to write to it and tells you how to move it. The book files themselves are safe.
- `init` now needs an installed Calibre.
- Fixed: The programs start on a Windows without the Visual C++ runtime. Before, they needed `VCRUNTIME140.dll` and did not start on a fresh Windows.
- Fixed: No black console window beside the app.
- MCP server: works with clients on an older protocol version.
- New: a Windows installer.

## Downloads (Windows x64)

- `bookcraft-0.5.1-setup.exe`: installer for your user account, no admin rights needed.
- `bookcraft.exe`: the desktop window.
- `bookcraft-cli.exe`: command line and MCP server.
- `bookcraft-v0.5.1.mcpb`: extension for Claude Desktop.
- `SHA256SUMS.txt`: checksums.

The files are not code-signed. If Windows SmartScreen warns, choose More info > Run anyway.
