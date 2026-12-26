# THUNDERBIRD-CUSTOMIZATION

Interface tweaks for Thunderbird, kept as a `userChrome.css` stylesheet plus the
handful of preferences it depends on.

Developed against **Thunderbird 162** on Linux.

## What it changes

**Attachments sit under the message headers, not at the bottom of the pane.**
Thunderbird puts the attachment bar below the message body, so on a long email
you scroll past everything to reach it. These rules move it to where Outlook
puts it — directly under From / To / Subject, above the body — and leave it
expanded, so the filenames are visible without a click.

**Message action buttons on the left.** Reply, Reply All, Forward, Archive,
Junk and Delete move from the far right of the header row over to the left,
beside the From line.

**Pane dividers you can actually grab.** The line between panes gets a wider
hit target and a handle that lights up under the pointer. Only the two
splitter size variables are touched — see the comment in the stylesheet for
why cancelling Thunderbird's negative margin breaks dragging entirely.

**Green New Message button, blue Inbox.** The compose button turns green so it
stands out; the Inbox folder row and the permanent Inbox tab are painted solid
blue with white lettering and an inverted unread badge.

**Toolbar buttons readable over a themed header.** With a lightweight theme
painting artwork behind the top-right buttons, Thunderbird still draws them in
near-black and they vanish. These rules put white (or black, in a light theme)
lettering on a soft contrasting plate.

## How it works

The reading pane is the `about:message` document. Its scrolling column,
`#messagepanebox`, is a flex container whose children are laid out in source
order:

| Element | What it is |
| --- | --- |
| `#singleMessage` | From / To / Subject and the action buttons |
| `#mail-notification-top` | junk, remote-content and phishing bars |
| `#calendarInvitationDisplayContainer` | invitation view, replaces the body |
| `#messagepane` | the message body |
| `#attachment-splitter` | drag handle for the attachment list |
| `#attachmentView` | the attachment bar |
| `#findToolbar` | find-in-message |

Reordering is done with CSS `order`, set explicitly on **every** child rather
than nudging one of them. The catch-all rule — `#messagepanebox > *` — is the
important part: anything not named (a calendar widget, something an add-on
injects) keeps a mid-column position instead of being thrown to the top by an
unset `order: 0`.

Two things worth knowing:

- The header block's id is **`#singleMessage`**. There is no `#messageHeader`
  in Thunderbird, despite what most snippets on the web suggest.
- `#attachment-splitter` is hidden rather than reordered. A XUL splitter
  resizes its DOM neighbours, and `order` changes only the visual order — so
  wherever it were placed it would still grab `#messagepane` and
  `#attachmentView` as its "before" and "after", and dragging it would resize
  the wrong edge. The cost is that the attachment list is no longer resizable
  by dragging.

## Installing

1. Find the profile folder: **Help → Troubleshooting Information → Profile
   Folder → Open Folder**.
2. Copy `chrome/userChrome.css` from this repo into a `chrome` folder inside
   it, creating that folder if it does not exist.
3. Set the preferences below in **Settings → General → Config Editor**.
4. Quit Thunderbird completely and start it again. `userChrome.css` is only
   read at startup, so a restart is needed after every edit to it.

## Required preferences

| Preference | Value | Why |
| --- | --- | --- |
| `toolkit.legacyUserProfileCustomizations.stylesheets` | `true` | Without this Thunderbird ignores `userChrome.css` entirely. |
| `mailnews.attachments.display.start_expanded` | `true` | Shows the attachment filenames instead of a collapsed "N attachments" strip. Set it to `false` for the collapsed strip — the position is set by the CSS and does not depend on this. |

`prefs/user.js.example` has both of those with their reasoning, plus the rest
of the preferences this setup uses — vertical three-column layout, Outlook-style
colour categories mapped onto Thunderbird tags, Times New Roman for mail in both
directions, and a few others. It is a reference to copy lines out of, not a file
to drop into a profile: mail account settings have been stripped from it, and
anything placed in a real `user.js` is re-applied at every launch and overrides
what you set in the UI.

## Caveats

These rules depend on Thunderbird's internal element ids, which do change
between major versions. If an update drops the attachments back to the bottom
of the pane, check the current ids in `mail/base/content/aboutMessage.xhtml` in
[comm-central](https://hg.mozilla.org/comm-central/) and adjust the selectors.

The MoreLayouts add-on used to offer this and stopped working at Thunderbird
115; `userChrome.css` is the remaining route.
