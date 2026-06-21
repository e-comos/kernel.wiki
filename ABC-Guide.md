# ABC Guide - A guide for E-comOS Kernel Develop
Welcome.<br>
This is a guide for new people for E-comOS kernel.<br>
When you come into a new community, you often want to make some contributions for community.<br>
So, let's talk about it.<br>

---

## How to Contribute
### Submit an Issue Report
If you found out a bug, you can submit one bug report to our bug [tracker](https://github.com/e-comos/kernel/issue), when you submit the report, you write these in your report:
 - What were you doing when the problem occurred?
 - What did you expect to happen?
 - What actually happened?
 - What operating system are you using?
 - What CPU architecture are you using?
 - What version of the kernel are you using?
 - What version of the compiler are you using?
 - Or , can you submit the screenshot with your report?

We'll fix your problem quickly, but some problems we won't fix, because may be it's yourself or your computer's problem.<br>
If we encounter this situation, we will mark your issue report as "WONTFIX," meaning we will not fix the issue.<br>
### Translate
There are some comments in codes, some documents or others using English only , or other language only.<br>
We need some people to translate them, if you're going to translate, please `git clone` our repo first, and send a patch to our mailing list <e-comos-kernel@groups.io>.
### Codes
The codes is most important, if you can, please join up us to develop E-comOS, we're using **1TBS, 4-spaces tab and snake_case** **only**.
We'll **reject** use the **Allman, GNU style** and **spaces, camlCase** codes in our codes.<br>
E-comOS unsupport the pull request via GitHub, please use the mailing list.
#### Vibe Code
Coder can use the AI to help they. But, you've to know, if you want to use the AI(vibe code), you **MUST**:
 - Review your code by yourself;
 - **CAN'T** send the patch and using AI to provide responses during code reviews;
 - You **CAN'T** use the AI to generate the ideas; and
 - The copyright is **YOURS**, when you push the code, your copyright line should like this:
```
        Copyright(C) YOUR NAME   YEARS
```
Not the AI compnay's name.

---

## Fork
Do you feel the community hasn't treated you well, or do you simply want to create something of your own without having to write it all from scratch? In this time, the **fork** is a great way.
### How to Fork This Project
You have rights to fork this project, just click the button called `fork`.<br>
But somebody thought the 'fork' means: After forking this project, I still need to contribute my changes back to the upstream.<br>
We can tell you: **NO**<br>
This is a "soft-fork", a truth fork ("**hard-fork**") means once you fork this project, your forked version becomes essentially independent of the upstream project. You can contribute back to the upstream, but you are not required to do so; you can simply make a clean break(e.g., LibreOffice & OpenOffice, NetBSD & OpenBSD, etc.).
### Some Legal Issues You Must Know Before Forking
If you want to fork E-comOS projects, you've to know, we're using the AGPLv3, LGPLv2.1, GPLv2 & Apache 2.0<br>
The kernel's license called AGPLv3.<br>
Please read the full text of license, then fork.

---

### Documents
We talked the codes, but we forgot documents.
In the E-comOS Operating System Project, we often use the MarkDown or paint text.
### Paint Text
When you want to write documents for E-comOS and you're using the paint text, please remember:
**The length of a line of characters is 16 centimeters.**<br>
If your line is too long, the reader can't read your document's full text. It's very bad.<br>
(NOTICE: We know there are so many kinds of English, but we don't cares which one you're using)
### Markdown
I hate the Markdown.<br>
Because when you type the Enter key, if you DO NOT add the `<br>`, Markdown cannot switch the line , in the preview ... it's looks a shit.
So, please add the `<br>` before `enter` key.