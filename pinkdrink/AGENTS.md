# Pinkdrink: instructions for agents

You're here because someone told you to follow this styleguide. This file is the whole rulebook. Read it before you write any UI, then build from the files next to it.

| File | Use it for |
| --- | --- |
| `tokens.css` | Exact values. Copy it, don't retype it |
| `components.css` | The parts, and the reference for how each one is built |
| `tailwind.css` | The tokens and parts for Tailwind CSS v4 |
| `index.html` | Seeing the parts used together. Its layout and drink-stand content are only a demo |
| `art/` | Drawings that show the style, and the pearl strip for `.sediment` |

If you only have the web, the same files are at `https://b-ggs.github.io/styleguides/pinkdrink/`, for example `https://b-ggs.github.io/styleguides/pinkdrink/tokens.css`.

## What following it means

- The user's request comes first, then what the project needs to work, then this guide.
- This guide decides how things look and how the interface reads. It doesn't decide features, page structure or framework.
- Restyle only what you were asked to work on.
- Keep the project's own component names, libraries and file layout. Change what they look like.
- **Don't carry the demo over.** No drinks, pearls or kitchens in the copy, and don't use `art/mark.svg` as another product's logo. Take names, drawings and examples from the product you're building.
- Don't name this guide in the product, its code or its commits.

## Set up

Do nothing here if the project already has these tokens.

1. **Copy the files you need** into the project's styles folder. Don't link to this folder. If you use `.sediment`, copy `art/pearls.svg` too and keep it at `art/pearls.svg` beside the CSS.
2. **Load the fonts,** Bricolage Grotesque and DM Sans. With a bundler, install `@fontsource-variable/bricolage-grotesque` and `@fontsource-variable/dm-sans`, then import `opsz.css` from each. The default import drops the optical sizes. Without one, use the Google Fonts link in the `<head>` of `index.html`.
3. **Connect the styles:**

| Project | Do this |
| --- | --- |
| Plain CSS | Link `tokens.css`, then `components.css` |
| Tailwind CSS v4 | `@import 'tailwindcss';` then `@import './tailwind.css';`. Copy all three CSS files. You get the utilities and every class in `components.css`, and utilities win |
| Existing component library | Copy `tokens.css` and point the library's theme variables at the roles. Take the styling from `components.css` |
| No CSS (native, canvas, email, images) | Copy the hex values from `tokens.css`, under the same role names |

Dark and light both have to work. They follow the system. To force one, set `data-theme="dark"` or `data-theme="light"` on `<html>`.

## Pick a volume first

Every screen is calm or loud. Decide before you lay it out. **If you aren't sure, it's calm.**

| | Calm | Loud |
| --- | --- | --- |
| For | Working screens: lists, forms, settings, dashboards, docs | Landing pages, games, share images, the moment something is finished |
| Background | `--background`, optionally with `.pearls` | One pastel, edge to edge: `.loud` with `--fill` |
| Edges | `--border-control` hairline on inputs and secondary buttons, none on cards | 3 px ink outline |
| Depth | Soft shadow, `--shadow-md` on cards | Hard 4 px ink shadow, no blur |
| Theme | Follows light and dark | The same in both |

A page can stack bands of different volumes, such as a loud header above calm content. Don't mix them inside one band.

**Stickers on calm screens:** one at most, as `.btn-sticker`, on the action the screen exists for. If no action stands out, as on a page that saves by itself, use none. It must sit on a card or a pastel, because its shadow can't be seen on the dark page background. A range slider's thumb doesn't count. A loud band can have several, but only one is a button.

## Color

- **Use roles, not palette names or hex values,** in interface code. Palette names are for drawings, avatars, categories and loud bands.
- **Text on a pastel is always `--ink`.** Never white, pink or `--foreground`.
- **Fills and text tones are different.** `--fill-positive` goes behind ink text. `--text-positive` is for colored words on a page or card.
- **Say it in words too.** Color never carries a state alone.
- Don't set text in `--border`, `--border-strong`, or the overlay and surface colors.

| Role | Color | Means |
| --- | --- | --- |
| `brand` | pink | Links. Main buttons use `--primary` |
| `selected` (fill only) | mauve | Pressed, current, done and closed |
| `positive` | green | It worked, it's connected, it's in your favor |
| `pending` | yellow | Waiting, offline, highlighted text |
| `caution` | peach | It costs you something, but nothing broke |
| `danger` | red | Errors and deleting |
| `info` | sky | Neutral news |

Close calls:

| State | Role | Why |
| --- | --- | --- |
| Sent, waiting on someone | `pending` | Nothing's wrong yet |
| Overdue, late, running low | `caution` | Red is for things that broke |
| Paid, delivered | `positive` | It ended in your favor |
| Checked off, archived | `selected` | It's only finished |
| Never connected | None, plain `.status` | Nothing is being waited for |
| Lost connection, retrying | `pending` | It should come back |
| Couldn't connect | `danger` | It broke |

If a color would mean nothing, leave it out. For avatars and categories, use pink, mauve, green, yellow, peach and sky.

## Type

Bricolage Grotesque (`--font-display`) is for headings, buttons, badges and numbers. DM Sans (`--font-sans`) is for everything else.

| Style | Font | Weight | Size | Tracking |
| --- | --- | --- | --- | --- |
| Loud title, `.title-loud` | Display | 800 | 52 to 112 px | −0.05em |
| Page title, `.title-page` | Display | 800 | 32 to 48 px | −0.045em |
| Card title, `.title-card` | Display | 700 | 20 px | −0.025em |
| Number, `.num` | Display | 700, tabular | 16 px in a row, 40 px as the headline | −0.02em |
| Intro under a loud title | Sans | 400 | 18 to 20 px | 0 |
| Button | Display | 600, or 800 on a sticker | 14 to 18 px | −0.01em |
| Body | Sans | 400 | 16 px, line height 1.5 | 0 |
| Small | Sans | 400 | 14 px | 0 |

Use sentence case everywhere. No all-caps labels, and no small label above a heading. A headline number's label goes under it.

## Layout

- **Space:** 4, 8, 12, 16, 20, 24 or 32 px. Use 8 inside a control, 12 between items in a row, 20 for card padding and between cards. On landing pages, leave 56 to 72 px between sections.
- **Width:** about 42rem for a working screen, 66rem for a wide page or landing page. Text stops at about 60 characters. Keep at least 16 px at the screen edge.
- **Phones first.** One column at 375 px, with no sideways scrolling.
- **Cards group things that belong together.** Don't put a card inside a card or a card around every item. Lists are `.rows` in one card.
- **Corners:** 24 px on cards, 16 px on buttons and inputs, 12 px on small controls, full on badges and avatars.
- **Targets:** 48 px tall, or 40 px for small controls.

## Parts

Classes are in `components.css`. In a component library, copy the look.

| Need | Use |
| --- | --- |
| Main, other, minor action | `.btn`, `.btn-secondary`, `.btn-quiet`; add `.btn-sm` for small |
| Delete | `.btn-danger` where it's confirmed. In a list, a quiet `.btn-icon` in each row that opens the confirmation |
| Icon-only button | `.btn .btn-quiet .btn-icon` with an `aria-label` |
| The one big action | `.btn-sticker` |
| Group, list | `.card`, `.rows`. Use a table only when people compare columns |
| Moving between pages | `.nav` with `aria-current="page"`. It can sit in a loud band |
| Asking first, short tasks | `.dialog` on a `<dialog>`, with `.actions`. Cancel comes first and gets the focus |
| State of a thing | `.badge` with `--fill` |
| Live state, like a connection | `.status` with `--tone`; add `data-busy` while it's changing |
| Form | `.field`, `.input`, `.hint`, `.error`, `.range`; a `<select class="input">` goes inside `.select` |
| On or off, pick some, pick one | `.switch`, `.check`, inside a `<label class="option">` |
| Two to five choices or views | `.segments` with `aria-pressed` |
| Message in the page, message that passes | `.callout`, `.toast` |
| Nothing here yet | `.empty` |
| A number that matters | `.num` |

`--fill` colors one element and isn't inherited. Set it on the element itself: `<span class="badge" style="--fill: var(--fill-positive)">Paid</span>`.

### When there isn't a part for it

Build it from roles, in this order: find the nearest part above, reuse its corners, border and shadow, then check the result in both themes. Common ones:

| Part | Build it like this |
| --- | --- |
| Menu | `--card`, `--radius-md`, `--shadow-lg`. The item under the pointer gets `--muted` |
| Table | In a card, hairline between rows, no vertical lines or stripes. Headers in small `--muted-foreground`. Numbers right-aligned in `.num` |
| Any other control | `--card` with a `--border-control` edge, so it has enough contrast. 50% opacity when disabled |
| Tooltip | `--foreground` background, `--background` text, `--radius-sm` |
| Loading | `--muted` blocks shaped like the content, pulsing. Use `.status` if it has a name |
| Chart | Palette fills with labels beside them, `--border` gridlines. Use state colors only for states |
| Icons | One line set with round caps, such as Lucide, in the text color. Not emoji |

## Motifs

They're seasoning. A calm screen can have none.

- `.pearls`: dots behind pages, empty stages and drop areas. Not inside cards.
- `.sediment`: big pearls along the bottom of a loud band. Once per page. It reads as pebbles or balls elsewhere, so use it only if that suits the product.
- `.sticker`: ink outline and hard shadow. It can tilt up to 4° if it isn't a control.
- `.swoosh`: one stroke under one word of a title. Once per page.
- `.squiggle`: divides unlike things. Rows in a list get a hairline.

**Drawings** show one small object from the product, not a scene. One ink stroke weight, round caps and joins, flat accent fills, and an offset ink copy down and to the right for shade. No gradients. Put them on a pastel, because the outlines vanish on dark surfaces. If you can't draw it well, leave it out.

## Motion

80 ms for a sticker press, 150 ms for hover, and 350 ms with `--ease-pop` for things that appear. Confetti only for finishing something, once. With reduced motion on, nothing moves.

## Words

Plain, short, slightly dry.

| Write | Not |
| --- | --- |
| No invoices yet | Oops, it's quiet in here! |
| Send invoice | Submit, or Let's go! |
| Not sent. Check the connection and try again. | Something went wrong |
| Scan receipt | ✨ AI-powered receipt magic |

Buttons are verbs that say what happens. Errors say what happened and what to do. Use one exclamation mark per screen at most, and only to celebrate. Emoji go in avatars and categories, never in sentences.

## Never

- White or pink text on a pastel
- Gradients, glass, glows or blurred color blobs
- Hard shadows on ordinary cards, or soft shadows on stickers
- Pure black, pure gray or a Tailwind default color
- Square corners
- A second sticker on a calm screen

## Before you say it's done

Look at the result if you can run it. If you can't, say so.

1. Search what you wrote for raw colors. There should be none, apart from drawings. Leave out the CSS files you copied:
   `grep -rnE '#[0-9a-fA-F]{3,8}\b|rgba?\(|(bg|text|border)-(gray|slate|zinc|neutral|white|black)' <files>`
2. Open it in dark and in light, at 375 px and at desktop width. Nothing scrolls sideways.
3. Count the stickers on each calm screen: one or none, on a card or a pastel.
4. Check that all text on a pastel is ink.
5. Tab through it. Every control shows the focus ring.
6. Check the empty, loading and error states you added.
7. Read the copy again for anything left over from the demo.

If you had to break a rule, tell the user which one and why.

## Changing this guide

Only when asked to. The two light blocks in `tokens.css` must match. New rules go in this file, and `index.html` should show any new part.
