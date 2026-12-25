# Hermes QA Diagrams

[한국어](../diagrams.md) | English

The 526 test cases of the [QA sheet](hermes-functional-QA-1.0.8.xlsx) in 23 diagrams, for Hermes Desktop 1.0.8 with the English interface. Click a picture to enlarge it.

This page has only the pictures and short descriptions. To click a number and see its preparation, steps and expected result, or to see the arrows as a table, open the [web page](https://kimdaehwan99.github.io/hermes-qa-ko/en/).

## How to read them

- Each arrow is one way to test. A red arrow is a way with a known problem.
- `INP-02` is the number of a test case in the sheet, `BUG-025` a number on the ‘Problems found’ tab. ★ marks the 30 core checks; on a range it means that the range contains one.
- A red case number had a problem in the pre-check, and a grey number with a dashed underline could not be tried. A range such as `AGT-01–06` stays black even if a case in it has a problem.
- An arrow with long dashes has a test case that could not be tried in the pre-check. A densely dotted grey arrow or ‘Not in the sheet’ means that there is no test case: it comes from reading the code of Hermes and was not tried.

## Contents

- **At a glance**: [1. Feature tree](#1-feature-tree) · [2. Map of the screen](#2-map-of-the-screen) · [3. Menu tree](#3-menu-tree) · [4. Test environment](#4-test-environment)
- **Running the QA**: [5. How to check a test case](#5-how-to-check-a-test-case) · [6. Where most problems are](#6-where-most-problems-are)
- **Chats**: [7. Sending messages and typing during a reply](#7-sending-messages-and-typing-during-a-reply) · [8. Errors and lost connections during a reply](#8-errors-and-lost-connections-during-a-reply) · [9. Approval before running](#9-approval-before-running) · [10. Choosing how to undo](#10-choosing-how-to-undo) · [11. The states of a chat](#11-the-states-of-a-chat)
- **Agents and models**: [12. How the model is decided](#12-how-the-model-is-decided) · [13. The life of an agent](#13-the-life-of-an-agent) · [14. What each agent has for itself and what is shared](#14-what-each-agent-has-for-itself-and-what-is-shared)
- **Routines, extensions, connections**: [15. The states of a routine](#15-the-states-of-a-routine) · [16. After you close the window or turn off the computer](#16-after-you-close-the-window-or-turn-off-the-computer) · [17. Adding and removing extensions](#17-adding-and-removing-extensions) · [18. Connecting chat apps and approving people](#18-connecting-chat-apps-and-approving-people) · [19. Other computers and web access](#19-other-computers-and-web-access)
- **Installation and system**: [20. From installation to the first chat](#20-from-installation-to-the-first-chat) · [21. When Hermes does not open or the connection is lost](#21-when-hermes-does-not-open-or-the-connection-is-lost) · [22. Update, backup and restore](#22-update-backup-and-restore)
- **Version**: [23. Changes in 1.1.0](#23-changes-in-110)

## At a glance

### 1. Feature tree

![1. Feature tree](images/01-tree.png)

### 2. Map of the screen

![2. Map of the screen](images/02-screen.png)

### 3. Menu tree

![3. Menu tree](images/03-menu.png)

### 4. Test environment

![4. Test environment](images/04-env.png)

## Running the QA

### 5. How to check a test case

![5. How to check a test case](images/05-procedure.png)

### 6. Where most problems are

![6. Where most problems are](images/06-bugs.png)

## Chats

### 7. Sending messages and typing during a reply

![7. Sending messages and typing during a reply](images/07-message.png)

### 8. Errors and lost connections during a reply

![8. Errors and lost connections during a reply](images/08-trouble.png)

### 9. Approval before running

![9. Approval before running](images/09-approval.png)

### 10. Choosing how to undo

![10. Choosing how to undo](images/10-undo.png)

### 11. The states of a chat

![11. The states of a chat](images/11-chatlife.png)

## Agents and models

### 12. How the model is decided

![12. How the model is decided](images/12-model.png)

### 13. The life of an agent

![13. The life of an agent](images/13-agentlife.png)

### 14. What each agent has for itself and what is shared

![14. What each agent has for itself and what is shared](images/14-whose.png)

## Routines, extensions, connections

### 15. The states of a routine

![15. The states of a routine](images/15-routine.png)

### 16. After you close the window or turn off the computer

![16. After you close the window or turn off the computer](images/16-closed.png)

### 17. Adding and removing extensions

![17. Adding and removing extensions](images/17-extend.png)

### 18. Connecting chat apps and approving people

![18. Connecting chat apps and approving people](images/18-messenger.png)

### 19. Other computers and web access

![19. Other computers and web access](images/19-remote.png)

## Installation and system

### 20. From installation to the first chat

![20. From installation to the first chat](images/20-firstrun.png)

### 21. When Hermes does not open or the connection is lost

![21. When Hermes does not open or the connection is lost](images/21-repair.png)

### 22. Update, backup and restore

![22. Update, backup and restore](images/22-update.png)

## Version

### 23. Changes in 1.1.0

![23. Changes in 1.1.0](images/23-next.png)
