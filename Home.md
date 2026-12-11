Loupe's reference, one page per topic. [Loupe](https://github.com/Loupe-tools/Loupe#readme) is a file analyser that runs in the browser from a single HTML file: nothing is uploaded, and nothing is run.

## Features

What Loupe shows you, one format at a time.

- [Glossary](https://github.com/Loupe-tools/Loupe/wiki/Glossary): The words this wiki uses, each in one sentence.
- [Supported formats](https://github.com/Loupe-tools/Loupe/wiki/Supported-formats): Every kind of file Loupe opens, by category, with its extensions.
- [Cross-cutting analysis](https://github.com/Loupe-tools/Loupe/wiki/Cross-cutting-analysis): What Loupe does with any file: the verdict and what drives it, files inside files, damaged files, YARA and hashes.
- [Deobfuscation](https://github.com/Loupe-tools/Loupe/wiki/Deobfuscation): How encoded content is decoded layer by layer, and how a script's hidden strings are worked out without running it.
- [IOC extraction](https://github.com/Loupe-tools/Loupe/wiki/IOC-extraction): The indicators Loupe pulls out (URLs, addresses, hashes, paths, secrets), how disguised ones are uncovered, and how to use the list.
- [Documents & Office](https://github.com/Loupe-tools/Loupe/wiki/Documents-and-Office): Office macros and embedded objects, Word, Excel and PowerPoint checks, OneNote and RTF.
- [PDF](https://github.com/Loupe-tools/Loupe/wiki/PDF): What Loupe checks in a PDF: actions, JavaScript, attachments, and how each is rated.
- [Email](https://github.com/Loupe-tools/Loupe/wiki/Email): What Loupe checks in an `.eml` or `.msg` message: the sender, the authentication results, the body and the attachments.
- [Windows and macOS formats](https://github.com/Loupe-tools/Loupe/wiki/Windows-and-macOS): Shortcuts, HTA, and Windows settings and link files; AppleScript, property lists, DMG, PKG and `.app` bundles.
- [Windows installers and packages](https://github.com/Loupe-tools/Loupe/wiki/Windows-installers): MSI installers, ClickOnce, and MSIX / APPX packages: what Loupe shows and how it rates them.
- [Native binaries (PE / ELF / Mach-O)](https://github.com/Loupe-tools/Loupe/wiki/Native-binaries): The triage banner, headers, security features, capabilities and ATT&CK mapping, exports, overlays and strings of an executable.
- [What a program carries](https://github.com/Loupe-tools/Loupe/wiki/What-a-program-carries): The files inside an executable (resources, overlays, installers, self-extractors, packed payloads), each analysed as a file.
- [.NET, Python, AutoIt and Go programs](https://github.com/Loupe-tools/Loupe/wiki/Dotnet-Python-AutoIt-Go): .NET assemblies and bundles, Python packed into a program, compiled AutoIt scripts, and Go build info.
- [Browser extensions and npm packages](https://github.com/Loupe-tools/Loupe/wiki/Browser-extensions-and-npm): CRX and XPI manifests, permissions and verdict; npm manifests, lifecycle hooks, dependencies and lockfiles.
- [Crypto: X.509 and OpenPGP](https://github.com/Loupe-tools/Loupe/wiki/Certificates-and-OpenPGP): X.509 certificates, PKCS#12 containers and OpenPGP keys: what is parsed and what is flagged.
- [Scripts, Java, web & images](https://github.com/Loupe-tools/Loupe/wiki/Scripts-Java-web-images): Script scanning, Python bytecode, SVG, HTML phishing checks, images, QR codes and TIFF metadata.
- [Java archives and class files](https://github.com/Loupe-tools/Loupe/wiki/Java): What Loupe reads from a JAR or a class file, what its code is flagged for, and how it is rated.
- [Archive drill-down](https://github.com/Loupe-tools/Loupe/wiki/Archives): ZIP, 7z, RAR, TAR, cabinets, disk images and folders: what is unpacked, what the listing flags, what stays locked, and how a damaged ZIP is read.
- [Timeline](https://github.com/Loupe-tools/Loupe/wiki/Timeline): The view logs and tables open in: what opens as one, filters and the query language, detections, merged logs, pivots and exports.
- [Timeline log formats](https://github.com/Loupe-tools/Loupe/wiki/Timeline-log-formats): The log formats a Timeline reads, and the columns each one gives.
- [Scratchpad](https://github.com/Loupe-tools/Loupe/wiki/Scratchpad): Working a script by hand: steps, hand edits, Auto, and the list of operations.
- [User interface](https://github.com/Loupe-tools/Loupe/wiki/User-interface): Themes, settings, the workspace, navigation, the grid, keyboard shortcuts and the other parts of the page.
- [Exports](https://github.com/Loupe-tools/Loupe/wiki/Exports): The Export menu, the Summary, the report as JSON, and the STIX and MISP mappings.
- [MCP server for AI assistants](https://github.com/Loupe-tools/Loupe/wiki/MCP-server): `loupe-mcp.js`: the tools it gives an assistant and what it guarantees.

## Security

The threat model, the limits and the CSP. The policy itself (supported versions, verifying a download, reporting a vulnerability) is in [SECURITY.md](https://github.com/Loupe-tools/Loupe/blob/main/SECURITY.md).

- [Threat model](https://github.com/Loupe-tools/Loupe/wiki/Threat-model): What Loupe guarantees and what it does not, untrusted text in exported reports, and the data kept in the browser.
- [The MCP server (`dist/loupe-mcp.js`)](https://github.com/Loupe-tools/Loupe/wiki/MCP-server-security): The Node build as a surface of its own: file-system scope, isolation, fencing, prompt injection.
- [Parser limits](https://github.com/Loupe-tools/Loupe/wiki/Parser-limits): The limits every file is under: depth, sizes, counts and time, what is shown, and the heap-budget gate.
- [Limits of the contents scan, the report and the tools](https://github.com/Loupe-tools/Loupe/wiki/Scan-and-tool-limits): The limits of the contents scan, the report, the scratchpad and the MCP server.
- [Archive and codec limits](https://github.com/Loupe-tools/Loupe/wiki/Archive-and-codec-limits): The limits on the decompressors, on 7z, RAR 5 and cabinet reading, on self-extractors, and how a damaged ZIP is read.
- [Installer limits](https://github.com/Loupe-tools/Loupe/wiki/Installer-limits): The limits on reading NSIS and Inno Setup installers: their scripts, setup data, listings and files.
- [Limits on what is read from programs](https://github.com/Loupe-tools/Loupe/wiki/Program-reader-limits): The limits on Java classes, .NET metadata, Python code, compiled AutoIt scripts, Go build info and the files an executable carries.
- [Limits of the readers on the page's thread](https://github.com/Loupe-tools/Loupe/wiki/Page-thread-reader-limits): The counts that bound the `.ppt`, binary property list, e-mail and `.reg` readers, which no timer can stop.
- [Script evaluator limits](https://github.com/Loupe-tools/Loupe/wiki/Script-evaluator-limits): The budgets of the VBScript / VBA, JScript, PowerShell and cmd.exe evaluators.
- [Full Content-Security-Policy](https://github.com/Loupe-tools/Loupe/wiki/Content-Security-Policy): Every directive of the page's CSP and what it is for.
- [Security design decisions](https://github.com/Loupe-tools/Loupe/wiki/Security-design-decisions): The decisions behind Loupe's security posture, each with its rationale.

## Development

Building, testing and the contracts the code keeps.

- [Footguns cheat-sheet](https://github.com/Loupe-tools/Loupe/wiki/Footguns-cheat-sheet): The rules to read before opening a PR, each enforced by a gate or paid for at run time.
- [Building from source](https://github.com/Loupe-tools/Loupe/wiki/Building-from-source): The commands, how the page is assembled, why the build is reproducible, and what CI, a release and the Wiki tab run.
- [Gates and build steps](https://github.com/Loupe-tools/Loupe/wiki/Gates): The 31 steps of `python make.py`, what each one checks, and how to run one alone.
- [Testing](https://github.com/Loupe-tools/Loupe/wiki/Testing): The test layers, what each proves, how to run it, and how recorded files are re-recorded.
- [Architecture & signal chain](https://github.com/Loupe-tools/Loupe/wiki/Architecture): The parts of Loupe on one map, how a file travels from drop to sidebar, the UI design system, the render-epoch contract, drill-down and the sandbox helper.
- [Workspace and scratchpad](https://github.com/Loupe-tools/Loupe/wiki/Workspace-and-scratchpad): The list of open files and the rules of loads, merges and hidden views; how the scratchpad is built and the rules its steps keep.
- [The contents scan](https://github.com/Loupe-tools/Loupe/wiki/Contents-scan): How a container lists its files, how each is analysed in the background, and the rules a new container keeps.
- [The contents scan's order](https://github.com/Loupe-tools/Loupe/wiki/Contents-scan-order): What the scan reads first, and how a container's files wait for their turn.
- [The report and the Summary](https://github.com/Loupe-tools/Loupe/wiki/Report-and-Summary): `LoupeReport`: one tree per analysed file, the shape of a node, the rules it keeps, and the Markdown Summary written from it.
- [Report facts](https://github.com/Loupe-tools/Loupe/wiki/Report-facts): What a renderer leaves on its findings for the report, and how to add a format's facts.
- [The Node build (MCP server)](https://github.com/Loupe-tools/Loupe/wiki/Node-build): `dist/loupe-mcp.js`: how the page's sources run under Node, the files of `src/node/`, the parity rule, and how to add a tool.
- [Workers and the YARA cost model](https://github.com/Loupe-tools/Loupe/wiki/Workers-and-YARA): Where each YARA scan runs and what bounds it; the worker channels, and the rules for a job in a worker.
- [Encoded content and deobfuscation pipeline](https://github.com/Loupe-tools/Loupe/wiki/Encoded-content-pipeline): How hidden content is found and decoded: finders, the recursion, decoded-layer YARA, and the stitched script.
- [Script evaluators](https://github.com/Loupe-tools/Loupe/wiki/Script-evaluators): The VBScript / VBA, JScript, PowerShell and cmd.exe evaluators: where they live and the rules a change must keep.
- [Renderer contract](https://github.com/Loupe-tools/Loupe/wiki/Renderer-contract): What a renderer is, the five rules it keeps, its optional hooks, capability rolls and the registry.
- [RowStore and synthetic file roots](https://github.com/Loupe-tools/Loupe/wiki/RowStore-and-folder-roots): The contract of the row container behind large tables, and of a dropped folder opened as one container.
- [Risk tier calibration](https://github.com/Loupe-tools/Loupe/wiki/Risk-tier-calibration): How the verdict is computed, how a lost analysis is said, the renderer's tier, and evidence groups.
- [Risk tiers by format](https://github.com/Loupe-tools/Loupe/wiki/Risk-tiers-by-format): The rating rules PDFs, installers and Java archives follow, and why.
- [Program readers](https://github.com/Loupe-tools/Loupe/wiki/Program-readers): The rules of the readers of what a program carries: .NET, Python, compiled AutoIt, and the files inside an executable.
- [IOC conventions](https://github.com/Loupe-tools/Loupe/wiki/IOC-conventions): The IOC entry shape, `pushIOC` and its checklist, HOSTNAME vs DOMAIN, merging decoded IOCs, and nicelist tags.
- [Footguns & tripwires](https://github.com/Loupe-tools/Loupe/wiki/Footguns-and-tripwires): Build artefacts, regex safety, linear-time regular expressions on file text, renderer conventions and build determinism.
- [Persistence keys](https://github.com/Loupe-tools/Loupe/wiki/Persistence-keys): Every `localStorage` key and the IndexedDB store: what it holds, who writes it, and the rules for adding one.
- [Writing docs](https://github.com/Loupe-tools/Loupe/wiki/Writing-docs): How to write a page a person can read: the rules, the shape to pick, and the limits the gate enforces.
- [Adding things](https://github.com/Loupe-tools/Loupe/wiki/Adding-things): Recipes: a renderer, a YARA rule, a scratchpad operation, an export format, a theme, a vendored library, a security-relevant default.
