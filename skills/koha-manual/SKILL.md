---
name: koha-manual
description: Write or update Koha Manual documentation (reStructuredText in the koha-manual repository) from a Koha bug, branch or commit range. Use when asked to document a Koha bug, feature, system preference, permission or command line script, when a bug is at "Needs documenting", or when editing any .rst file in koha-manual. Commits, opens a draft merge request from the user's fork and links it from the bug.
argument-hint: "[bug number | branch | commit range]"
---

# Writing Koha Manual submissions

Document this change: $ARGUMENTS

If nothing is given above, work out the bug from the current Koha branch and
its commit subjects ("Bug NNNNN: ..."), and state which bug you chose.

Two repositories are involved:

- **Koha**: the source of truth for what the software does. Read only here.
- **koha-manual**: where you write. Use `$KOHA_MANUAL_DIR` if set, then look for
  a sibling directory called `koha-manual`. If neither exists, ask.

## Hard limits

1. **Draft only.** Commit, push to the user's fork and open the merge request
   as a **Draft**. Never mark it ready, approve or merge it, and never push to
   the community repository's branches. Community policy requires a human author
   who has personally reviewed every commit: the draft is where that happens.
2. **Never document from the commit message alone.** Commit messages and test
   plans describe intent and are often out of date by the last follow-up.
   Confirm every statement against the final code.
3. **Never guess.** If the code does not settle a point, leave it out of the
   manual and list it under "Questions" in the report.
4. **Never invent a label, image alias, button name or menu path.** Find it with
   `git grep`, or create it properly.
5. **Stop if the bug is security-restricted** or not public. Say so and wait.

## Workflow

### 1. Establish what changed

- Read the whole patch series, follow-ups included:
  `git log --reverse --grep='^Bug NNNNN:' -p`, or the given range.
- Read the bug's description, comments, test plan and release notes field with
  whatever Bugzilla tool is available. If there is none, ask for the text.
- Read the final state of the changed files, not only the diff.

Take each fact from the place that defines it:

| Fact                                          | Source in Koha                                                     |
| --------------------------------------------- | ------------------------------------------------------------------ |
| System preference wording, values, order      | `koha-tmpl/intranet-tmpl/prog/en/modules/admin/preferences/*.pref` |
| System preference default (new installations) | `installer/data/mysql/mandatory/sysprefs.sql`                      |
| Permission code                               | `installer/data/mysql/mandatory/userpermissions.sql`               |
| Permission wording                            | `koha-tmpl/intranet-tmpl/prog/en/includes/permissions.inc`         |
| Staff interface labels, buttons, hints        | `koha-tmpl/intranet-tmpl/prog/en/`                                 |
| OPAC labels, buttons, hints                   | `koha-tmpl/opac-tmpl/bootstrap/en/`                                |
| Script options                                | the script's POD and `GetOptions` call in `misc/`                  |
| Behavior on upgrade                           | `installer/data/mysql/atomicupdate/` and `db_revs/`                |
| Notices, authorized values, other defaults    | `installer/data/mysql/en/`                                         |
| Version                                       | `$VERSION` in `Koha.pm` (see "Version notes")                      |

If a new installation and an upgrade end up with different defaults, say so in
the manual.

### 2. Decide whether it belongs in the manual

- The manual explains how the software works and how to use its settings.
- The wiki is for specific use cases, integrations, best practice and shared
  code, such as notice templates, macros and SQL reports.
- Internal changes with no visible effect need no manual change. Do not write
  filler. Say that no change is needed and draft a short Bugzilla comment
  explaining why.
- If the bug is not yet pushed to main, warn that the text may need to change.

### 3. Find where it goes

Search before writing: `git grep -n -i 'TERM' -- source/`. Search for the feature
name, the system preference, the button label and the old wording. Update
existing text rather than adding a second description, and fix **every** place
the change makes wrong.

- Module chapters: `source/acquisitions.rst`, `administration.rst`,
  `cataloging.rst`, `circulation.rst`, `ILL_requests.rst`, `opac.rst`,
  `patrons.rst`, `reports.rst`, `serials.rst`, `tools.rst` and so on.
- Permissions: the permissions section of `source/patrons.rst`.
- Command line scripts: `source/cron_jobs.rst`.
- APIs and protocols: `source/apis_protocols.rst`, `webservices.rst`.
- New features list: `source/whatsnew.rst`.
- Images: files in `source/images/<module>/`, aliases in `source/images.rst`.
- System preferences: one file per tab. Most match the `.pref` name
  (`patrons.pref` is `patronspreferences.rst`). The exceptions:

| `.pref` file              | Manual file in `source/`         |
| ------------------------- | -------------------------------- |
| `accounting.pref`         | `accountspreferences.rst`        |
| `admin.pref`              | `administrationpreferences.rst`  |
| `cataloguing.pref`        | `catalogingpreferences.rst`      |
| `enhanced_content.pref`   | `enhancedcontentpreferences.rst` |
| `i18n_l10n.pref`          | `i18npreferences.rst`            |
| `interlibrary_loans.pref` | `illpreferences.rst`             |
| `local_use.pref`          | `localusepreferences.rst`        |
| `staff_interface.pref`    | `staffclientpreferences.rst`     |
| `web_services.pref`       | `webservicespreferences.rst`     |

Do not use `source/cdg/`: it is an unfinished draft of the style guide.

### 4. Write

Start from an up-to-date main branch, on a new branch such as
`bz12345-short-title`. If the working tree has unrelated changes, stop and ask.
Read the surrounding section first. Follow the rules below, and keep the diff to
what the bug needs. Do not reformat or restyle untouched text.

If the clone's checked-out branch is busy with other work, use a temporary
`git worktree` from `upstream/main` rather than switching it.

If the text links to a label that another unmerged manual branch adds, branch
from that branch instead, and say so in the merge request description.

### 5. Check

Read the manual's `CLAUDE.md` first: with `--add-dir` it may not be loaded for
you. Run these in koha-manual, inside its virtual environment
(`source env/bin/activate`, or `.venv` on some machines):

1. `make html`: fix every warning or error your changes introduced. Look for
   undefined labels, duplicate labels, undefined substitutions, unreadable
   images and short title underlines. Ignore those that were already there.
2. `make spelling`: fix real errors in your text. Add a correctly spelled whole
   word to `source/koha_spelling_wordlist.txt`. Do not add abbreviations, URLs
   or word fragments.
3. `git diff`: reread every added sentence against the code.

Without a Typesense server, the README says to comment out the Typesense lines
in `source/conf.py` to build locally. **Restore that file afterwards** and
confirm that `git status` does not list it.

If a check cannot run, report that. Never imply that it passed.

### 6. Commit, push and open a draft merge request

Only when the checks have run and your own changes are clean.

1. Commit with the message under "Commit message", as the user (their git
   identity). One bug, one branch, one merge request.
2. Push the branch to the user's fork, never to the community repository. Find
   the fork remote with `git remote -v`.
3. Look for an existing merge request for the bug first
   (`glab mr list --repo koha-community/koha-manual --search NNNNN`) and the
   bug's "Documentation submission" field. If there is one, ask before adding
   another; a revision is a new commit on the same branch.
4. Open the draft:

   ```bash
   glab mr create --repo koha-community/koha-manual \
     --head <user>/koha-manual --source-branch <branch> --target-branch main \
     --draft --yes --title "Bug NNNNN: <summary>" --description "<text>"
   ```

   The description gives the bug URL, what changed, any merge request it depends
   on (whose commit also shows until that one is merged), and whether the bug is
   still unpushed. Do not claim that anyone has reviewed the text.

Without `glab` or a fork remote, stop after the commit and give the user the
remaining commands.

### 7. Link the bug to the merge request

Put the merge request URL in the bug's "Documentation submission" field
(`cf_manual`), so that bug and manual text link both ways. `git bz edit` has no
option for it, so reuse the authenticated client from the `koha-bz` skill, run
from inside a git repository:

```perl
use lib '<perl-git-bz checkout>/lib';
use GitBz::Commands;
GitBz::Commands->new->{client}->update_bug( NNNNN, cf_manual => '<MR URL>' );
```

If the field already holds a different URL, do not overwrite it: ask. Read the
bug back to confirm the value. Change nothing else on the bug.

### 8. Report

Finish with:

- **Merge request**: the draft's URL, and whether the bug field was set.
- **Changed**: files and sections.
- **Evidence**: each behavioral claim with the Koha `file:line` behind it.
- **Screenshots**: those you added, and those still needed, with page, state to
  show, suggested alias, path and alt text. Also list existing screenshots that
  the change has made out of date.
- **Questions**: anything that the code did not settle.
- **Checks**: result of the build and the spelling check.
- **To review**: remind the user to read the diff, then mark the draft ready.

## Language

Base style: the Google developer documentation style guide. The rules here take
priority over it.

- American English: color, authorized, catalog, canceled. This applies even if
  the conversation is in British English.
- Plain, clear and concise language, for library staff rather than developers.
  Describe what people see and do, not how the code works.
- Active voice and second person: "you can select a library".
- Present tense: "the hold is displayed", not "will be displayed".
- Full sentences, ending with a period.
- Gender-neutral pronouns (they, them, their).
- Avoid abbreviations. Explain any that you use.
- No bold for emphasis. If something needs that weight, use a heading or a note.
- Single quotes, unless the content contains an apostrophe.
- No marketing language: no "powerful", "seamless" or "easily".

### Terms

Match the wording in the Koha interface. In running text:

| Use                                   | Not                                          |
| ------------------------------------- | -------------------------------------------- |
| allowlist, denylist                   | whitelist, blacklist                         |
| authority record                      | authority                                    |
| auto-renewal                          | auto renewal, autorenewal                    |
| bibliographic record                  | biblio                                       |
| budget (a period), fund (the money)   | budget period; budget for a fund             |
| call number, card number              | callnumber, cardnumber                       |
| charge (general), fine (overdue only) | fine for every fee                           |
| check out (verb), checkout (noun)     | issue, loan                                  |
| check in (verb), check-in (noun)      | return                                       |
| dropdown                              | drop-down, drop down                         |
| for example                           | e.g.                                         |
| gender                                | sex                                          |
| hold                                  | reserve, request                             |
| item type                             | itemtype                                     |
| library                               | branch                                       |
| list                                  | shelf, virtual shelf                         |
| log in, log out (verbs), login (noun) | login as a verb, logout                      |
| notice, slip (printed)                | letter                                       |
| OPAC                                  | Opac, opac                                   |
| patron                                | user, member, borrower                       |
| restriction                           | debarment                                    |
| self-checkout, self-registration      | self checkout, self registration             |
| show / don't show                     | display / don't display (preference options) |
| staff interface                       | staff client, intranet                       |
| system preference                     | preference, syspref                          |
| vendor                                | bookseller, supplier                         |
| and                                   | & (except in proper nouns)                   |

Database names such as `borrowernumber` and `itemtype` are only for direct
references to the field. If a Koha label itself breaks this list, quote the label
exactly and mention it in the report as a possible Koha bug.

## Structure

### Headings and labels

- Sentence case, starting with an -ing verb: "Adding an authorized value", not
  "Add an authorized value" or "Creation of an authorized value". Leave existing
  headings alone unless asked.
- System preference and permission headings use the name instead.
- Every new heading gets a label directly above it, with a blank line between.
  Labels must be unique across the whole manual. Use lowercase words joined by
  hyphens, ending in `-label`.
- Never rename or remove an existing label without updating every reference.
- Underline characters by level: `=` page, `-` category, `~` subcategory, `^`
  option, `'` sub-option. Make underlines 79 characters long.

### Source formatting

- Wrap at 80 characters where possible, but **never split a `:ref:` link across
  lines**, even if the line gets too long.
- Bullets are a hyphen and **two** spaces. Align continuation lines and nested
  bullets with the text of the parent, which is three spaces in. Put a blank
  line between items.
- Use bullets when order does not matter and `#.` when it does.
- Escape underscores in names in running text: `edit\_borrowers`.
- Inline code: `:code:`. Blocks: `.. code-block:: sql` (or `text`, `perl`).
- Example URLs use :code: with `https://opac.example.org` or
  `https://staff-interface.example.org`.

### Interface elements

- Buttons: single quotes and the exact capitalization. Click the 'Submit' button.
- Paths: separate with `>`. Module sections normally open with
  `-  *Get there:* More > Administration > Libraries`.
- Links in the side menu are "links in the left hand menu", not "tabs on the
  left side".
- "Tabs" are only for views that switch within one page, such as 'Holdings'.
- Form fields: a bullet list, each item starting with the field label, a colon,
  then the explanation. Do not write "Enter the name...".

### Links

The link text must describe the target, never "click here" or a lone verb:

```rst
:ref:`create a new authorized value category <add-new-authorized-value-category-label>`
```

Link the first mention of a system preference, permission or related feature in
each section.

## Templates

### System preference

Keep the order used in Koha for values. Use `[None selected]` for an empty list
default and `[Empty]` for an empty text default. Place the entry where it
appears in the interface or, if the file is alphabetical, in that order.

```rst
.. _examplepreference-label:

ExamplePreference
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. Admonition:: Version

   This system preference was first introduced in version 27.05 of Koha.

Asks: \_\_\_ the rest of the sentence shown in Koha.

Values:

-  Don't allow

-  Allow

Default: Don't allow

Description:

-  This system preference controls whether you can do something.
```

### Permission note

Add this wherever a function needs a permission:

```rst
.. Note::

   Only staff with the
   :ref:`edit\_borrowers permission <permission-edit-borrowers-label>`
   (or the :ref:`superlibrarian permission <permission-superlibrarian-label>`)
   will be able to add patrons.
```

### Permission entry

Parent permissions use `^` and child permissions use `'`:

```rst
.. _permission-example-action-label:

Example action (example\_action)
'''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''''

Allows staff to do the thing described here.
```

### Command line script

Copy the usage text from the script's POD, not from memory:

```rst
.. _cron-example-label:

Example script
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Script path: :code:`misc/cronjobs/example.pl`

Does: says what the script does in one sentence.

Frequency suggestion: nightly
```

### Notes

| Directive                 | Use for                                               |
| ------------------------- | ----------------------------------------------------- |
| `.. Note::`               | complementary information                             |
| `.. Tip::`                | useful extras                                         |
| `.. Warning::`            | important information that readers must not miss      |
| `.. Danger::`             | real danger only, such as exposing a password         |
| `.. Attention::`          | a feature moved or removed in 23.11 or later          |
| `.. Admonition:: Version` | the version that introduced a feature, 23.11 or later |

Avoid `.. Important::`. A note, tip or warning is usually a better fit.

### Version notes

There is one manual for all Koha versions, so do not delete instructions that
still apply to older supported versions. Say which version changed the behavior.

- Use the first **main** release that has the feature, in the form `27.05`.
  Ignore backports.
- Main carries a development number between releases. `26.12.xx` becomes `27.05`
  and `27.06.xx` becomes `27.11`. For a bug that is already released, check
  `misc/release_notes/`.
- If a bug is not pushed yet, use the next release and flag it in the report.
- For a move or removal, add an Attention note at the old location and a Version
  note at the new one, each linking to the other.

### What's new page

Add a short entry to `source/whatsnew.rst` only for something that **did not
exist before**: a new module, feature, system preference or command line option.
Do not add things that merely changed.

- Put it under the right version, following the pattern already there. New system
  preferences go in the "New system preferences" subsection.
- Use a label like `whats-new-27-05-short-name-label`.
- One to three sentences, with a `:ref:` link to the full section.

### Screenshots

Take them yourself when you have a browser tool and a KTD instance
(`${KTD_INSTANCE:-kohadev}`) that runs the code you are documenting. Check that
it does before you capture anything.

- Capture only from a test instance with test data. Never capture a production
  or customer system.
- Set up the state to show with fictitious records, and say in the report what
  you added or changed in the instance.
- Look at every image before you use it. It must show what the text describes,
  with no error messages or debugging panels.
- Save as WebP. Chrome DevTools can write it directly. Otherwise convert with
  `convert file.png -strip -quality 80 file.webp`, or with Pillow.

If you cannot capture an image, or the user supplies their own, do not create
placeholders and do not reference an alias that is not in `images.rst`, because
it breaks the build. List what is needed in the report.

For every image:

- File them under the module where they were **taken**, not where they are used.
- Name the alias after the file. Do not create `|image1234|` style aliases. When
  replacing an image that has one, create a new alias and remove the old one
  after updating every use.
- Add the alias to `source/images.rst` in alphabetical order in its section:

```rst
.. |checkoutsettings| image:: images/circ/checkoutsettings.webp
   :alt: Checkout box with checkout settings section opened
```

- Prefer general, reusable shots at 100% zoom. Show the left hand menu only in
  the first screenshot of a group.
- Never include real patron data.

## Commit message

Use this form:

```text
Bug 12345: Document the ExamplePreference system preference

One or two sentences on what was added or changed in the manual.

Assisted-by: <model name and version> (Anthropic)
```

- Koha policy requires the `Assisted-by` trailer when AI substantially
  contributes to documentation. Use the model that is actually running. If it
  delegated to sub-agents, name only the orchestrating model.
- Do not add a `Co-Authored-By` trailer for Claude. The author is the human.
- For extensive AI drafting, suggest a sentence that describes the tool's role.
  The user must supply the part about how they reviewed it. Never write that
  claim for them.

## Not settled by the community

The guide marks these as undecided or unwritten. The choices here are local
defaults, so follow the surrounding chapter if it differs:

- Verb tense: present.
- Module names: capitalized as in Koha, with no bold or italics.
- Alt text: one short phrase that says what the image shows.

## Sources

If these rules conflict with the live pages, the live pages win. Report the
difference. Last checked: 2026-12-30.

- <https://wiki.koha-community.org/wiki/Documentation_-_Content_Development_Guide>
- <https://wiki.koha-community.org/wiki/Editing_the_Koha_Manual>
- <https://wiki.koha-community.org/wiki/ReStructuredText_-_Tips_and_Tricks>
- <https://wiki.koha-community.org/wiki/Terminology>
- <https://wiki.koha-community.org/wiki/Coding_Guidelines>
