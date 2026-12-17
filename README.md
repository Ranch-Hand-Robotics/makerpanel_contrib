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

### Gallery cover

Upload a PNG, JPEG, WebP or GIF under **Cover image** to choose the main image.
Otherwise CI generates an 800×520 cover from the attached OpenSCAD file or ZIP.
The model must produce nonempty 3D geometry; bundle its dependencies in the ZIP.
For multiple SCAD files, fill in **OpenSCAD entry file** with the main file's
path relative to the ZIP root. Photo to panel exports are recognized automatically;
the cover shows the assembly without the traced debug object.

Raw SVGs, `svg-preview.png` reference traces under **Design attachments**, and
other photos/comments are kept but are not automatically used as the cover.
No usable model and no uploaded cover means publication fails, not a placeholder.
Commercial listings without CAD files must upload a cover. CI does not download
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
- **Listing content license**: the license or explicit permission covering the
  description, photographs and previews, including other creators' attribution.
  The form prefills an editable grant to publish and archive these listing
  materials. Keep or edit it, or replace it with a license such as CC-BY-4.0.
  Do not assume a design license also covers someone else's photos.
- **Publication permission**: confirm that you own the submitted material or
  have permission to submit it, and authorize publication and archiving under
  the stated licenses and permissions.

Gallery cards and detail pages show the creator, separate design/content terms,
and original submission link. The original issue and permissions are archived
with uploads. Redistribution and modification rights follow each applicable
license; permission to display a listing does not grant design-file reuse rights.
Only attach files MakerPanel is permitted to redistribute. Repository PRs must
respect the same per-file licenses and attribution; they do not relicense
existing material.

Older issues missing these fields need clarification and explicit confirmation
from their submitters before a new import. Do not infer consent or replace a
contribution's license with MIT. Existing published archives retain their
original terms.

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

Maintainers manually run **Import Approved Gallery Panels** in the main
repository's Actions tab. It selects only **open, approved** issues with no
blocking labels; there is no scheduled import. CI preserves the original issue,
comments, approval event, settings, and GitHub uploads, backs them up here,
scans the imported website files and backups for suspected secrets before either
repository push, validates and commits the website gallery, and waits for successful deployment
before closing the imported issues. Failures leave issues open for retry.
Opening or approving an issue alone does not publish it or modify the spec.
Scanner findings or incomplete scans block publication, but automated detection
cannot identify every secret or private detail. Reviewers must inspect uploads;
never submit credentials or private data.

### When CI requests changes

If a submission is missing required information, contains an unsafe/corrupt or
oversized ZIP, or cannot supply a valid cover, CI marks that issue `incomplete`,
removes `approved`, and comments with the reason and how to fix it. Cover feedback
distinguishes invalid images, missing dependencies, compilation errors, empty
models and rendering time limits. It does not publish raw source or renderer
logs in the comment, and identical feedback is not repeatedly posted.

This is not a rejection: the issue stays open. Update the issue or uploads and
ask a maintainer to review it again. A maintainer must remove blocking labels
and reapply `approved`; edits alone do not republish a submission.

The import batch stops at the first validation failure, before pushing either
repository. Maintainers can rerun it to process the other approved issues;
unrelated submissions are not relabeled. CI/network/tooling, security-scan and
deployment failures require maintainer investigation instead of automatically
marking contributors' submissions incomplete.

## Editable contribution backups

Imported designs are backed up under `panels/contrib-{issue-number}/`, with a
README linking the issue and website page. Each `submissions/{revision}/` keeps
the original issue/comments JSON, attachment manifest, original uploads, and
checksums. ZIPs are retained intact **and** safely expanded under
`editable/{attachment-id}/`; other uploads are copied into editable directories.
Submitted programs are not run on the host. Approved OpenSCAD is evaluated
in a browser-isolated WASM filesystem to generate missing covers from original
uploads, not from PR-edited backup files. Unsafe or oversized archives fail the
job instead of silently dropping files.

To improve a design, open a PR editing its `editable/` files here. Preserve
licenses and attribution, and do not modify original archives or checksums.
Import retries preserve those edits. A merged PR does not automatically publish
to the website; request maintainer review and publication of the updated files.

Each approval is imported once. After editing a previously approved issue,
request another review; a reviewer must remove and reapply `approved` to publish
the changes. Earlier imported revisions remain archived. If an issue is edited
before its first import, it also needs reapproval.

Changing labels blocks future imports but does not erase already-published
archives. Contact the maintainer to retract published content. Never submit
private information or material you do not have permission to publish.

### One-time maintainer setup

After publishing this repository's workflow files, run
**Actions → Configure Submission Labels** to create or update the five labels. Enable
Actions and allow the main website workflow to push its gallery commits.
In the main website repository, configure the Actions secret `CONTRIB_TOKEN`
with a fine-grained personal access token granting Contents and Issues read/write
permissions on this repository for backup
commits and post-deployment issue closure. Both repositories' branch protection
must allow the relevant workflow identities to push. The token must remain valid
for the entire job (up to two hours); stored one-hour GitHub App installation
tokens are not supported without token-generation and refresh steps. See the
[website import guide](https://github.com/Ranch-Hand-Robotics/makerpanel/blob/main/.github/README.md)
for permissions, preservation details, and troubleshooting.

Specification changes, website improvements, bugs, and general feature requests
belong in the [main MakerPanel repository](https://github.com/Ranch-Hand-Robotics/makerpanel).
