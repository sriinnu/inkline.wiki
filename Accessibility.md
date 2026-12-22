# Accessibility

Every Inkline diagram is an SVG with `role="img"`, a `<title>` and a `<desc>`, and every color role clears WCAG contrast in both light and dark. Inkline can also write the alt text and a full text equivalent for you.

## Alt text and text equivalents

```bash
python skills/inkline/scripts/alt_text.py docs/arch.html            # short alt text
python skills/inkline/scripts/alt_text.py docs/arch.svg --json      # alt, description and long text
python skills/inkline/scripts/alt_text.py docs/arch.svg --markdown  # a <details> block for a README
```

It reads an Inkline `.html` or an exported `.svg` and gives:

- **Alt:** at most 125 characters, cut at a word, never "diagram of a diagram".
- **Description:** the diagram's `<desc>`.
- **Long text:** groups, nodes and `A → B (label)` connections, or numbered messages for a sequence diagram, capped at 40 lines with a `+N more` note. Unlabelled shapes, unlabelled self-loops, repeated lines and unlabelled plain lines in a plan, blueprint, map or section are left out. Charts, and drawings with nothing named left, get no long text; describe the data in prose instead.

For example, the architecture diagram on the [Diagram types](Diagram-Types#architecture) page gives:

```markdown
<details>
<summary>Text description</summary>

A street parcel locker keeps the day's codes on its own panel and syncs with the cloud service each morning. The courier's phone, bookings, door events and text messages go through the cloud.

**Groups**

- ON THE STREET: Locker panel, Courier phone
- OUR CLOUD: Bookings, Locker service, Door events

**Ungrouped**

- Text sender

**Connections**

- Locker service → Locker panel \(MQTT\)
- Locker service → Bookings \(SQL\)
- Locker service → Door events \(EVENT\)
- Courier phone → Locker service \(HTTPS\)
- Door events → Text sender \(TEXT\)

</details>
```

Labels are treated as untrusted text: the Markdown output is escaped, so a label can never inject HTML or a link.

## Embeds

`embed_snippet.py` (and `/inkline:export-diagram --embed=<site>`) uses the generated alt text by default. Pass `--alt "..."` to write your own, and `--long` to add the text description under the image.

## Self-check

`self_check.py` flags a filler `<desc>`: one that repeats the title, is a placeholder such as "TODO", or is shorter than 20 characters. A useful description says what the diagram shows, for example *"Orders move from the cart to billing, then to the warehouse."*
