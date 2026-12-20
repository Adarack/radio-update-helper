# Radio Update Helper

A personal, non-commercial tool for keeping amateur radio codeplugs up to date.

**Status: planning. There is no working code yet.**

## What it will do

1. Look up repeaters in an area when the user asks for it.
2. Compare them with the channels already in a radio's codeplug.
3. Let the user pick which changes to apply.
4. Write a channel file that the radio's own programming software can import.

It will not write to a radio directly or edit a manufacturer's binary codeplug files.

## Radios and formats

| Target | Format | Status |
|---|---|---|
| Baofeng DM-32UV | CSV import/export of the Baofeng CPS | Planned first |
| Other DMR radios | Codeplug CSV formats | Possible later |
| CHIRP-supported radios | CHIRP CSV | Possible later |

## Repeater data

The plan is to use the [RepeaterBook](https://www.repeaterbook.com/) API, subject to RepeaterBook's approval.
Access has not been granted yet.

- This is a distributed (client-side) application: it runs on the user's own computer.
- Each user supplies their own RepeaterBook token. No token is shipped with the app or stored in this repository.
- Requests are made only when the user starts them, and stop on rate-limit or authorization errors.
- Selected channels are saved only in the user's own radio files. Repeater data is not republished or redistributed.
- It is not a repeater directory, map or search site. To browse repeaters, use RepeaterBook.

When repeater data is shown: Data courtesy of [RepeaterBook.com](https://www.repeaterbook.com/).

## Secrets

Keep API tokens in a `.env` file. Git ignores it, along with other common credential files; see `.gitignore`.
Never put a token in source code, an issue or a screenshot.

## License

[MIT](LICENSE). This covers the code, not RepeaterBook's data.
