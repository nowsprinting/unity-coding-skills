# Unity References

Covers where to look up the Unity documentation and the sources of UPM and NuGet packages.

Always verify facts against primary sources before implementing.

## Unity Official Documentation

### Detected Unity Version

Read the Unity version from the `m_EditorVersion:` line of `ProjectSettings/ProjectVersion.txt`, e.g., `6000.3.7f1`.
Call it `<FULL_VERSION>`.
For web URLs, truncate to `MAJOR.MINOR` (e.g., `6000.3`).
Call it `<SHORT_VERSION>`.
If the file or the line is missing, use `AskUserQuestion` to ask the user which Unity version to target.

### Official documentation

Check documentation in this order:

1. **Local**
    - macOS: `/Applications/Unity/Hub/Editor/<FULL_VERSION>/Documentation/`
    - Windows: `C:\Program Files\Unity\Hub\Editor\<FULL_VERSION>\Documentation\`
2. **Web**
    - Unity 6 or later (replace `<SHORT_VERSION>` `6000.1` and `6000.2` with `6000.3`, and `6000.4` and `6000.5` with `6000.6`):
        - Index: `https://docs.unity.com/en-us/engine/<SHORT_VERSION>/manual/llms.txt` and `https://docs.unity.com/en-us/engine/<SHORT_VERSION>/script-reference/llms.txt`
        - Append `.md` to a topic page URL to get it as Markdown, e.g., `https://docs.unity.com/en-us/engine/6000.3/manual/unity-editor.md`
        - `https://docs.unity.com/en-us/engine/llms.txt` lists the versions the site hosts
    - Unity 2022.3 and earlier:
        - `https://docs.unity3d.com/<SHORT_VERSION>/Documentation/Manual/UnityManual.html`
        - `https://docs.unity3d.com/<SHORT_VERSION>/Documentation/ScriptReference/index.html`

### Unity C# Reference

To access the C# portion of the Unity engine and editor source code, use the following repository:

`https://github.com/Unity-Technologies/UnityCsReference`

To match the project version, refer to the branch corresponding to `<SHORT_VERSION>` or the tag corresponding to `<FULL_VERSION>`.

### Unity Discussions

Unity Discussions (formerly the Unity Forum) uses Discourse, which employs virtual scrolling and is difficult for AI to read.
Use the print view by appending `/print` to the URL to retrieve the full content.

e.g., `https://discussions.unity.com/t/render-pipelines-strategy-for-2026/1710004/print`

## UPM Packages

Installed packages are cached under `Library/PackageCache/`.
Start with `README.md`; refer to source files as needed.

## NuGet Packages

Installed packages are listed in `Assets/packages.config`.
Find the source repository on nuget.org and reference it.