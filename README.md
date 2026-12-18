# MakerPanel Gallery Contributions

This repository accepts third-party panel submissions for the
[gallery on MakerPanel.tech](https://makerpanel.tech/gallery.html). It is only
an intake repository for the gallery, not the MakerPanel specification or website.

## Submit a panel

- [Submit a Panel Design](https://github.com/ranch-hand-robotics/makerpanel_contrib/issues/new?template=submit-panel.yml):
  describe your panel, dimensions, design license, design files or purchase link,
  and include a cover image or a renderable OpenSCAD model, plus any fit or assembly photos.
- For Photo to panel designs, **Share on MakerPanel.tech** opens the same form
  with **Customizer settings** prefilled and downloads the editable ZIP. Attach
  the ZIP and optionally its extracted `svg-preview.png` under **Design attachments**;
  the original photo is never included. HP/U fields can be left blank when
  these dimensions are present in the settings.

### Panel category

Choose **Keyboard** for keyboard panels, **Monitor** for monitor panels and
mounts, or **Input** for other input devices such as mice and trackballs.
The existing categories remain available. The website preserves the selected
category and automatically adds it to the gallery filter when a panel in that
category is published.

### Other items needed

Use the optional **Other items needed** field to list components and hardware.
Affiliate links are accepted. Copy and edit these examples with your own names
and links, keeping the dashes, spacing, and quotation marks as shown.
Add or remove item blocks as needed. Only `name` and `url` are required;
`quantity` (a whole number greater than zero) and `notes` are optional.
Use links starting with `https://` or `http://`. Leave the field blank if no
extra items are needed.

```yaml
- name: "USB controller board"
  url: "https://example.com/controller"
  quantity: 1
  notes: "Check the board dimensions before ordering."
- name: "M3 mounting screws"
  url: "https://example.com/screws"
  quantity: 4
  notes: "Choose the screw length to suit your panel and rail."
- name: "USB cable"
  url: "https://example.com/cable"
```

For configuration-dependent items, add `when: {parameter_name: value}` using
the exact Customizer parameter name and value. The web customizer shows matching
items below the preview with a disclosure that the panel author or Ranch Hand
Robotics, LLC may receive compensation through affiliate links. Cover-only
listings keep the list on the original submission.

### Gallery cover

Upload a PNG, JPEG, WebP or GIF under **Cover image** to choose the main image.
Otherwise the importer generates a cover from the attached OpenSCAD file or ZIP.
The model must produce nonempty 3D geometry with the shared MakerPanel libraries.
Keep the original ZIP attached to the issue; the gallery retains only the cover,
top-level SCAD file, and optional SVG outline.
For multiple SCAD files, fill in **OpenSCAD entry file** with the main file's
path relative to the ZIP root. Photo to panel exports are recognized automatically;
the cover shows the assembly without the traced debug object.

Raw SVGs, `svg-preview.png` reference traces under **Design attachments**, and
other photos/comments are kept but are not automatically used as the cover.
No usable model and no uploaded cover means publication fails, not a placeholder.
Commercial listings without CAD files must upload a cover. The importer does not download
models from external design links.

Review the [MakerPanel specification](https://makerpanel.tech/specification.html)
before submitting. Free/open designs and commercial panels are both welcome;
state the license for any design files you share.
Both HP and U dimensions must be supplied, directly or in customizer settings;
the importer rejects missing dimensions before publishing.

## Licensing and publication permission

The repository's [MIT license](LICENSE) covers Ranch Hand Robotics' original
repository tooling and documentation unless otherwise noted. It does **not**
override third-party contribution licenses, transfer contributors' copyrights,
or make all gallery panels MIT-licensed.

The submission form requires:

- **Creator / rights holder**: the name or organization to credit; identify
  other creators and any required attribution in the description.
- **Design license**: the terms for your original design files. Identify
  differently licensed dependencies and retain their license files and notices.
  If you are submitting a commercial listing without design files, enter
  **Listing only - design files not supplied**; this does not license the design
  for reuse.
- **Publication permission**: confirm that you own the submitted material or
  have permission to submit it, and allow MakerPanel to publish and archive
  the description, photos, and previews for the gallery listing. Note any
  separate licenses or required attribution in the panel description.
  This permission does not license the design files for reuse. MakerPanel may
  edit the gallery listing for clarity, formatting, categorization, or consistency before import and
  after acceptance, without materially misrepresenting the design, changing
  attribution or license terms, or modifying the design files. You agree not
  to seek legal remedies solely for edits within that permission, without
  giving up any rights that cannot be waived by law. You may request removal
  from the gallery at any time by filing a [takedown request](https://github.com/ranch-hand-robotics/makerpanel_contrib/issues/new?template=takedown-request.yml).
  Maintainers will review the request. Removal from
  the gallery does not erase Git history or copies others already have.

Gallery cards and detail pages show the creator, separate design/content terms,
and original submission link. Redistribution and modification rights follow each applicable
license; permission to display a listing does not grant design-file reuse rights.
Only attach files MakerPanel is permitted to redistribute. Repository PRs must
respect the same per-file licenses and attribution; they do not relicense
existing material.

Older issues missing these fields or using earlier permission wording need
explicit confirmation of the current terms from their submitters before a
new import. Have the submitter update the issue before applying `approved`.
Do not infer consent or replace a
contribution's license with MIT. Existing published archives retain their
original terms.

## Prohibited material

Do not submit illegal material or content that violates GitHub's Acceptable Use
Policies. Maintainers will reject and report suspected illegal material to
GitHub and, where appropriate or required by law, to the relevant authorities.

## Review and publication

New issues start with `pending`. Maintainers review submissions for
completeness, compatibility, licensing, and usable images, then use these labels:

| Label | Meaning |
| --- | --- |
| `pending` | Awaiting maintainer review; not approved for publication. |
| `incomplete` | Needs more information from the submitter; not publishable. |
| `approved` | Reviewed and ready for the website gallery importer. |
| `rejected` | Not accepted for the gallery. |
| `nsfw` | Not safe for the public gallery. |

`pending`, `incomplete`, `rejected`, and `nsfw` override `approved`. Use
`incomplete` when requesting missing information from the submitter, and return
the issue to `pending` when it is ready for review again. Reviewers remove all
blocking labels and apply `approved` **last**, after reviewing all edits,
comments, and attachments. GitHub restricts label changes to users with triage
access or higher; there are no per-label or owner-only label permissions. Keep
those roles limited to the intended reviewer(s).
