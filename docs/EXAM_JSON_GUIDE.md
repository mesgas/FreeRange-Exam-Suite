# 📘 FreeRange Exam Suite: Exam File Guide

🇮🇹 [Leggi questa guida in italiano](GUIDA_JSON_ESAME.md)

This guide explains how to **create** an exam file and how to **use** it in FreeRange Exam Simulator.
It describes the FreeRange JSON format accepted by versions **3.6 and later**. Features marked **(v4.0+)** require version 4.0.

**Contents**

1. [Quick start](#1-quick-start)
2. [Four ways to create an exam](#2-four-ways-to-create-an-exam)
3. [JSON file structure](#3-json-file-structure)
4. [Question types](#4-question-types)
5. [Exhibits (images)](#5-exhibits-images)
6. [How answers are scored](#6-how-answers-are-scored)
7. [Using the exam in the Simulator](#7-using-the-exam-in-the-simulator)
8. [Other supported formats](#8-other-supported-formats)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Quick start

1. Install **FreeRange Exam Suite** from the [Microsoft Store](https://apps.microsoft.com/detail/9NSKJD6DV0KL?mode=full).
2. Open **FreeRange Exam Builder**, click **New**, add your questions (see [section 2.1](#21-with-freerange-exam-builder-recommended)) and **Save** the exam.
3. Open **FreeRange Exam Simulator** and drag the file onto the setup page (or click **Browse...**).
4. Choose **Exam Mode** or **Study Mode**, then click **START EXAM**.

To see how every question type is written in JSON, read [section 4](#4-question-types) or the example file [`examples/Exam_Template_All_Types.json`](../examples/Exam_Template_All_Types.json).

---

## 2. Four ways to create an exam

### 2.1 With FreeRange Exam Builder (recommended)

The Builder writes a valid file for you, so you never have to touch the JSON.

1. Click **New**, then fill in **Exam Title**, **Exam Code**, **Time (min)** and **Passmark** under *Exam Properties*.
2. Click **Add**, then choose the question type with the type buttons of the editor: Single Choice, Multiple Choice, Fill in the Blank, Drag & Drop or CLI Simulation.
3. Write the text, the options and the correct answers. Optionally add a **Topic**, an **Explanation** and an image (**Load Image**).
4. **(v4.0+)** Click **Preview** to see the question exactly as a candidate will see it.
5. **(v4.0+)** Click **Quality check** to find missing answers, unmatched blanks, duplicate IDs and other mistakes.
6. Click **Save**. The file is saved as `.json` in the FreeRange format.

### 2.2 From Excel (v4.0+)

1. In the Builder, open the **Excel** menu and choose **Create Excel template...**
2. Fill in the **Questions** sheet, one row per question. The **Help** sheet repeats the rules below.
3. Choose **Excel → Import from Excel...** (or simply **Open** the `.xlsx` file), check the questions and **Save** them as JSON.

| Column | Content |
|---|---|
| `ID` | Question number |
| `Type` | `SC` single choice, `MC` multiple choice, `TF` true/false, `FITB` fill in the blank, `DND` drag & drop, `CLI`, `ESSAY` |
| `Topic` | Topic or exam domain |
| `Question` | Question text (use `___` for each blank) |
| `A` … `J` | Answer options (SC, MC) or draggable items (DND) |
| `Answer` | See the next table |
| `Explanation` | Shown in Study Mode and in the review |
| `CLI Env` | CLI environment, for example `cisco_router` |
| `Image` | Path of a PNG/JPG image, absolute or relative to the Excel file (optional) |

| Type | How to write `Answer` |
|---|---|
| `SC` | One letter: `B` |
| `MC` | Letters separated by commas: `A,C` |
| `TF` | `A` (true) or `B` (false) |
| `FITB` | One answer per blank, separated by `;`. Alternatives with `\|`, e.g. `443 ; DHCP\|Dynamic Host Configuration Protocol` |
| `DND` | One line per target: `Label => Answer` |
| `CLI` | One command per line |
| `ESSAY` | Keywords separated by commas |

The **Exam** sheet holds the title, code, time, passmark and format.

> `TF` and `ESSAY` are saved only in the Moodle XML format (see [section 8](#8-other-supported-formats)).

### 2.3 With the AI question generator (v4.0+)

The Builder can write questions for you from your own study material by using **Claude** (Anthropic).

1. Click **Generate with AI** in the question list.
2. Enter your **Anthropic API key**. You can choose to remember it on this computer, encrypted with Windows data protection.
3. Load a **PDF / TXT** file or paste your notes. Then choose the number of questions, language, difficulty and question types.
4. Click **Generate questions**, review the result and tick the questions to add to the exam.

> This is the only feature that connects to the Internet. Your material is sent to Anthropic only when you click **Generate**. The API is a paid third-party service billed by Anthropic.

### 2.4 By hand, or with an AI chat assistant

Any text editor works (Notepad, VS Code...). Follow the structure in [section 3](#3-json-file-structure) and:

- save the file with the **UTF-8** encoding and the `.json` extension;
- check that the JSON is valid (no trailing commas, quotes inside text escaped as `\"`);
- open the file in the Builder and run **Quality check**.

The [README](../README.md#-ai-json-generator-prompt) contains a ready-made prompt to convert your notes into this format with any AI chat assistant.

---

## 3. JSON file structure

An exam file has two parts: `Properties` (exam settings) and `Questions` (the list of questions).

```json
{
  "Properties": {
    "Title": "My Practice Exam",
    "ExamCode": "NET-100",
    "TimeLimit": 60,
    "Passmark": 700,
    "Format": "FreeRange (JSON)"
  },
  "Questions": [
    { "Id": 1, "Topic": "Networking", "Text": "...", "...": "..." }
  ]
}
```

### 3.1 Properties

| Field | Type | Default | Description |
|---|---|---|---|
| `Title` | text | `FreeRange Exam` | Exam name shown in the Simulator |
| `ExamCode` | text | `N/A` | Exam code, e.g. `200-301` |
| `TimeLimit` | integer | `120` | Duration in **minutes** |
| `Passmark` | integer | `800` | Passing score out of **1000** |
| `Format` | text | `FreeRange (JSON)` | Used by the Builder; leave it as shown |

The time and the passmark can also be changed in the Simulator before starting.

### 3.2 Fields of every question

| Field | Required | Description |
|---|---|---|
| `Id` | yes | Unique number of the question |
| `Text` | yes | Question text |
| `Topic` | recommended | Topic or domain. It is used for the topic filter and the per-topic statistics. Default: `General` |
| `Explanation` | recommended | Why the answer is correct. Shown in Study Mode and in the review |
| `ImageBytes` | no | Attached image (exhibit), see [section 5](#5-exhibits-images) |
| type flag | – | `IsMultipleChoice`, `IsFillInTheBlank`, `IsDragAndDrop` or `IsCli` set to `true`. **Set at most one.** With no flag, the question is single choice |

> **Older files with `Sections`.** Files that group questions in `"Sections": [ { "Title": "...", "Questions": [...] } ]` are still accepted. All sections are merged into one list. For new files use the simpler `Questions` list.

---

## 4. Question types

### 4.1 Single choice

One correct answer. `Answer` contains the letter of the correct option.

```json
{
  "Id": 1,
  "Topic": "Networking",
  "Text": "Which device forwards packets between different networks?",
  "Options": [
    { "Alphabet": "A", "Text": "Switch" },
    { "Alphabet": "B", "Text": "Router" },
    { "Alphabet": "C", "Text": "Hub" },
    { "Alphabet": "D", "Text": "Access point" }
  ],
  "Answer": "B",
  "Explanation": "Routers forward packets between networks by using IP addresses."
}
```

- Letters start from `A` and follow the order of the options (up to `J`).
- **True/False:** write it as a single choice with two options, `True` and `False`.

### 4.2 Multiple choice

Two or more correct answers. Set `"IsMultipleChoice": true` and list the letters in `Answers`.

```json
{
  "Id": 2,
  "Topic": "Security",
  "Text": "Which TWO protocols encrypt the traffic they carry? (Choose two.)",
  "IsMultipleChoice": true,
  "Options": [
    { "Alphabet": "A", "Text": "HTTPS" },
    { "Alphabet": "B", "Text": "Telnet" },
    { "Alphabet": "C", "Text": "SSH" },
    { "Alphabet": "D", "Text": "FTP" }
  ],
  "Answers": ["A", "C"],
  "Explanation": "HTTPS and SSH encrypt the session; Telnet and FTP do not."
}
```

> ⚠️ Write the letters as a list `["A", "C"]` or separated by commas `"A,C"`. **Do not join them** (`"AC"`): the answer would be scored as wrong.

The candidate must select **exactly** the correct options: there is no partial credit.

### 4.3 Fill in the blank

Put three underscores `___` in the text for every blank. `Answers` contains one answer per blank, **in the same order**.

```json
{
  "Id": 3,
  "Topic": "Services",
  "Text": "HTTPS uses TCP port ___ by default, and DNS uses port ___.",
  "IsFillInTheBlank": true,
  "Answers": ["443", "53"]
}
```

- **Alternatives:** separate the accepted answers with `|`, for example `"DHCP|Dynamic Host Configuration Protocol"`.
- Upper and lower case are ignored, and spaces at the start and end are removed.
- A comma and a dot are equivalent (`3,5` = `3.5`).
- The number of `___` must match the number of answers.
- The Simulator also reads the old name `Blanks`, but the Builder recognizes only `Answers`: use `Answers` in new files.

### 4.4 Drag and drop (matching and ordering)

Set `"IsDragAndDrop": true`.

- `Draggables`: all the items the candidate can drag, including any **distractors** (items that belong to no target).
- `Targets`: the drop zones. Each one has a `Label` and the correct `Answer`.

```json
{
  "Id": 4,
  "Topic": "Services",
  "Text": "Match each protocol to its default port. Not all protocols are used.",
  "IsDragAndDrop": true,
  "Draggables": ["SSH", "DNS", "HTTPS", "SMTP"],
  "Targets": [
    { "Label": "TCP 22", "Answer": "SSH" },
    { "Label": "UDP/TCP 53", "Answer": "DNS" },
    { "Label": "TCP 443", "Answer": "HTTPS" }
  ]
}
```

- Each `Answer` must be **exactly identical** to one of the `Draggables`, including upper/lower case and spaces.
- **Ordering questions:** use labels such as `Step 1`, `Step 2`... as targets.
- The same item can be the answer of more than one target.
- The candidate can drag the items with the mouse, or click an item and then a target.

### 4.5 CLI simulation

The candidate types commands in a simulated terminal. Set `"IsCli": true`, choose the environment in `CliEnv` and list the required commands in `Answers`.

```json
{
  "Id": 5,
  "Topic": "Device configuration",
  "Text": "Set the hostname to R1, assign 192.168.1.1/24 to GigabitEthernet0/0 and enable the interface.",
  "IsCli": true,
  "CliEnv": "cisco_router",
  "Answers": [
    "enable",
    "configure terminal",
    "hostname R1",
    "interface GigabitEthernet0/0",
    "ip address 192.168.1.1 255.255.255.0",
    "no shutdown"
  ]
}
```

- Available environments: `cisco_router` and `cisco_switch`.
- Write the commands **in full**. The abbreviations typed by the candidate (`conf t`, `int g0/0`, `no shut`) are expanded automatically.
- The commands must be typed in this order. Other commands in between (such as `show` commands) are allowed.
- Spaces and upper/lower case are ignored in the comparison.

---

## 5. Exhibits (images)

Any question can show an image (a diagram, a topology, a screenshot). Add it in the `ImageBytes` field as a **Base64** string of a PNG or JPG file:

```json
"ImageBytes": "iVBORw0KGgoAAAANSUhEUgAA..."
```

- The easiest way is the Builder: click **Load Image** in the question and the image is converted for you.
- A `data:image/png;base64,` prefix is accepted.
- The Simulator also reads the old names `ExhibitBase64` and `Image`, but the Builder recognizes only `ImageBytes`: use `ImageBytes` in new files.
- To convert an image by hand in PowerShell:

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\diagram.png")) | Set-Clipboard
```

In the Simulator the candidate opens the image with the **View Exhibit** button, in a resizable window.

---

## 6. How answers are scored

- **Score = correct answers ÷ number of questions × 1000** (rounded down). For example, 19 correct out of 22 = 863.
- The exam is **passed** when the score reaches the passmark.
- Every question is worth the same, and a question is correct only if it is **entirely** correct: all the options of a multiple choice, all the blanks, all the drag-and-drop targets, all the CLI commands. There is no partial credit.

---

## 7. Using the exam in the Simulator

### 7.1 Opening the file

Drag the file onto the setup page or click **Browse...**. The Simulator opens FreeRange JSON, Moodle XML and Aiken TXT files.

### 7.2 Settings

| Setting | Description |
|---|---|
| **Passmark / Time** | They come from the file, but you can change them |
| **Exam Mode** | Timer running; the result appears only at the end |
| **Study Mode** | Check every answer immediately and read the explanation |
| **All / Random N. / Range (Start-End)** | All questions, N random questions, or a range (e.g. questions 1–50) |
| **Smart (targeted review)** (v4.0+) | The questions you get wrong come back more often (spaced repetition) |
| **Shuffle Questions / Options** | Changes the order of questions and answer options |
| **Topics** | Practise only the selected topics |

**(v4.0+)** The **Your progress** panel shows the score chart for that exam, your mastery and the topics to strengthen. **Train these topics** starts a session on those topics only.

### 7.3 During the exam

- Move with **Previous / Next** or open the **Review Grid**. Use **Mark for Review** to come back to a question later.
- **Pause** stops the timer. **Save & Exit** saves the session, so you can resume it later.
- **(v4.0+)**:
  - text zoom with **A− / A+** or Ctrl + mouse wheel;
  - **right-click** an option to cross it out;
  - **subnet calculator** and **notepad**;
  - a warning when only a few minutes are left.

### 7.4 Results

The results page shows:

- the score and the result;
- the analysis by topic;
- the review of all answers, with the explanations.

**(v4.0+)** It also offers:

- **time analysis**, with the slowest questions;
- **Review mistakes**, which repeats only the wrong or unanswered questions;
- a **PDF report**;
- a history of all attempts.

---

## 8. Other supported formats

| Format | Extension | Question types |
|---|---|---|
| **FreeRange (JSON)** | `.json` | Single choice, multiple choice, fill in the blank, drag & drop, CLI |
| **Moodle (XML)** | `.xml` | Single choice, multiple choice, true/false, fill in the blank, drag & drop, essay |
| **Aiken (TXT)** | `.txt` | Single choice only |

In the Builder you can change the **File Format** of an exam. The Builder warns you if some questions cannot be saved in the new format. Essay questions are scored by keywords: the answer must contain at least one third of them.

---

## 9. Troubleshooting

| Problem | Solution |
|---|---|
| "No questions found" when opening the file | The file must contain a `Questions` list (or `Sections` with `Questions`). Check the spelling, including upper/lower case |
| The file does not open at all | The JSON is not valid: look for trailing commas, missing quotes or unescaped `"` inside the text. Save the file as UTF-8 |
| A correct multiple-choice answer is scored as wrong | Write `"Answers": ["A", "C"]` or `"A,C"`, never `"AC"` |
| A fill-in-the-blank question is always wrong | The number of `___` in the text must match the number of answers |
| A drag-and-drop answer is always wrong | Each `Answer` of the targets must be identical to one of the `Draggables` |
| A CLI question is always wrong | Write the required commands in full (`configure terminal`, not `conf t`) and in the right order |
| The image does not appear | The Base64 string must contain a complete PNG or JPG file |
| The Builder shows no answers or no image for a question that works in the Simulator | The file uses the old names `Blanks` or `ExhibitBase64`: rename them to `Answers` and `ImageBytes` |
| Statistics or the review show the wrong question | Every question needs a different `Id` |

💡 Before publishing an exam, open it in the Builder and run **Quality check (v4.0+)**: it finds most of these problems automatically.
