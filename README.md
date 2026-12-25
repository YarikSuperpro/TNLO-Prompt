# TNLØ — AGENTS.md Installer Prompt

A copy-paste instruction that makes an AI coding assistant **edit the current project's root AGENTS.md** and install a concrete,structured TNLØ rules block.

**Copyright 2026 Yarik_superpro**  
**License: Apache-2.0**

## Use it

1. Open your project in an assistant that can read and edit workspace files.
2. Open [PROMPT.md](PROMPT.md) and paste the **entire file** into that assistant.
3. The assistant reads the linked Include/PrePack documentation,implementation,and typed API plus the Hierarchy Saver post,then adds or replaces the TNLØ managed block in root AGENTS.md.
4. With both plugins available,it registers the external PrePackAPI header in Include,preserving other library entries and settings.
5. Review the AGENTS.md diff and the reported header-registration result.

The prompt explicitly requests installation rather than a discussion or proposed rules.It contains the coding rules and all source-reading links;there are no project-name placeholders.The installed AGENTS.md bakes a compact operational reference with no URLs,whole posts,or plugin-source dumps.

If the assistant has no filesystem access,it must report that limitation and provide the exact block for manual insertion instead of claiming success.

## Exactly what changes

The installer targets only the current project's root `AGENTS.md`.

- If the file is missing,it creates it.
- If the TNLØ markers are absent,it appends the managed block.
- If one complete marker pair exists,it replaces only that block.
- If markers are malformed or duplicated,it stops and reports them.
- It preserves existing content outside the block,except the blank-line separator needed when appending.
- Re-running the installer must not append another copy.

The boundaries are `<!-- TNLO:BEGIN -->` and `<!-- TNLO:END -->`.Put project-specific instructions outside this managed region.Reinstallation restores the supplied coding rules;only the baked API-reference section can be reconciled with verified upstream changes.The same inputs must produce the same installed text.

The block supersedes older general style preferences on its covered subjects. Explicit behavior,authored data,ABIs,permissions,and engine correctness requirements remain protected. Conflicts must be reported before behavior is changed.

The installer does not edit source files,README,LICENSE,parent/nested AGENTS.md files,or permissions,and does not install plugins.Its only extra mutation is adding or refreshing the named PrePackAPI header in an existing Include library and saving it.It does not import unrelated settings or alter PrePack layouts,code,data types,assemblers,or emitters.If the authoring APIs are unavailable,it reports registration as pending while completing the file edit.

## Sections installed

- Scope and precedence.
- Required tooling and AOT pipeline.
- Baked authoring API reference for Include and PrePack.
- Procedural architecture and state.
- AOT and specialization.
- Luau formatting and types.
- Public API shape and documentation.
- Engine methods,lifecycle,and scheduling.
- Binary data and IDs.
- Native compilation and register pressure.
- Input boundaries and resources.
- Compiled UI.
- Verification and Studio edits.

These sections contain direct requirements:typed SoA state,callback arrays,separate server/client implementations,strict/optimized Luau,exported operation types,documented indexed APIs,appropriate engine caching,AOT data generation,and concrete verification steps.

The runtime-check rule removes redundant script-level input validation from paths whose contracts are already established.Static type checking,macro linters,and build-time validation remain required.Necessary runtime type,range,length/bounds,and authorization checks stay at actual input boundaries,including public exports when they receive untrusted values.A typed parameter alone does not validate arbitrary runtime input.Algorithmic conditions and lifecycle handling remain intact.

For example,adding `assert(type(Name)=="string","Not a string")` to a trusted `function(Name:string)` repeats an already-established contract.The same runtime type test may be required at an untrusted entry point.Use the documented boundary rejection behavior;generated code follows the explicit `if`/`error` convention rather than assert.

Native compilation is evaluated for numerical,vector,table,and buffer hotspots.Compare equivalent bytecode/native workloads and inspect generated code where available.Use `--!native` when script-wide benefit is measured,or `@native` for profitable individual functions.Retain bytecode execution for regressions,inconclusive results,or excessive startup/code-memory cost.The prompt also covers register pressure,spills,and layout/alignment tradeoffs without prescribing arbitrary register limits or padding.

UI is compiled to direct instance-construction code instead of using Starter containers.Created instances stay accessible through captured variables,without assigned names unless explicitly required or later hierarchy lookups.Hierarchy Saver is an optional authoring converter;its post and installation link are in PROMPT.md.

EditableImage output is frozen and temporary images are destroyed by default.User-specified workflows and continuously updated resources can retain live images.Studio source reads use GetEditorSource and edits use UpdateSourceAsync;the script's .Source property is not used.

## Required authoring tools: #Include and PrePack

Install **#Include 1.5 or newer** and **PrePack with its public API** before using the resulting authoring workflow:

1. Install [#Include from the Roblox Creator Store](https://create.roblox.com/store/asset/132458406454669/Include).
2. Install [PrePack from the Roblox Creator Store](https://create.roblox.com/store/asset/121886166097883/PrePack).
3. Open both in Studio and grant the permissions required for authoring/source generation.
4. Run the prompt with access to the plugins' authoring APIs.It reads the upstream PrePackAPI export and registers only its named header in Include.An identical header is left unchanged;an older header is refreshed.
5. Choose an explicit Sync target and verify the generated source on a scratch script.

PROMPT.md contains the resource posts,tutorial,implementation,JSON/binary API exports,and installation links the assistant must inspect.It also includes Hierarchy Saver as an optional UI authoring tool.It must report inaccessible sources instead of claiming to have read them.JSON is the readable header-registration input;the binary export is an alternative,not a second required import.

Include expands source and specializes implementations.PrePack compiles declarative definitions/layouts through assemblers/data types,then an emitter produces the final artifact.The installed reference explains registration,source CRUD,persistence,and Compile/Emit contracts so later tasks can use the tools without rescanning the posts.Generated runtime Luau must work without either plugin.

TNLØ means The New Luau Order.The prompt uses ordinary engineering terms rather than additional architecture labels.

## Public scope and license

The template contains generic engineering rules. Private game implementations,internal protocols,asset/player IDs,credentials,and local paths are not included. Add project-specific context in your own AGENTS.md outside the managed block.

The prompt and managed rule text are licensed under [Apache-2.0](LICENSE),Copyright 2026 Yarik_superpro. This does not change the license of the receiving repository or its code. Preserve the applicable license/notices if redistributing the template or its managed text.

Prepared with OpenAI Codex assistance from Yarik_superpro's instructions and iterative feedback.Include,PrePack,and optional Hierarchy Saver are external tools,not bundled or relicensed here.

## Files

- [PROMPT.md](PROMPT.md):paste this into the coding assistant to perform the installation.
- [GITHUB_POST.md](GITHUB_POST.md):repository announcement draft.
- [DEVFORUM_POST.md](DEVFORUM_POST.md):resource-post draft.
- [LICENSE](LICENSE) and [NOTICE](NOTICE):license and attribution.
