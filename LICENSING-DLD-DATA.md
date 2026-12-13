# How to licence data derived from the Dubai Land Department

Data files made from Dubai Land Department (DLD) records are often shared on GitHub, Hugging Face and Kaggle under
CC0, CC BY, MIT or Apache. Those labels usually do not fit: the records come under the **Open Data Licence** of the
Dubai Data portal, and that licence decides what a copy of them may carry. This note explains the choice in plain words
and gives a [LICENSE template](templates/LICENSE-dubai-open-data.md) you can copy.

It is our reading of the licence, with clause numbers so you can check each point. It is not legal advice. The licence
is the PDF linked as "Download License" on every dataset page of [data.dubai](https://data.dubai/).

## First question: is your file a copy of the data, or a work of your own?

The licence treats the two differently.

| What you publish | What the licence calls it | Which licence your file carries |
|---|---|---|
| The DLD file as downloaded, or split, filtered, joined, cleaned, translated or reformatted, with its rows still there | **Original Information** or **Adapted Material** (3.3.1) | The **Dubai Open Data Licence**. Adapted Material is to be made available under the same licence, and you may not add other or different terms (3.1.1, 3.3.1). |
| A stand-alone work that uses the data: a study, a model, a map, an app, a chart, tables of your own figures (averages, indices, yields by area) | **Work Product** (definitions; 3.2.1) | **Your choice**, for example CC BY 4.0 for data and text or MIT for code, with credit to the source (3.2.1). |
| A mix: your own columns or figures beside rows or names from the DLD files | Both | Two parts: the DLD-derived part under the Dubai Open Data Licence, your part under your licence. Say which is which. |

So a cleaned mirror of the transactions file is not yours to put under CC0, CC BY, MIT or Apache, however much work the
cleaning took. A table of median prices by area that you calculated is.

## What the Open Data Licence asks, in short

- **Use is free, commercial use included** (2.1).
- **Credit the source**: name the originator, keep any copyright notice, and link to the original where reasonably
  practicable (3.2.1).
- **Do not suggest endorsement**: do not present your work as made by, or associated with, the publisher or the Dubai
  Government (3.2.2). Naming them as the source is fine; using their name or logo as a brand on your work is not.
- **Leave out personal and private-company data**: names of people and details that identify private companies are not
  covered (2.2.4) and must not be disclosed without consent (2.3.2). Several DLD files (brokers, offices, developers,
  management companies) hold such fields; drop them before you publish.
- **Do not misrepresent the data** (2.3.1).
- **Do not sell the original files** (3.6.1). Work Products and Adapted Material may be sold or given away (3.5.1).
- **Pass the terms on**: anyone you let use the data gets it on the same terms (3.1.1, 3.4.1).
- **No warranty** (4.1).

## On each platform

**GitHub.** Put the template below in `LICENSE.md`. GitHub will show "Other" as the licence; that is expected. If part
of the repository is your own work, say so in the same file and give that part its licence.

**Hugging Face.** In the dataset card's header:

```yaml
license: other
license_name: dubai-open-data-licence
license_link: https://data.dubai/
```

If your files are a Work Product only (your own figures, no rows of the registers), `license: cc-by-4.0` is fine; still
name the DLD as the source of the records in the card.

**Kaggle.** Choose **Other (specified in description)** and paste the licence section of the template into the
description. For a Work Product only, **CC BY 4.0** is fine, with the same note on the source.

**Zenodo.** Choose "Other (Open)" for copies and Adapted Material, and name the Dubai Open Data Licence in the
description.

## A credit line that works

> Contains data of the Dubai Land Department, published on the Dubai Data portal (https://data.dubai/) under the Dubai
> Open Data Licence. The Dubai Land Department has not reviewed or endorsed this work.

## Checklist before you publish

- [ ] Each file is marked as a copy or Adapted Material (Dubai Open Data Licence) or as your own work (your licence).
- [ ] No column with names of people, broker or office names, or other details that identify a private company.
- [ ] The credit line names the Dubai Land Department and links to the original dataset.
- [ ] Nothing suggests the publisher made, checked or endorsed the work.
- [ ] The original files are not offered for a fee.
- [ ] The card or README says from which file and which date the data comes.

## Licence of this note

This note is by Taza (https://taza.ae/) and is free to reuse under CC BY 4.0, like the rest of this guide. The
[template](templates/LICENSE-dubai-open-data.md) is free to copy without credit.
