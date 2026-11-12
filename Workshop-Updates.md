Director is Workshop item [3822329165](https://steamcommunity.com/sharedfiles/filedetails/?id=3822329165), titled "Director (was Playground Director)", tag Scripts.

## Rules

- **Real change notes every time.** Each update carries the version and what changed for the player since the last update, written for players, never "Update" or blank. They become the entry on the item's Change Notes tab. The repository keeps them as `change-notes-<version>.txt`.
- **Keep the page in step.** Any change a player can see updates `workshop-description.txt` in the same pull request. When what a player sees changes, retake the screenshots and rebuild `preview.jpg` before or with the upload. Check the live page afterwards.
- **Played first.** A build goes to the Workshop only after the owner has played it and said so.

## Uploading

The uploader is madnesswright's [WorkshopUpload](https://github.com/m4bwav/madnesswright/blob/main/examples/WorkshopUpload/README.md) (`wsup.exe`). It takes the notes as a file. Use absolute paths: relative ones end in `result FileNotFound`.

```sh
<madnesswright>/examples/WorkshopUpload/out/wsup.exe <abs>/dist/stage/SwapUnaware <abs>/preview.jpg "Director (was Playground Director)" workshop-description.txt "Scripts" 3822329165 <abs>/dist/change-notes.txt
```

Copy the version's `change-notes-<version>.txt` to `dist/change-notes.txt` first.

## Example notes

From `change-notes-0.17.1.txt`:

```text
Director 0.17.1

Fix: the INSERT menu could open with no actions in it, only the Close button. It happened when the game unloaded and reloaded the mod (for example turning it off and on in the Mods menu): the old copy's cleanup emptied the action list after the new copy had filled it. The menu now keeps its actions, and if the list is ever empty it says so instead of showing a blank box.
```
