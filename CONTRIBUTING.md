\# Contributing to Corona Forge (`reginaldcoronado/corona-forge`)



Thank you for using \*\*Corona Forge\*\*! You are welcome to launch, download, and use the video production pipeline freely under the \[MIT License](LICENSE), or submit improvements for maintainer review.



\## Using or Downloading Corona Forge

\* \*\*Live Production App:\*\* Open \[https://corona-forge.pages.dev/](https://corona-forge.pages.dev/) in any modern browser.

\* \*\*Local Offline Copy:\*\* Click \*\*Code → Download ZIP\*\* on this repository and open `index.html` directly in your browser.



\## How to Contribute Code Improvements

Direct pushes to `main` are locked. To propose a new production template, timer enhancement, or bug fix:

1\. \*\*Fork\*\* this repository to your own GitHub account.

2\. Create a feature branch (`git checkout -b feat/your-improvement`).

3\. Keep all code \*\*zero-dependency\*\* (pure HTML5, CSS3, and vanilla ES6+ JavaScript) with no build steps required.

4\. Preserve isolated `coronaforge\_\*` `localStorage` keys, white-label Workspace Credentials defaults, bidirectional JSON backup/restore compatibility, and `?forge\_scene=...` handoffs to \*\*Corona Cut\*\* (`corona-cut.pages.dev`).

5\. Open a \*\*Pull Request\*\* against `main` with test notes. All PRs require maintainer review and approval before merging.

