# AI Presentation Generator

Enter a topic, and the program uses AI to generate slide titles, body text, and images, applies one of 12 layouts to each slide, and exports an editable PowerPoint (.pptx) file.

## Features

- **Title generation**: Enter a topic and the number of titles; OpenAI generates a coherent set of slide titles, which can be regenerated or edited
- **Content generation**: Generates body text for each slide based on its title, then condenses it to a length suitable for a slide
- **Image generation**: Generates 3 images at a time from a keyword using an OpenAI image model; pick the ones you want to use
- **12 layouts**: Each slide can use a different layout (text only, single image, two images, multiple paragraphs, etc.)
- **Custom colors**: Choose the theme color and text color
- **Automatic cover, table of contents, and closing slides**, with speaker notes included

## Requirements

- Python 3.10 or later (tested on Anaconda Python 3.13, macOS)
- VS Code with Microsoft's **Python** and **Jupyter** extensions, or Jupyter Notebook
- An OpenAI API account (credits must be added before the API can be used)

## Setup

### 1. Install packages

Run the "0. 安裝套件" (Install packages) cell in the notebook, or run in a terminal:

```bash
pip install openai customtkinter python-pptx zhon python-dotenv "brotli>=1.2.0"
```

> Do not omit `brotli>=1.2.0`. The older version bundled with Anaconda prevents OpenAI responses from being decompressed.

### 2. Set up the API key

Create a file named `.env` (starting with a dot, no extension) in **the same folder as the notebook**, containing:

```
OPENAI_API_KEY=sk-proj-your-key
```

Create the key on the [OpenAI API Keys page](https://platform.openai.com/api-keys). Setting an **expiration date** and a **monthly spending limit** when creating it is recommended.

> ⚠️ **Never write the key directly in the code, and never upload `.env` to GitHub.** The project's `.gitignore` already excludes `.env`.

### 3. Check the image assets

The following 13 images must be in the same folder as the notebook:

| File | Purpose |
| --- | --- |
| `ppt1.png` – `ppt12.png` | Layout previews shown when choosing a layout (the number in the bottom-right corner matches the dropdown) |
| `white.png` | 512×512 plain white image, used as a placeholder when no image is selected |

If any of them are missing, the program reports which ones at startup.

## Running the program

1. Open `專題實驗_done.ipynb` in VS Code and select a Python environment with the packages above as the kernel (top-right corner)
2. First time only: run "0. 安裝套件" (Install packages), then click **Restart** in the toolbar
3. Run the cells in order from "1." through "7. 啟動程式" (Launch)
4. The app window will open. While it is open, the last cell keeps showing as running; this is normal, and it finishes when you close the window

> If any error occurs, close the window, click **Restart**, and run again from "1.", since the program's internal state may no longer be valid after an error.

## How to use

1. **Enter a topic** and click 開始 (Start)
2. **Enter the number of titles** and click 生成標題 (Generate titles). You can regenerate or edit the titles directly; click 下一步 (Next) when done
3. **Choose a layout** (1–12) and click 下一步 (Next)
4. **Generate content**: click 生成內文 (Generate content), edit if needed, then click 下一步 (Next). The content is confirmed automatically even if you don't click 確認內文 (Confirm content)
5. **Generate images** (only for layouts with images): enter a keyword, click 生成圖片 (Generate images), wait about 10–30 seconds, select the number of images needed from the 3 results, then click 完成本頁 (Finish page)
6. Repeat steps 3–5 until every title is done. The presentation is saved automatically and a dialog shows where it was saved

Output files are named `簡報_YYYYMMDD_HHMMSS.pptx` and saved in the notebook's folder.

## Code structure

The notebook is divided into 8 sections:

| Section | Contents |
| --- | --- |
| 0. Install packages | For first-time setup |
| 1. Imports, keys, and global settings | Loads `.env`, checks assets, **model settings** (`OPENAI_MODEL`, `IMAGE_MODEL`, `IMAGE_QUALITY`) |
| 2. Shared functions | `doQA()` for calling the OpenAI text model, shape transparency helpers |
| 3. Cover and table of contents | `generate_ppt()` |
| 4. 12 content slide layouts | `generate_one_page_ppt()`, layout selected by `pptchoose` |
| 5. Closing slide and saving | `finish_ppt()` |
| 6. User interface | tkinter / customtkinter classes for each page |
| 7. Launch | Creates and starts the window |

After editing a section, you only need to rerun that section and section 7, not the whole notebook.

## Cost estimate

- **Text**: Each presentation makes roughly a dozen to a few dozen text model calls. With an inexpensive model such as `gpt-4o-mini`, a presentation usually costs a few cents
- **Images**: Each click of 生成圖片 (Generate images) produces 3 images, estimated at under US$0.10 at `low` quality

See the [official OpenAI pricing page](https://openai.com/api/pricing/) for actual prices.

## Notes

- **Stability AI is no longer used**: Images were originally generated with Stability AI, but its image API was shut down in December 2026. The project now uses an OpenAI image model and no longer needs a Stability key.
- **Model retirement**: OpenAI has announced that `gpt-4o-mini` is scheduled to be retired on January 14, 2027. When that happens, change `OPENAI_MODEL` in section 1 to the replacement model listed in the OpenAI dashboard. The same applies to the image model via `IMAGE_MODEL`.
- **Review AI-generated content**: The model cannot browse the web, so figures and facts it produces may be inaccurate. Verify them before using the presentation.

## Troubleshooting

| Error message | Cause and fix |
| --- | --- |
| `找不到 OPENAI_API_KEY` (OPENAI_API_KEY not found) | `.env` is missing, misnamed (e.g. `env.example` or `.env.txt`), or not in the same folder as the notebook |
| `缺少圖片素材：[...]` (Missing image assets) | Put the listed images in the same folder as the notebook |
| `429 ... no credits remaining` | The OpenAI account has no credits; add credits on the [Billing page](https://platform.openai.com/settings/organization/billing/) |
| `process() takes no keyword arguments` | brotli is too old; run `pip install -U "brotli>=1.2.0"` and Restart |
| `No module named 'xxx'` | The package isn't installed in the current kernel; run `%pip install xxx` in the notebook and Restart |
| VS Code only offers an MSSQL kernel | Install and enable the Jupyter extension. If VS Code runs from the Downloads folder, move it to Applications so it can update |
| No window appears after running | The window may be behind VS Code; click the Python icon in the Dock or switch with `Cmd + Tab` |

## Known limitations

- The table of contents slide can display at most **8 titles**; additional titles overflow the slide
- **Layouts 1 and 10** place text directly on the theme-color block, so text can be hard to read with a dark theme color
- The interface stops responding briefly while generating content and images; this is expected, just wait for it to finish
