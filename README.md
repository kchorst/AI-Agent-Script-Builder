# AI Agent Script Builder

**Version 1.0.0** · [Live demo](https://kchorst.github.io/sop-wizard.html)

Turn a standard operating procedure into a script for an employee assistant or customer-facing chatbot. The builder previews the flow and exports JSON in your browser.

![Screenshot of AI Agent Script Builder](https://kchorst.github.io/media/sop-preview.jpg)

## How to use it

1. Write each decision as a yes-or-no question, followed by a `Yes:` action and a `No:` action. Separate the decisions with blank lines.
2. Build the preview and try the decisions.
3. Choose the audience and select **Copy agent script** or **Download JSON**.

The export includes every question, both branches, and guidance for unclear answers and handoffs. It leaves out practice answers. Configure and publish the agent in your chosen platform.

## Run locally

Open [index.html](index.html) in a browser with JavaScript enabled. No build step or API key is required.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md)
