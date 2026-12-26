# 📊 AI Presentation Generator

# Overview
Making a presentation usually means researching a topic, writing an outline, filling in every slide, searching for suitable images, and then arranging all of it by hand. This project automates that process: enter a topic, and the app uses AI to generate slide titles, body text, and images, lets you pick a layout for each slide, and exports an editable PowerPoint (.pptx) file that is ready to present or refine.


https://github.com/user-attachments/assets/82f40dcf-0e3d-40c2-95b1-d94d12999728


# Features
# 1. Title Generation
- Enter a topic and the number of slides
- OpenAI generates a set of slide titles that are related, logically ordered, and not repeated
- Titles can be regenerated or edited directly before moving on

# 2. Content Generation
- Body text is generated for each slide based on its title
- The text is automatically condensed to a length suitable for a slide
- Content can be edited before it is placed on the slide
- Speaker notes are generated alongside the slide content
- Layouts with several paragraphs get one paragraph per text box

# 3. Image Generation
- Enter a keyword, and the topic is turned into an English image prompt automatically
- An OpenAI image model generates 3 images at a time
- Pick the images to use; layouts can hold one or two images
- If no image is chosen, a blank placeholder is used instead

# 4. Language
- The interface and the generated content are in English by default
- A toggle on the home page (English / Chinese) switches everything to Traditional Chinese, including prompts, slide text, and the file name

# 5. Layouts and Colors
- 12 slide layouts: text only, single image, two images, and multiple paragraphs
- Each slide can use a different layout, chosen from numbered previews
- Theme color and text color can be customized

# 6. Exported Presentation
- A cover slide, table of contents, and closing slide are added automatically
- Speaker notes are written into each slide
- The file is saved as `presentation_YYYYMMDD_HHMMSS.pptx` in the project folder, and a dialog shows where it was saved

# Installation & Setup

### Prerequisites
- Python 3.10 or later (e.g. [Anaconda](https://www.anaconda.com/))
- VS Code with the **Python** and **Jupyter** extensions, or Jupyter Notebook
- An OpenAI API account with credits

### 1. Install dependencies
Run the first code cell in the notebook, or run in a terminal:
```bash
pip install openai customtkinter python-pptx zhon python-dotenv "brotli>=1.2.0"
```

### 2. Create a `.env` file
Create `.env` in the project folder, next to the notebook. It is listed in `.gitignore` and must never be committed.
```
OPENAI_API_KEY=<your OpenAI API key>
```

### 3. Check the image assets
These files must be in the `assets` folder next to the notebook:
- `ppt1.png` – `ppt12.png`: layout previews
- `white.png`: blank image placeholder

### 4. Start the app
1. Open `ai_presentation_generator.ipynb` and select the Python environment as the kernel
2. Run the cells in order, from section 1 to section 7
3. The app window opens; the last cell keeps running until the window is closed

# Usage
1. Choose **English** or **Chinese** in the top-right corner, enter a topic, and click **Start**
2. Enter the number of slides and click **Generate titles**; edit the titles if needed, then click **Next**
3. Choose a layout (1–12) and click **Next**
4. Choose how to generate the content, click **Generate**, edit if needed, then click **Next**
5. For layouts with images, enter a keyword, click **Generate images**, **Select** the images to use, and click **Finish**
6. Repeat steps 3–5 for every slide; the presentation is saved automatically at the end

# Tech Stack
- Language : Python
- GUI : tkinter, customtkinter
- Text generation : OpenAI API (`gpt-4o-mini`)
- Image generation : OpenAI Images API (`gpt-image-2.6-flare`)
- Presentation export : python-pptx
- Image processing : Pillow
- Configuration : python-dotenv

# Project Structure

<details>
<summary>Click to expand</summary>

```
.
├── ai_presentation_generator.ipynb   # Main program
│   ├── 0. Install packages
│   ├── 1. Imports, API key, settings, and language text
│   ├── 2. Shared functions (OpenAI calls, text helpers, shape transparency)
│   ├── 3. Cover and table of contents
│   ├── 4. 12 slide layouts
│   ├── 5. Closing slide and saving
│   ├── 6. User interface
│   └── 7. Launch
├── assets
│   ├── ppt1.png – ppt12.png      # Layout previews (numbered)
│   └── white.png                 # Blank image placeholder
├── .env                      # API key (not committed)
├── .gitignore
└── README.md
```

</details>

# Sources and Licensing
Slide images are generated with the OpenAI Images API.
