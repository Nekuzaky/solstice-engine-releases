# Packages

Like Unity's Package Manager, a project can use packages from git repositories: File > Packages…
(or Ctrl+P, "Packages"). Paste an address and click Add:

```text
https://github.com/you/forest-kit.git
https://github.com/you/forest-kit.git#v1.2                 a tag, branch or commit
https://github.com/you/kits.git?path=/forest#main          a package in a folder of the repository
```

A package is a folder arranged like `assets`, with an optional `package.json`:

```json
{
  "name": "forest-kit",
  "displayName": "Forest kit",
  "version": "1.2.0",
  "description": "Trees, rocks and a wind script.",
  "dependencies": { "wind": "https://github.com/you/wind.git#v1" }
}
```

It is copied into `assets/packages/<name>/`, and its contents appear in the bottom panel with the
name of the package in front: the script `forest-kit/wind`, the material `forest-kit/Moss`.
Package assets are read-only, because an update replaces them: "Copy to project" makes a copy of a
script you can change.

The list is `packages.json`, next to the `assets` folder, with the exact commit installed. Commit
it: opening the project on another computer downloads the same versions. The window updates a
package, changes its version or removes it.

Git must be installed. Private repositories use your usual git sign-in. Packages contain assets and
scripts, not Rust code.

---

[Documentation index](README.md)
