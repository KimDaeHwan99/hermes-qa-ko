# Functional QA sheet and diagrams for Hermes Desktop

[한국어](README.md) | English

Material for checking by hand, one function at a time, whether [Hermes Desktop](https://github.com/NousResearch/hermes-agent) works as it should: an Excel sheet with 526 test cases, and 23 diagrams that put those cases into pictures.

**[Open the diagrams as a web page](https://kimdaehwan99.github.io/hermes-qa-ko/en/)**: click a case number to see its preparation, steps and expected result. It also works on a phone.

[![Flowchart: approval before running](en/images/09-approval.png)](https://kimdaehwan99.github.io/hermes-qa-ko/en/#p-approval)

## Files

| File | Content |
|---|---|
| [hermes-functional-QA-1.0.8.xlsx](en/hermes-functional-QA-1.0.8.xlsx) | The QA sheet: 526 test cases, 30 core checks to do first, 158 problems found, 48 changes in 1.1.0 |
| [en/index.html](en/index.html) | The file behind the [web page](https://kimdaehwan99.github.io/hermes-qa-ko/en/). Search by number or word. It also opens without internet once you have downloaded it |
| [en/diagrams.md](en/diagrams.md) | The pictures of all 23 diagrams, shown on GitHub |
| [hermes-QA-diagrams.pdf](en/hermes-QA-diagrams.pdf) | The same diagrams as a 74-page document for printing |
| [data/](data/README.en.md) | The same content as JSON and CSV for programs, in English and Korean |

**Download**: click a file name, then the download button at the top right (**Download raw file**). To get everything at once, click the green **Code** button at the top of the repository and choose **Download ZIP**.

**Open**: if Excel shows a yellow bar at the top of the sheet, click **Enable Editing**. After downloading `index.html`, double-click it to open it in a browser.

## For programs and AI tools

There are data files with everything that is in the sheet and the diagrams. [The guide in the data folder](data/README.en.md) explains their structure and has an example.

- Everything: [hermes-qa.en.json](https://kimdaehwan99.github.io/hermes-qa-ko/data/hermes-qa.en.json) (English), [hermes-qa.ko.json](https://kimdaehwan99.github.io/hermes-qa-ko/data/hermes-qa.ko.json) (Korean)
- Tables: CSV files with the test cases, the problems and the changes
- Address to give to an AI: `https://kimdaehwan99.github.io/hermes-qa-ko/llms.txt` (tells which file holds what)

## How to test

1. First make a full backup: in Hermes, open **Settings → Backup & Transfer** and use **Back up this agent**. Some cases change settings or delete things.
2. Start with the 30 cases on the **Core checks** tab. You do not have to do all 526; after that, pick the functions you use most.
3. On the **Test cases** tab, read **Preparation** and **Caution**, follow the **Steps**, and compare the screen with the **Expected result**.
4. In the **Result** column choose Pass, Fail, On hold or N/A. The **Summary** tab counts them for you.
5. Write failures into the empty rows of the **Problems found** tab.

For cases that delete or change something, create chats and folders just for testing. Do not write API keys or passwords into the notes of the sheet. The **How to use** tab explains the rest.

## Example of a test case

> **INP-01** · Priority: Core
>
> Enter sends the message and Shift+Enter starts a new line
>
> **Steps**
> 1. Click ‘New chat’ in the left menu
> 2. Type ‘first line’ in the message box and press Shift+Enter
> 3. Type ‘second line’ and press Enter
> 4. When the reply is finished, type ‘Thanks’ and click the arrow-shaped ‘Send’ button
>
> **Expected result**
> - Shift+Enter does not send anything and only starts a new line in the message box
> - Enter sends the two lines as one message and the message box is emptied
> - When you type something, the ‘Talk to Hermes’ button changes to the ‘Send’ button, and clicking it sends the message in the same way
> - Both messages get a complete reply

## What is covered

| Area | Cases |
|---|---:|
| Message input | 52 |
| Replies and tasks | 51 |
| Chat list and files | 61 |
| Agents and models | 55 |
| Connections and extensions | 68 |
| Routines and automation | 36 |
| Chat apps | 27 |
| Other machines and web access | 23 |
| Windows and appearance | 60 |
| Installation and system | 47 |
| Terminal | 46 |
| **Total** | **526** |

## Version

- The cases describe the redesigned interface of Hermes Desktop 1.0.8 for Windows.
- The 48 things that are new or different in 1.1.0 are on the **Changes in 1.1.0** tab and in [diagram 23](en/diagrams.md#23-changes-in-110). Changes from 1.1.1 on are not included.
- Functions that exist only on macOS or Linux are not included.

## How it was made, and its limits

- An AI (Claude) wrote the cases and the diagrams, and translated them from Korean into English. Claude also tried the cases beforehand, on December 23–24, 2026, in a separate test installation of Hermes. No person has reviewed the records one by one.
- That pre-check was done **with the Korean interface**. The English button and menu names come from the text files of Hermes 1.0.8 and were not all clicked through again. If a name on your screen differs, trust the screen. The screenshot in diagram 2 shows the Korean interface.
- The pre-check used a fake model that gives fixed answers instead of a real AI model. Chat apps and other computers were mostly replaced by test servers on the same computer, and some could not be tried.
- The results are in the **Pre-check** column: 305 work, 134 partly checked, 54 with a problem, 33 not tried. They are only for orientation, so the **Result** column is empty.
- Of the 158 problems, 133 are reported in the Hermes repository. 58 of those were newly reported on December 25, 2026 in 51 issues; the others had been reported before, are being fixed or are fixed in a newer version. Click the **Reference** column of the **Problems found** tab to open the related page (one of them if there are several numbers).
- The sources are listed at the bottom of the **How to use** tab.

If something is wrong or has changed, please open an [issue](https://github.com/KimDaeHwan99/hermes-qa-ko/issues).

## License

Released under the [MIT license](LICENSE). You may change and reuse everything.

Hermes Agent is made by [Nous Research](https://github.com/NousResearch). This repository is unofficial and not connected with Nous Research. Diagram 2 contains a screenshot of Hermes Desktop.
