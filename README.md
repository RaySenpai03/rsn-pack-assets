# RSN Pack Assets

This repository stores image assets used by Ray Senpai Nexus Minecraft pack pages.

## Automatic pack previews

Pack preview images are detected automatically from this folder:

`previews/<pack-slug>/`

Use the exact pack slug from the RSN website URL. For example:

```text
previews/
└── alya-v2-christmas/
    ├── preview.png
    ├── apple.png
    ├── diamond_sword.png
    ├── ender_pearl.png
    ├── golden_apple.png
    ├── totem.png
    ├── gui_inventory.png
    ├── gui_chest.png
    ├── day.png
    └── night.png
```

You do not need to edit the website code or manually register each image. Add the image files to the correct pack folder and the pack page will discover them automatically.

### Main preview

- Use `preview.png` or `main.png` for the main preview image.
- Keep only one main preview image in the pack folder.

### Items and GUI previews

- Other supported images placed directly in the pack folder are added to the preview gallery.
- Files beginning with `gui`, `inventory`, or `inv` are placed in the **GUI & Inventory** category.
- Examples include `gui_inventory.png` and `gui_chest.png`.
- Other root-level preview images are placed in **Items Previews**.
- You can create subfolders to make additional categories. Each subfolder becomes its own gallery category, and its images are listed there automatically.
- Image filenames are converted into readable preview titles. Use clear names such as `diamond_sword.png`, `gui_inventory.png`, or `gui_chest.png`.

Supported gallery image formats: PNG, JPG, JPEG, WEBP, AVIF, and GIF.

### 360° sky previews

The sky viewer looks for these filenames directly inside the pack folder:

- `day.png` or `day.webp` — daytime sky.
- `night.png` or `night.webp` — nighttime sky.

The sky viewer can use the website's default sky when a pack does not provide its own sky images. Sky files are reserved for the sky viewer and are not shown as ordinary gallery cards.

## Important notes

- Folder names must match the pack slug exactly.
- Keep preview images inside `previews/<pack-slug>/` or one of its category subfolders.
- Use descriptive filenames and avoid duplicate versions of the same preview.
- After adding files, allow a short time for GitHub and the website's image discovery cache to update.
- Do not add private files, credentials, or unrelated content to this public repository.
