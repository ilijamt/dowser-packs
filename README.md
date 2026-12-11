# dowser packs

Game notes and saved lists for [dowser](https://github.com/ilijamt/dowser), a memory
scanner. Anyone using dowser can download them or add their own.

Each game has a folder named after its process, as dowser shows it (`Windblown.exe`):

```
games/<game>/
  pack.json           the game, its version and the platform the pack was made on
  notes.md            what was found where
  watch/<name>.json   saved address lists (entries, variables, catchers, scripts)
  pointers/<name>.txt saved pointer lists
```

## Using a pack

`ilijamt/dowser-packs` is dowser's default knowledge repository. To use another one,
change it in dowser's settings.

Attach to the game, open **Knowledge** from the Tools bar, click **Compare with the
repository** and then **Download**. AI agents connected over MCP can use
`knowledge repo` and `knowledge download` instead.

Loading a list doesn't freeze any value or turn on any script. Scripts change the game's
code, so read one before you turn it on.

A pack is written for one version of a game. If your version is different, dowser marks
the notes as written for another version. Named paths (`Class::field...`) usually still
work after a game update. `module+offset` addresses and catcher code addresses usually
don't.

Some notes only apply on some platforms. Those sections have tags in the heading, like
`## Shells [proton]`. Sections without tags apply everywhere. The tags are `linux`,
`windows`, `macos`, `native` and `proton` (a Windows game running under Proton or Wine).

## Contributing

You don't need git or a fork.

1. In dowser's settings, add an **Upload token**. This is a GitHub classic token with the
   `public_repo` scope. dowser keeps it in its settings and never puts it in a pack or a
   pull request.
2. In the Knowledge card, click **Compare with the repository** and then **Upload
   changes…**.

dowser forks this repository to your account and opens a pull request. It only sends the
files you changed, plus a `pack.json` for your version of the game.

Before you upload:

- Start the notes with a short summary: the engine, the value types it uses, and what
  works. Then give each value its own `## ` section with its type, its path or variable,
  and how you found it.
- Take anything personal out of labels and notes.
- Say what each script does, in its name or in the notes.

Someone reviews every pull request before it is merged, including every Auto Assembler
script and catcher.
