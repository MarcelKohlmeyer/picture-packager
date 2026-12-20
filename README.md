# Picture Packager

Sort a folder of photos into one folder per group of people (e.g. one per family),
so everyone only gets the general pictures and the ones they're on.

## Use

1. Open `index.html` in **Chrome or Edge** (double-click it, or drag it into the browser).
   Safari and Firefox can't write folders, so they won't work.
2. Choose the source folder and set up your groups (name = output folder name, members = reminder).
3. Go through the pictures one by one and toggle who gets each one.
4. Click "Finish & export", choose an output folder, and the tool creates one subfolder per group and copies the pictures into it.

| Key | Action |
| --- | --- |
| `1`–`9`, `0` | toggle group 1–10 |
| `A` / `X` | everyone / nobody |
| `Shift`+`A` | everyone, then next picture |
| `→`, `Enter`, `Space` | next |
| `←`, `Backspace` | back |

## Notes

- The source folder is opened read-only. Files are copied byte for byte, so EXIF data is kept.
  The copies get the current date as their file date, because browsers can't set it.
- Only images directly inside the source folder are used. Subfolders are ignored.
- Groups and your progress are saved in the browser. Pick the same folder again to continue where you stopped.
- HEIC files usually show no preview in Chrome, but you can still assign them and they're copied as they are.
  If most of your pictures are HEIC, export them as JPEG from Photos first.
- Re-exporting into the same output folder overwrites files with the same name. Nothing is deleted.
