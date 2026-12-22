# Accessibility

iSCSIContainer has no graphical interface. It is configured with a YAML document and used through the
command line and the container log.

## Using it

- **Configuration:** one YAML document, editable with any text editor.
- **Commands:** `iscsictl` prints plain text without color. The only prompt is the one for a CHAP password;
  without a terminal the password is read from standard input.
- **Health:** `iscsictl health` reports the result as exit code and text.

## Known limitations

- **Diagrams:** the documentation contains Mermaid diagrams, which screen readers may not read in a useful
  way. The text around each diagram says the same; if something is missing there, please report it.
- **Language:** messages and documentation are in English only.

## Reporting a barrier

If something in iSCSIContainer or its documentation is hard or impossible for you to use, please open a
[bug report](https://github.com/motwok/iSCSIContainer/issues/new?template=bug_report.yml). You do not need to
tell anything about a disability. Helpful, as far as you can:

- what you wanted to do and what happened instead
- the version of iSCSIContainer and your operating system
- the assistive technology you use, if any, and its version

Screenshots and recordings are optional. If a required field of the form does not fit, write "n/a".

Reports get the
[`accessibility`](https://github.com/motwok/iSCSIContainer/issues?q=is%3Aissue+label%3Aaccessibility) label. If
there is a workaround, it is posted in the issue. This is a single-maintainer project, so there is no
promised time for a fix.

## Tested environments

Tested on 2026-12-22 with the screen reader NVDA 2026.3.3 on Windows 11, using the text it speaks and
sends to a braille display:

- `iscsictl --help` in a console window: read out completely.
- Password prompts of `iscsictl chap set` in Windows Terminal: prompts and messages are read out, the
  password is not.

No other screen reader and no physical braille display has been
tested, and no conformance with a standard such as WCAG is claimed. Reports about what works and what does
not are welcome.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). For changes to output or documentation:

- Output stays readable as plain text, line by line, without color, animation or redrawing.
- Everything can be done without answering a prompt.
- Images get an alternative text (an empty one if they are only decoration), and a diagram is also
  explained in the text.

## Maintenance

The maintainer ([@motwok](https://github.com/motwok)) keeps this page up to date. If something here is
wrong or missing, please open an issue.
