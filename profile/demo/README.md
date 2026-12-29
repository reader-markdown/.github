# Send a Markdown build report that opens offline

A build can finish in 100 seconds even when its jobs add up to 125. In this sample, tests run for 70 seconds and lint runs for 25, starting at the same time. The flowchart shows the overlap. The equation below it shows the wall time.

How do you send both to someone who doesn't have a Markdown viewer?

[Read the source](https://github.com/reader-markdown/agent-plugins/blob/main/examples/build-report.md) · [Download the HTML result](https://github.com/reader-markdown/.github/raw/refs/heads/main/profile/demo/build-report.html) · [Download the 27-second demo](https://github.com/reader-markdown/.github/raw/refs/heads/main/profile/demo/markdown-to-offline-html.mp4) · [Captions](./markdown-to-offline-html.srt)

## Reproduce the export

1. Save [build-report.md](https://github.com/reader-markdown/agent-plugins/blob/main/examples/build-report.md) with GitHub's **Download raw file** button. [Open the local file in ReaderMarkdown for Chrome](https://readermarkdown.pages.dev/guide/opening).
2. Click the pencil beside the first paragraph. Replace it with “Two jobs ran in parallel. That saved 25 seconds.” Select **Apply changes**. You can leave the source file unchanged.
3. Select **Wall time** in the outline. From the bottom-right export menu, choose **Download offline HTML**.

[![ReaderMarkdown showing the equation, JavaScript example and Download offline HTML command](./export-menu.png)](https://readermarkdown.pages.dev/guide/export)

## Test the handoff

Move the HTML to an empty folder. Disconnect from the network and open it in a browser without extensions. Check for the edited first line, two parallel branches in the diagram, four data rows, and **100 s** in the equation. The code should still have syntax highlighting.

The sample uses fictional CI timings. We tested this export with ReaderMarkdown 0.7.7 on Chrome and reopened it in a clean, offline browser. The document contains no scripts. For your own reports, check images and attachments before sharing. A link to a local PDF still needs its file. [How the export checklist works](https://readermarkdown.pages.dev/guide/export)

For a read-only preview, [open the original Markdown in ChatGPT desktop](https://readermarkdown.pages.dev/agent/chatgpt). Editing and export are available in the Chrome edition.
