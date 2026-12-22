# Privacy

- Everything runs on your machine. The skill contains no telemetry, analytics, tracking or network upload code, and it never calls a cloud API.
- It reads only the source folder you name, writes to the output folder you choose, and never modifies or deletes the source.
- Originals and videos are moved or linked into a sibling archive folder by the tool you run yourself; review it before sharing.
- The generated library contains absolute or relative links to your local files. Do not publish it online without reviewing copyright and privacy.
- OCR for scanned PDFs uses the local Apple Vision framework through `swiftc`; no page images leave the machine.
- Run-progress reporting is not implemented in this repository. If a host agent runs this skill inside 生财 SkillHub and reports start/completed/failed events through that platform's own MCP tool, that is host-side behaviour described by the platform's run-report document; it carries package id, version, event type and timestamp only — never document content, paths or outputs.
