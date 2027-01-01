# Blender Kit — backend source library only (Git LFS)

## What the Blender Kit is now (Vel, 2027-01-01)
Blender Kit is our backend channel, not a customer feature. There is **no
Blender Kit button, item or name in the studio UI**. It is a hidden source
library inside the tool (`BK_LIBRARY`, with `BK_register` / `BK_pull`):
the library starts empty and fills only when items are pulled in.

When an item, a lighting piece or furniture is needed, it is taken from the
Blender Kit library and put into the studio with `BK_register()` — it then
shows up as a normal **Furniture / Hanging lights** option, like every
other item, with no Blender Kit name shown.

`BK_open()` / `BK_download()` also stay backend-only (browser console):
they build a zip with the design as a Blender-ready `.glb` model (real
size in metres, colours and textures inside the file), plus
`OPEN-IN-BLENDER.txt` (steps), `blender-setup.py` (camera + light) and
`design-details.txt` (sizes + choices). The zip is generated in the
browser at that moment — no kit binary is stored in this folder.

## What is stored here
No kit binary is stored in this folder yet. This folder is the LFS home
for large kit files: any `.blend`, `.glb` or `.zip` placed in
`blender-kit/` is tracked by Git LFS (see `.gitattributes` in the repo
root), not pushed as a normal small file.

## How to add a real large kit file
Git LFS objects cannot be pushed from the Muse connector — add them from a
computer with git and git-lfs installed:

```
git lfs install
git lfs track "blender-kit/*.glb" "blender-kit/*.blend" "blender-kit/*.zip"
git add blender-kit/ .gitattributes
git commit -m "Add Blender kit large file via Git LFS"
git push
```

Vel Homes, AS Rao Nagar, Hyderabad — velhomes.co — WhatsApp 9652550444
