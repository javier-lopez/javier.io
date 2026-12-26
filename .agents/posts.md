# Writing a post

Read two or three recent posts in the same language before writing; `cmdfound`
and `code-freeze` (both 2026-10-27) are the reference for a tool post. What
follows is what the owner corrected while editing `android-adb-lazarus`
(2026-12-06), so it is the part the existing posts do not show by themselves.

## Shape

- Front matter: `layout: post`, a lowercase `title`, `tags`, `description`, and
  `related` when there are obvious neighbours. Then `## {{ page.title }}`, the
  date as `###### {{ page.date | date_to_string }}`, and `###` sections.
- Code goes in 4-space indented blocks, with `$ ` before shell commands.
- English is wrapped near 79 columns. Spanish is one line per paragraph.
- A post about a project is named after the project, as its repo is:
  `android-adb-lazarus`, not `adb-lazarus`. The title starts with that name.
- Sign-off: `That's it, happy hacking! &#128522;` in English,
  `Listo, happy hacking &#128523;` in Spanish.

## One post for both languages

A post in English and Spanish is ONE file, not a pair:

- It lives in `blog/en/_posts`, English first.
- The title is in one language only (English).
- Under the date, `*[Versión en español](#es), más abajo.*`.
- After the English sign-off, a `---` rule and the Spanish half under its own
  heading with the anchor: `## <título en español> {#es}`.
- Every edit the owner asks for in one half is made in the other too.

## Voice

The owner reads AI phrasing as a robot talking and finds it annoying. Say the
thing plainly, in the first person, the way he would tell it to a colleague.
What he had removed:

- Setup-and-turn pairs: «Writing the settings is the easy part. The hard part
  is…», «It is not X, it is Y».
- Aphorisms and slogans: «It keeps a live link alive and does nothing for a
  dead one», «the real enemy here», «remembers who is who», «four triggers,
  one job».
- A clause tacked on for effect: «…, and smaller», «… and nothing else».
- Triads: «One phone, one vendor, one LAN».
- Dramatic colons («the fix was me: …») and headings with a tagline after a
  colon. A heading is a plain noun: «The phone», «Security», «Limits».
- Abstract framing where a concrete noun exists: «two small halves» was
  rewritten as «an apk that… and a small script that…».
- A closing credit to Claude Code. He deleted it; do not add one unasked.

Spanish is Latin American and plain. Translate the meaning, not the English
word: `watcher` became «el script», because «el vigía» sounded odd to him.
Keep the technical terms people actually say (apk, script, keepalive).

## Reader

The blog is read by technical people. From the drafts of 2026-12-25 he cut:

- Warnings for the general public («if somebody else asked you to install
  this, don't»).
- The complaint that opens a post, down to one paragraph, with no list of other
  apps, their names or their prices.
- The line about the license and a last link to a repo already linked above.
- The «Update, <date>» paragraph on a post brought up to date: the text is
  corrected in place.
- The section of limits of a tool. What the reader must have goes under
  «Requirements»; a limit left out is not claimed as working either.

The title is the project's name and a few plain words: «android-sms-by-mail,
forward sms».

## Length

The post is not the README. He cut a list that restated the problem and had the
longest section reduced by about 40%: keep what a reader needs to understand
the idea and follow the commands, and leave tuning details (retry intervals,
every edge case) to the repo. After a cut, read the paragraph again: a sentence
that leaned on the removed text («to keep the sweep away from the
television») no longer says why.

## Before publishing

- Anything from his own machines stays out: serials, MAC and IP addresses,
  wifi names, internal package names, and what a project is used for unless he
  said it can be told.
- Every link answers: a repo that is still private returns 404.
- Preview on the dev server (`dev-server.md`). Nothing is committed until he
  has read it there.
