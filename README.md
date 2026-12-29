# SD Forge Prompt Save V2 Extension for Forge-Neo

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![Gradio](https://img.shields.io/badge/Gradio-supported-orange.svg)

This is a fork of (<https://github.com/zeydsama/sd-forge-prompt-save>) with bugfixes and much more interaction. 

Thanks to zeydsama for your great idea!

**SD Forge Prompt Save** is a seamless extension for SD-Forge-NEO from Haoming02 [sd-webui-forge-neo](https://github.com/Haoming02/sd-webui-forge-classic) that natively integrates a prompt-saving mechanism into the Extra Networks tab. 

Tired of juggling text files or relying on external tools to store your best prompt formulas? This extension lets you save, preview, and apply your prompts with the exact same workflow used for Loras and Checkpoints.

---

## 🌟 Features

- **Native Extra Networks Integration**: Adds a **Prompts** tab to the Extra Networks pane.
- **Visual Prompt Cards**: Every prompt is a card with a preview image. Hover over a card to see the generation data (EXIF / PNG info) of its image.
- **Folders**: Organize your prompts in subfolders of the prompt folder.
- **Save from the current tab**: The **"+" button** opens a dialog that is pre-filled with your prompts, settings and the selected gallery image.
- **In-App Editing**: Click a card to edit, rename, move or delete it.
- **Send to txt2img / img2img**: Load the prompts of a card with one click.
- **Nothing gets lost by overwriting or deleting**: Replaced and deleted cards are kept as `.bak` files.

## 📦 Installation

1. Navigate to the `extensions` directory in your WebUI folder:
   ```bash
   cd extensions
   ```
2. Clone this repository (or copy the extension folder if downloading manually):
   ```bash
   git clone https://github.com/Git-Maniac/sd-forge-prompt-save-neo-v2.git
   ```
3. Restart the WebUI completely, or click **Reload UI** from the settings.

## 🚀 Usage

### Saving a New Prompt

1. Open the **Extra Networks** pane and click on the **Prompts** tab.
2. Click the **"+" button** next to the refresh button.
3. The dialog is pre-filled from the current tab:
   - **Prompt** and **Negative Prompt**
   - **Notes**: checkpoint, UI preset, VAE / text encoder, sampler, steps, size, CFG scale, seed and more
   - **Preview Image**: the selected gallery image (or the first one)
   - **Name**: starts with the folder that is shown in the search box
4. Type a **Name** (`folder/name` saves into a folder, which is created if needed) or pick an existing one.
5. Click **Save**. If the name already exists, you are asked before it is overwritten.

### Using a Saved Prompt

1. Click on the card to open its dialog.
2. Click **Send to txt2img** or **Send to img2img**. For img2img, the preview image is sent along.

### Editing a Prompt

Click on a card (or on its **Edit metadata** icon) to open its dialog.

- **Name**: a new name renames the card, `folder/name` moves it into a folder. If another card has this name, you are asked before it is overwritten.
- **Description**, **Prompt**, **Negative Prompt** and **Notes** can be edited. Click **Save** to write the changes.
- The **"+" next to Prompt / Negative Prompt** takes the current text of the txt2img / img2img tab.
- The **"+" next to Notes** builds the notes again from the current settings. The old notes text is replaced.
- The **"+" above the image** makes the selected gallery image the new preview. This is saved **immediately**, without **Save**.
- Click on the image to view it in full screen.
- The table shows the file name, the file name of the image and the folder of the card.
- **Delete** removes the card (after a question).

> Note: **Save** with an unchanged name writes directly into the `.json` file, no backup is made.

## 📂 File Structure

By default, prompts are stored in the `saved_prompts` folder of the extension. You can change this with **Settings > Save prompt > Prompt dir**. The folder button next to the search box opens it.

- `<prompt_name>.json`: the data of the card (name, prompt, negative prompt, description, notes)
- `<prompt_name>.jpg` or `.png`: the preview image, in the format of the WebUI setting **Image Format**
- `<prompt_name>_old_<timestamp>.*.bak`: replaced or deleted files, can be restored by hand

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
