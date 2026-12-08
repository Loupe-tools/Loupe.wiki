[Loupe wiki](https://github.com/Loupe-tools/Loupe/wiki) › [Features](https://github.com/Loupe-tools/Loupe/wiki#features)

Every kind of file Loupe opens, with its extensions and the page that says what Loupe does with it. Loupe goes by a file's bytes, so a renamed file, or one with no extension, opens the same way. Any other file opens as text or a hex dump.

## Documents

| Kind | Extensions | Detail |
|---|---|---|
| Word, Excel, PowerPoint | `.docx` `.docm` `.xlsx` `.xlsm` `.xlsb` `.pptx` `.pptm`; 97–2003: `.doc` `.xls` `.ppt` | [Documents & Office](https://github.com/Loupe-tools/Loupe/wiki/Documents-and-Office) |
| OpenDocument | `.odt` `.ods` `.odp` | [Documents & Office](https://github.com/Loupe-tools/Loupe/wiki/Documents-and-Office) |
| Office documents saved as text | Flat OPC `.xml`, Word 2003 XML, MHT | [Saved as text](https://github.com/Loupe-tools/Loupe/wiki/Cross-cutting-analysis#office-documents-saved-as-text) |
| RTF | `.rtf` | [RTF](https://github.com/Loupe-tools/Loupe/wiki/Documents-and-Office#rtf) |
| OneNote | `.one` | [OneNote](https://github.com/Loupe-tools/Loupe/wiki/Documents-and-Office#onenote) |
| PDF | `.pdf` | [PDF](https://github.com/Loupe-tools/Loupe/wiki/PDF) |
| Excel web query, SYLK sheet | `.iqy` `.slk` | Flags the URL a query fetches and the macro commands in a sheet |
| XSLT stylesheet | `.xsl` `.xslt` | Flags script blocks and stylesheets loaded from a remote address |

## Email

| Kind | Extensions | Detail |
|---|---|---|
| Email message | `.eml` `.msg` | [Email](https://github.com/Loupe-tools/Loupe/wiki/Email) |
| Calendar invite | `.ics` | Shows the event and its attendees, and lists its links and attachments; the organizer's and attendees' addresses are Email indicators |

## Archives and disk images

| Kind | Extensions | Detail |
|---|---|---|
| Archive | `.zip` `.7z` `.rar` `.cab` `.tar` `.gz` `.gzip` `.tar.gz` `.tgz` | [Archive drill-down](https://github.com/Loupe-tools/Loupe/wiki/Archives) |
| Disk image | `.iso` `.img` | [Disk images](https://github.com/Loupe-tools/Loupe/wiki/Archives#disk-images) |
| A folder, or several files at once | Any | [Folder](https://github.com/Loupe-tools/Loupe/wiki/Archives#folder) |

## Programs and code

| Kind | Extensions | Detail |
|---|---|---|
| Windows program (PE) | `.exe` `.dll` `.sys` `.scr` `.cpl` `.ocx` `.drv` `.com` `.xll` | [Native binaries](https://github.com/Loupe-tools/Loupe/wiki/Native-binaries) |
| Linux program (ELF) | `.so` `.o` `.elf`, or none | [Native binaries](https://github.com/Loupe-tools/Loupe/wiki/Native-binaries) |
| macOS program (Mach-O) | `.dylib` `.bundle`, or none | [Native binaries](https://github.com/Loupe-tools/Loupe/wiki/Native-binaries) |
| Compiled AutoIt script | `.a3x` | [Compiled AutoIt scripts](https://github.com/Loupe-tools/Loupe/wiki/Dotnet-Python-AutoIt-Go#compiled-autoit-scripts) |
| Python bytecode | `.pyc` `.pyo` | [Python bytecode](https://github.com/Loupe-tools/Loupe/wiki/Scripts-Java-web-images#python-bytecode) |
| Java | `.jar` `.war` `.ear` `.class` | [Java](https://github.com/Loupe-tools/Loupe/wiki/Java) |
| WebAssembly | `.wasm` | Shows sections, imports, exports and memory; flags system-call and JavaScript-bridge imports, and cryptominer or keylogger exports |
| Script | `.ps1` `.vbs` `.js` `.bat` `.cmd` `.sh` `.py` `.php` `.pl` `.rb` `.lua` | [Scripts](https://github.com/Loupe-tools/Loupe/wiki/Scripts-Java-web-images#scripts) |
| Windows Script File | `.wsf` `.wsc` `.wsh` | Shows each script block and its language |

- In a WebAssembly module, Argon2, scrypt and Keccak hashing and a large memory are each `low`: ordinary libraries and build tools use them.
- Its **Module hash (modulehash)** is the same for every module with the same imports, which helps find related samples.

## Windows

| Kind | Extensions | Detail |
|---|---|---|
| Shortcut | `.lnk` | [Shortcuts](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#shortcuts-lnk) |
| HTML Application | `.hta` | [HTML Applications](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#html-applications-hta) |
| Registry file, setup file, scriptlet, WMI schema | `.reg` `.inf` `.sct` `.mof` `.mfl` | [Settings, setup and link files](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#settings-setup-and-link-files) |
| Internet shortcut, Explorer command, library, search connector | `.url` `.website` `.scf` `.library-ms` `.searchConnector-ms` | [Settings, setup and link files](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#settings-setup-and-link-files) |
| Windows Installer | `.msi` | [MSI](https://github.com/Loupe-tools/Loupe/wiki/Windows-installers#windows-installer-msi) |
| ClickOnce | `.application` `.manifest` | [ClickOnce](https://github.com/Loupe-tools/Loupe/wiki/Windows-installers#clickonce) |
| MSIX, APPX, App Installer | `.msix` `.msixbundle` `.appx` `.appxbundle` `.appinstaller` | [MSIX and APPX](https://github.com/Loupe-tools/Loupe/wiki/Windows-installers#msix-appx-and-app-installer) |

## macOS

| Kind | Extensions | Detail |
|---|---|---|
| AppleScript, JXA | `.applescript` `.scpt` `.scptd` `.jxa` | [AppleScript and JXA](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#applescript-and-jxa) |
| Property list | `.plist` | [Property lists](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#property-lists) |
| Disk image | `.dmg` | [Disk images (DMG)](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#disk-images-dmg) |
| Installer package | `.pkg` `.mpkg` | [Installer packages](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#installer-packages-pkg) |
| Web link | `.webloc` | [Web links](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS#web-links-webloc) |

## Web

| Kind | Extensions | Detail |
|---|---|---|
| HTML | `.html` `.htm` `.xhtml` `.mht` `.mhtml` | [HTML](https://github.com/Loupe-tools/Loupe/wiki/Scripts-Java-web-images#html) |
| SVG | `.svg` | [SVG](https://github.com/Loupe-tools/Loupe/wiki/Scripts-Java-web-images#svg) |
| Browser extension | `.crx` `.xpi` | [Browser extensions](https://github.com/Loupe-tools/Loupe/wiki/Browser-extensions-and-npm#browser-extensions) |
| npm package | `.tgz`, `package.json`, `package-lock.json`, `npm-shrinkwrap.json` | [npm packages](https://github.com/Loupe-tools/Loupe/wiki/Browser-extensions-and-npm#npm-packages) |

## Logs and data

| Kind | Extensions | Detail |
|---|---|---|
| Windows event log | `.evtx` | [Timeline](https://github.com/Loupe-tools/Loupe/wiki/Timeline) |
| Log | `.log` `.cef` `.leef` `.jsonl` `.ndjson` | [Timeline log formats](https://github.com/Loupe-tools/Loupe/wiki/Timeline-log-formats) |
| Table | `.csv` `.tsv` | [Timeline](https://github.com/Loupe-tools/Loupe/wiki/Timeline) |
| Packet capture | `.pcap` `.pcapng` `.cap` | [Timeline](https://github.com/Loupe-tools/Loupe/wiki/Timeline) of packets: time, source, destination, ports, protocol, length, info |
| SQLite database | `.sqlite` `.db` | Browser history opens as a [Timeline](https://github.com/Loupe-tools/Loupe/wiki/Timeline), any other database in a tabbed grid |
| JSON | `.json` | An array opens as a grid, any other JSON as highlighted text |

## Certificates and keys

| Kind | Extensions | Detail |
|---|---|---|
| X.509 certificate, PKCS#12 | `.pem` `.der` `.crt` `.cer` `.key` `.p12` `.pfx` | [Certificates and OpenPGP](https://github.com/Loupe-tools/Loupe/wiki/Certificates-and-OpenPGP) |
| OpenPGP | `.pgp` `.gpg` `.asc` `.sig`, and a `.key` that holds OpenPGP data | [Certificates and OpenPGP](https://github.com/Loupe-tools/Loupe/wiki/Certificates-and-OpenPGP) |

## Images

| Kind | Extensions | Detail |
|---|---|---|
| Image | `.jpg` `.jpeg` `.png` `.gif` `.bmp` `.webp` `.ico` `.tif` `.tiff` `.avif` | [Images](https://github.com/Loupe-tools/Loupe/wiki/Scripts-Java-web-images#images) |

## How a file is recognised

Loupe asks three questions in order, and the first answer wins:

1. **What do the bytes say?** Most kinds have [magic](https://github.com/Loupe-tools/Loupe/wiki/Glossary). A ZIP is a Word document, a JAR or an MSIX package by what it holds.
2. **What does the name say?** The extension decides only when the bytes do not.
3. **How does the text start?** An email is known by its headers; a web page, a registry file or a scriptlet by its first lines.

- The bytes beat the name: a program named `.csv` is analysed as a program, a web page named `.doc` as a web page.
- A sample named by its hash gets the same view and verdict as one with its proper name: see [What a file is](https://github.com/Loupe-tools/Loupe/wiki/Cross-cutting-analysis#what-a-file-is).

When the name and the bytes disagree:

- **Text named as a program, shortcut, PDF, archive or event log** (`.exe`, `.lnk`, `.pdf`, `.zip`, `.msi`, `.evtx`, `.docm`, …) with nothing of that format in it is read as text, and a `low` finding says what the format's readers require.
- **Anything of the format in the text keeps the name**: a PDF header or PDF objects anywhere, an archive after a script, event-log chunks, a program's `MZ`.
- **RTF is RTF by `{\rt`**, whatever the name, a `.doc` included.
- **A name that claims nothing checkable is never called wrong.** Word and Excel open text saved as `.doc` or `.xls`; a DOS `.com` program has no header, so its text is read and the program is noted as not read.
- **A character that makes a file's name read differently** is a `high` finding: an override (U+202E, U+202D), or a right-to-left embedding or isolate around text it shows reversed. Marks, terminators and the isolates chat exports write around names are not.

A few kinds have no telltale bytes and go by their name:

| Kind | Without its extension |
|---|---|
| CSV or TSV table | Still a Timeline when its text reads as rows, but not checked for formula injection |
| JSON array | Opens as text, not as a grid |
| Browser extension that is an unsigned ZIP | Opens as a ZIP |
| `.webloc` web link | Opens as a property list |

## A file Loupe does not know

- It opens as text with line numbers, or as a hex dump when it is binary.
- It still gets what [every file gets](https://github.com/Loupe-tools/Loupe/wiki/Cross-cutting-analysis): hashes, YARA rules, decoding and indicators.
- Source code is syntax-highlighted and has a **Format** switch that re-indents it. The language comes from the file's name.
- Under any other name, and in pasted text, Loupe recognises a script by its content: PowerShell, Bash, batch, VBScript, JavaScript, Python, Perl, PHP, Ruby, Lua.
- Text with neither is shown plain, with no **Format** switch.

<sub>Source: [`wiki/features/supported-formats.md`](https://github.com/Loupe-tools/Loupe/blob/main/wiki/features/supported-formats.md)</sub>
