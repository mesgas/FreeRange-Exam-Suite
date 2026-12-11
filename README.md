# 🐔 FreeRange Exam Suite (v4.0)

![Version](https://img.shields.io/badge/version-4.0-blue.svg)
![Privacy](https://img.shields.io/badge/privacy-Offline--first_/_No_telemetry-green.svg)
![Languages](https://img.shields.io/badge/languages-7_Supported-orange.svg)
![Platform](https://img.shields.io/badge/platform-Windows-lightgrey.svg)
<div align="center">
<img src="Vertical.png" width="900">

<a href="https://apps.microsoft.com/detail/9NSKJD6DV0KL?mode=full"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="220" alt="Get it from Microsoft"></a>
</div>

> 🛒 **FreeRange Exam Suite is available only on the [Microsoft Store](https://apps.microsoft.com/detail/9NSKJD6DV0KL?mode=full).** This repository is for information only: it describes the suite and the exam file format, and it contains no downloads.

**FreeRange Exam Suite** is a powerful, lightweight, offline-first desktop suite designed for IT certification exam preparation (Cisco CCNA/CCNP, CompTIA, AWS, Microsoft, etc.). 

The suite consists of two standalone applications:
1. **FreeRange Exam Simulator**: An interactive exam environment featuring realistic exam mechanics, timer controls, detailed topic statistics, progress tracking and instant answer reviews.
2. **FreeRange Exam Builder**: A visual editor to create, edit, check and export custom exam files without writing a single line of code.
<div align="center">
 
| Splash Simulator | Splash Builder |
| :---: | :---: |
| <img src="splash_sim.png" width="400"> | <img src="splash_bui.png" width="400"> |

</div>

---

## 📘 Exam File Guide: create and use your exams

Everything you need to write an exam file and practise with it:

| | Guide |
| :---: | :--- |
| 🇬🇧 | **[Exam File Guide (English)](docs/EXAM_JSON_GUIDE.md)** |
| 🇮🇹 | **[Guida ai file d'esame (Italiano)](docs/GUIDA_JSON_ESAME.md)** |

The guide covers:

* the JSON structure, with an example for every question type;
* images (exhibits) and how answers are scored;
* how to create an exam with the Builder, from Excel or with the AI generator;
* how to use it in the Simulator;
* a troubleshooting table.

**Example files** (to read, to see how each question type is written)

* [`examples/Exam_Template_All_Types.json`](examples/Exam_Template_All_Types.json): one question of every type (single choice with an exhibit, multiple choice, true/false, fill in the blank, drag & drop, ordering, CLI).
* [`Exam_Sample.json`](Exam_Sample.json) and [`Exam_Sample_v3.6.json`](Exam_Sample_v3.6.json): demo exams.

---

## ✨ Key Features

### 🚀 Exam Simulator
* **Multiple Question Types**:
  * **Single Choice & Multiple Choice** questions.
  * **Inline Fill-in-the-Blank** (`___` placeholders, with accepted alternatives).
  * **Advanced Drag & Drop**: Full mouse drag-and-drop & click-to-place support for matching, sequencing/ordering (e.g., Step 1 to 5), multi-use answers, and distractors.
  * **CLI Simulation**: A simulated Cisco router/switch terminal with command abbreviations.
* **Exhibit Support**: View attached diagrams and topology images (`.jpg`/`.png` Base64) in high-resolution popups.
* **Topic Filtering**: Selectively study specific topics or domains within an exam.
* **Flexible Modes**: Exam or Study mode; all questions, N random questions, a range (e.g., Q1 to Q50) or **Smart** targeted review.
* **Real-time Controls**: Pause/resume timer, shuffle questions/options, text zoom, cross-out options, subnet calculator and notepad.
* **Comprehensive Results**:
  * Score gauge vs. passmark and topic-by-topic performance breakdown.
  * Time analysis with the slowest questions.
  * Full answer review with explanations, **Review mistakes** session and **PDF report**.
  * History and progress chart for every exam.

### 🛠️ Exam Builder
* **All question types**: Single Choice, Multiple Choice, Fill-in-the-Blank, Drag & Drop and CLI (plus True/False and Essay in Moodle XML).
* **Visual Drag & Drop Editor**: Easily configure targets, draggable items, and distractors.
* **Exhibit Image Attachment**: Embed images directly into questions via automatic Base64 encoding.
* **Quality check & Student preview**: Find broken questions before publishing and see each question as the candidate will.
* **Excel import/export**: Write your questions in a spreadsheet and import them in one click.
* **AI question generator (optional)**: Create questions from your own study material with Claude by Anthropic, using your own API key.
* **Multiple formats**: FreeRange JSON, Moodle XML and Aiken TXT.

---

## 🌐 Native Multi-Language Support

Both the Simulator and Builder feature a built-in language selection screen upon launch, supporting **7 languages**:

| Flag | Language | Flag | Language |
| :---: | :--- | :---: | :--- |
| 🇮🇹 | Italian | 🇩🇪 | German |
| 🇬🇧 | English | 🇵🇹 | Portuguese |
| 🇪🇸 | Spanish | 🇨🇿 | Czech |
| 🇫🇷 | French | | |

---

## 🔒 Security & Privacy Architecture

* **Offline-first**: Every exam and study feature works without an Internet connection. No telemetry, no tracking scripts and no background connections.
* **One optional online feature**: The Builder's AI question generator contacts the Anthropic API **only** when you click *Generate*, with your own API key. If you don't use it, the suite never goes online.
* **Local Data Persistence**: Exam files, images, history and settings are stored only on your computer (in the `FreeRange Exam Suite` folder of your user profile).
* **GDPR & PII Compliant**: Collects zero personal data or corporate credentials.
* **Standard Privileges**: Operates strictly within the non-privileged user context at runtime.

---

## 🚀 What's New in Version 4.0

* **New modern interface** with light and dark themes and crisp vector icons.
* **Simulator**:
  * text zoom;
  * history and progress chart, mastery and topics to strengthen;
  * **Smart** targeted review (spaced repetition);
  * **Review mistakes**;
  * time analysis;
  * cross-out options;
  * subnet calculator and notepad;
  * PDF report.
* **Builder**: quality check, student preview, Excel import/export and the optional AI question generator.
* **Full compatibility**: exam files, licenses, CLI environments and saved sessions from version 3.x keep working.

<details>
<summary><b>What's New in Version 3.6.0.0</b></summary>

* **Fully Revamped UI**: A completely revised and improved graphical interface, offering a more modern, cleaner, and highly intuitive user experience.
* **Complete Codebase Overhaul**: The underlying application code has been entirely refactored and optimized from the ground up for maximum stability and performance.
* **Evaluation Engine Fix**: Resolved a critical bug where shuffling options caused incorrect grading for Multiple Choice and list-based answers.
* **Dynamic UI Translations**: The "Info/About" screen now fully supports dynamic translations based on the user's selected UI language.
* **Microsoft Store Readiness**: Replaced the legacy installer with a fully compliant MSIX package (`FreeRangeExamSuite_3.6.0.0.msix`), ensuring seamless installation, secure sandboxing, and direct validation through the [Microsoft Store](https://apps.microsoft.com/detail/9NSKJD6DV0KL?mode=full).

</details>

---

## 📸 Application Screenshots

<div align="center">

### 🚀 Exam Simulator
| Exam Setup & Progress | Exam Simulation |
| :---: | :---: |
| <a href="screenshots/01_setup_progress.png"><img src="screenshots/01_setup_progress.png" width="420"></a> | <a href="screenshots/02_exam_question.png"><img src="screenshots/02_exam_question.png" width="420"></a> |
| <sub>Pick your exam and track your progress: score chart, mastery and topics to strengthen.</sub> | <sub>Realistic simulation with timer, question grid and text zoom.</sub> |

| Exhibits | Drag & Drop (dark theme) |
| :---: | :---: |
| <a href="screenshots/03_exhibit.png"><img src="screenshots/03_exhibit.png" width="420"></a> | <a href="screenshots/04_drag_and_drop_dark.png"><img src="screenshots/04_drag_and_drop_dark.png" width="420"></a> |
| <sub>Questions with exhibits, just like the real exam.</sub> | <sub>Drag and drop questions, shown here with the dark theme.</sub> |

| CLI Simulation | Subnet Calculator |
| :---: | :---: |
| <a href="screenshots/05_cli_simulation_dark.png"><img src="screenshots/05_cli_simulation_dark.png" width="420"></a> | <a href="screenshots/06_subnet_calculator_dark.png"><img src="screenshots/06_subnet_calculator_dark.png" width="420"></a> |
| <sub>Simulated CLI terminal: configure routers and switches by typing commands.</sub> | <sub>Subnet calculator and converter always at hand.</sub> |

| Study Mode | Results Dashboard |
| :---: | :---: |
| <a href="screenshots/07_study_mode_reveal.png"><img src="screenshots/07_study_mode_reveal.png" width="420"></a> | <a href="screenshots/08_results_dashboard.png"><img src="screenshots/08_results_dashboard.png" width="420"></a> |
| <sub>Study mode: instant solution and explanation, with ruled-out options crossed out by right-click.</sub> | <sub>Results by topic, time analysis, mistake review and PDF report.</sub> |

### 🛠️ Exam Builder
| Exam Builder | AI Question Generator |
| :---: | :---: |
| <a href="screenshots/09_builder_editor.png"><img src="screenshots/09_builder_editor.png" width="420"></a> | <a href="screenshots/10_builder_ai_generator_dark.png"><img src="screenshots/10_builder_ai_generator_dark.png" width="420"></a> |
| <sub>FreeRange Builder: create exams with a visual editor and a quality check.</sub> | <sub>Generate questions with AI from a PDF or your notes and pick the ones to add.</sub> |

</div>

---

## 📦 Installation & Quick Start

1. Install **FreeRange Exam Suite** from the [Microsoft Store](https://apps.microsoft.com/detail/9NSKJD6DV0KL?mode=full). Updates are installed automatically.
2. Launch **FreeRange Exam Simulator** or **FreeRange Exam Builder** from the Start Menu.
3. Create your first exam with the Builder (see the [Exam File Guide](docs/EXAM_JSON_GUIDE.md)), then open it in the Simulator and click **START EXAM**.

---

## 📄 Exam JSON File Structure (quick reference)

An exam file contains `Properties` (exam settings) and a `Questions` list. The **[full guide](docs/EXAM_JSON_GUIDE.md)** explains every field.

```json
{
  "Properties": {
    "Title": "Cisco CCNA - Practice Exam",
    "ExamCode": "200-301",
    "TimeLimit": 90,
    "Passmark": 825
  },
  "Questions": [
    {
      "Id": 1,
      "Topic": "Network Fundamentals",
      "Text": "Which protocol operates at the Transport Layer (Layer 4) of the OSI model?",
      "Options": [
        { "Alphabet": "A", "Text": "TCP" },
        { "Alphabet": "B", "Text": "IP" },
        { "Alphabet": "C", "Text": "HTTP" },
        { "Alphabet": "D", "Text": "Ethernet" }
      ],
      "Answer": "A",
      "Explanation": "TCP is a Layer 4 protocol; IP is Layer 3, HTTP is Layer 7, Ethernet is Layer 2."
    }
  ]
}
```

| Question type | What to set |
| :--- | :--- |
| **Single choice** | `Options` + `"Answer": "B"` |
| **Multiple choice** | `"IsMultipleChoice": true` + `Options` + `"Answers": ["A", "C"]`. Never join the letters as `"AC"` |
| **Fill in the blank** | `"IsFillInTheBlank": true`, one `___` per blank in `Text`, `"Answers": ["443", "DHCP\|Dynamic Host Configuration Protocol"]`. Use `\|` for accepted alternatives |
| **Drag & drop** | `"IsDragAndDrop": true` + `Draggables` (items, including distractors) + `Targets` (`Label` + `Answer`) |
| **CLI simulation** | `"IsCli": true` + `"CliEnv": "cisco_router"` (or `cisco_switch`) + `Answers` with the required commands written in full |
| **Exhibit (any type)** | `"ImageBytes": "<Base64 PNG/JPG>"` |

* Optional on every question: `Topic` (for statistics and topic filters) and `Explanation` (shown in Study Mode and in the review).
* `TimeLimit` is in minutes; `Passmark` is out of 1000.
* Older files that group questions in `"Sections": [{ "Questions": [...] }]` still open normally.
* The Simulator also reads the old field names `Blanks` and `ExhibitBase64`, but the Builder recognizes only `Answers` and `ImageBytes`: use these in new files.

---

## 🤖 AI JSON Generator Prompt

Do you have study notes, course slides or your own questions in a PDF or text file? You can ask an AI assistant (Claude, ChatGPT, Gemini...) to turn your material into a FreeRange exam file, complete with explanations.

> 💡 **FreeRange Exam Builder 4.0** has this built in: click **Generate with AI**, load your PDF or notes, choose the number of questions and pick the ones to keep. See the [guide](docs/EXAM_JSON_GUIDE.md#23-with-the-ai-question-generator-v40).

Copy the following prompt into your AI assistant, then paste your material. Save the answer as a `.json` file, open it in the Builder and run **Quality check** before you study with it.

<details>
<summary><b>Click to expand and copy the AI Prompt</b></summary>

> You are an expert IT certification instructor and a strict JSON data converter.
> I will provide you with my study material (notes, course text or my own questions). Your task is to turn it into a COMPLETE, valid JSON exam file compatible with FreeRange Exam Suite. If the material contains questions, convert them; otherwise write new practice questions that test the material.
> 
> You MUST write a brief, accurate explanation of the correct answer in the `Explanation` field of every question, and a short `Topic` for every question.
> 
> **CRITICAL RULE**: The output MUST be a single, complete JSON object following this exact structure. Place all the questions inside the `"Questions"` array and number the `Id` fields 1, 2, 3... Choose ONE of the templates for each question based on its type. Do NOT mix fields between types.
> 
> ```json
> {
>   "Properties": {
>     "Title": "AI Generated Practice Exam",
>     "ExamCode": "AUTO-GEN",
>     "TimeLimit": 120,
>     "Passmark": 800
>   },
>   "Questions": [
> 
>     // TEMPLATE 1: SINGLE CHOICE (exactly one correct answer)
>     {
>       "Id": 1,
>       "Topic": "Infer short category",
>       "Text": "Question text here?",
>       "Options": [
>         { "Alphabet": "A", "Text": "First option" },
>         { "Alphabet": "B", "Text": "Second option" },
>         { "Alphabet": "C", "Text": "Third option" },
>         { "Alphabet": "D", "Text": "Fourth option" }
>       ],
>       "Answer": "A",
>       "Explanation": "Explanation of why A is correct."
>     },
> 
>     // TEMPLATE 2: MULTIPLE CHOICE (2 or more correct answers)
>     {
>       "Id": 2,
>       "Topic": "Infer short category",
>       "Text": "Which TWO statements are true? (Choose two.)",
>       "IsMultipleChoice": true,
>       "Options": [
>         { "Alphabet": "A", "Text": "First option" },
>         { "Alphabet": "B", "Text": "Second option" },
>         { "Alphabet": "C", "Text": "Third option" },
>         { "Alphabet": "D", "Text": "Fourth option" }
>       ],
>       "Answers": ["A", "C"],
>       "Explanation": "Explanation of why A and C are correct."
>     },
> 
>     // TEMPLATE 3: DRAG AND DROP (matching or ordering)
>     // Every target Answer must be IDENTICAL to one of the Draggables.
>     {
>       "Id": 3,
>       "Topic": "Infer short category",
>       "Text": "Match each item to its category.",
>       "IsDragAndDrop": true,
>       "Draggables": ["Item 1", "Item 2", "Unused distractor"],
>       "Targets": [
>         { "Label": "Category 1", "Answer": "Item 1" },
>         { "Label": "Category 2", "Answer": "Item 2" }
>       ],
>       "Explanation": "Explanation of the matching logic."
>     },
> 
>     // TEMPLATE 4: FILL IN THE BLANK
>     // Write exactly three underscores ___ for each missing word, and one answer per blank in the same order.
>     // Separate accepted alternatives with | (for example "HTTP|Hypertext Transfer Protocol").
>     {
>       "Id": 4,
>       "Topic": "Infer short category",
>       "Text": "The protocol is ___ and the port is ___.",
>       "IsFillInTheBlank": true,
>       "Answers": ["HTTP|Hypertext Transfer Protocol", "80"],
>       "Explanation": "Explanation for the blanks."
>     }
> 
>   ]
> }
> ```
> 
> **STRICT OUTPUT CONSTRAINTS:**
> 1. Output ONLY valid, parsable JSON, without the `//` comment lines shown above.
> 2. The output MUST start with `{ "Properties":` and end with the closing `}` of the root object.
> 3. Escape all quotes inside strings properly (`\"`).
> 4. Write multiple-choice answers as a list of letters (`["A", "C"]`), never joined together (`"AC"`).
> 5. Do NOT output any markdown formatting (do not use ```json code blocks). Start directly with `{` and end with `}`.

</details>

> ⚠️ Use only material you have the right to use. Real exam questions are protected by the certification vendors' confidentiality agreements.

---

### ⚖️ License & Legal
Copyright © 2026 mesgas (Mario Messina). All rights reserved.

FreeRange Exam Suite™, FreeRange Exam Simulator™, and FreeRange Exam Builder™ are trademarks of mesgas.
All other trademarks, product names, logos, and certification names mentioned within the application (including but not limited to Cisco®, Microsoft®, CompTIA®, AWS®, or other third-party vendor certification programs) belong to their respective owners. Their use within this software is solely for descriptive and educational purposes to identify exam compatibility and does not imply any affiliation, sponsorship, or endorsement by the trademark holders.
