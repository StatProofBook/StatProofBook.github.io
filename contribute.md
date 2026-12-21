---
layout: page
title: Contribution Guide
permalink: /contribute/
---


Everyone can contribute to **The Book of Statistical Proofs**! For submitting content to the project, you need [LaTeX](https://en.wikipedia.org/wiki/LaTeX) and [Markdown](https://en.wikipedia.org/wiki/Markdown) processing software and a [GitHub account](https://github.com/).

*Quick Access:* [GitHub Repository](https://github.com/StatProofBook/StatProofBook.github.io) – [Repository Wiki](https://github.com/StatProofBook/StatProofBook.github.io/wiki) – [Submission Guidelines](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Writing-a-Submission) – [Proof Template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/P/-temp-.md) – [Definition Template](https://raw.githubusercontent.com/StatProofBook/StatProofBook.github.io/master/D/-temp-.md) – [Template Guidelines](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Template-Files) – [Metadata Fields](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Metadata-Fields) – [Table of Contents](/I/ToC) – [Proofs without Source](/I/PwS) – [Definitions without Source](/I/DwS) – [Dead Links](https://github.com/StatProofBook/StatProofBookTools/blob/master/report_links/Dead_Links.txt) – [StatProofBookTools](https://github.com/StatProofBook/StatProofBookTools/)

<br>
<iframe width="560" height="315" src="https://www.youtube.com/embed/krio4l1Bgcc?si=s0Coln6LAiSRddOh" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

<br>
### Submission Steps

*To submit to the StatProofBook, please follow these steps:*

1. Login to [GitHub](https://github.com/).
2. Fork the [repository belonging to this website](https://github.com/StatProofBook/StatProofBook.github.io).
3. If you're [submitting a proof](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Writing-a-Submission#proofs-and-definitions), duplicate the [template file](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Template-Files) `-temp-.md` in the subfolder `P`; if you're submitting a definition, duplicate the template file `-temp-.md` in the subfolder `D`.
4. Rename the duplicated file to `[shortcut].md` where `[shortcut]` is [an appropriate abbreviation of your proof or definition](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Naming-Conventions).
5. Rewrite the duplicated file to become the proof or definition that you want to submit, adhering to the [suggested notation](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Suggested-Notation) and [how to use LaTeX](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Using-LaTeX-and-MathJax) on the StatProofBook.
6. Fill in the [metadata fields](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Metadata-Fields) in the header of that document (enclosed by `---`), adhering to the [citing conventions](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Citing-Conventions) of the StatProofBook.
7. Commit the changes to your forked repository.
8. Launch a pull request.

* Optionally, you can also [update the index pages](https://github.com/StatProofBook/StatProofBook.github.io/wiki/Updating-the-Index-Pages) before committing your changes.
* Your branch with the new submission will be merged into the [master branch](https://github.com/StatProofBook/StatProofBook.github.io) and become live.

<br>
### Submission Procedure

*To avoid low-quality submissions, pull requests will be processed as follows:*

* When you have submitted a proof or definition, StatProofBook editor will check your content for mathematical correctness and completeness.
* When your submission is considered sufficient, it will be merged into the [StatProofBook-owned repository](https://github.com/StatProofBook/StatProofBook.github.io) with minor changes.
* When your submission is not considered sufficient, you will receive a message with modification instructions via your [GitHub PR](https://github.com/StatProofBook/StatProofBook.github.io/pulls).
* If you don't reply to this message or modify your submission within 30 days, your pull request will be closed and and not merged.