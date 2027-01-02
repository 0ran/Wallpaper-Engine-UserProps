[简体中文](README.md) | **English**

# Wallpaper Engine User Properties Editor · Hope麻匪

Organize user properties and design creator credits for your wallpapers. Both tools run in your browser with no installation or build step.

## Quick start

**[Launch online](https://0ran.github.io/Wallpaper-Engine-UserProps/)** · [Property Inspector](https://0ran.github.io/Wallpaper-Engine-UserProps/inspector/property-inspector.html) · [Card Editor](https://0ran.github.io/Wallpaper-Engine-UserProps/cards/画师卡编辑器.html)

**Switch to English** by clicking **🌐 中文** in the Property Inspector or **中 / EN** in the Card Editor. The direct links above let you skip the Chinese home page.

**Work offline** by choosing **Code → Download ZIP** on GitHub. Extract the ZIP and open `index.html` in a recent version of Edge or Chrome. The first tile opens the Property Inspector and the second opens the Card Editor.

Back up your project first. Avoid editing the same configuration in both tools at once.

| Tool | Features | Files to keep for offline use |
| --- | --- | --- |
| Property Inspector | Drag to reorder properties, change defaults, edit translations, check for issues and preview the panel | [property-inspector.html](inspector/property-inspector.html) |
| Card Editor | Design creator credits, Workshop banners, supporter cards and section headers. Export PNG images or ZIP packages. | Keep both HTML files together in [cards](cards/) with their original names. |

### Organize the property panel

1. Open the Property Inspector and drop your project's `project.json` onto the page.
2. Edit titles and default values. Drag rows to reorder them and check the preview.
3. Export a copy and review it before replacing the original file.

The inspector includes a snapshot of Chinese translations. To add other languages, import your own `ui_*.json` files through the language pack menu. If your browser blocks clipboard access or direct file writes, import files manually and download the result.

### Create section headers

Open [Section](cards/画师卡编辑器.html#section), import a wallpaper, then drag to pan and scroll to zoom. Enter a title and choose from 60 icons or upload your own. Duplicate the section to frame a different detail in the same picture. When exporting only sections, you can load your own `project.json`, choose where each header goes and download a ZIP.

Each section exports as a single PNG with the title drawn onto the background. Changing the Wallpaper Engine interface language leaves the text in the image unchanged.

### Create a creator credit card

1. Open the Card Editor. Choose a role and style, enter the creator's name and profile URL, and replace the avatar.
2. For a PNG, download the current card. For a package with matching settings, download and extract a template from the [panel preview](https://0ran.github.io/Wallpaper-Engine-UserProps/cards/预览.html), then select its `project.json` in the editor before packaging.
3. Save your work before closing the page. Check all names and profile links. Replace the sample payment QR codes with your own and scan them to verify the recipient before publishing.

Do not overwrite your project with the demo configuration. See the [detailed card guide in Chinese](cards/使用说明.md) for more options.

## Feedback

When [reporting an issue](https://github.com/0ran/Wallpaper-Engine-UserProps/issues), include the tool name, browser version, whether you used the online or offline version, and steps to reproduce the problem. Remove private file paths, payment codes and unpublished assets from screenshots and sample files.

## Credits and permissions

This is an independent project. Wallpaper Engine and related marks belong to their respective owners. Check permissions before using or distributing avatars, icons, language resources or other template assets.
