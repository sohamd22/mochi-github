# Mochi on GitHub

Mochi is a little guy I made a while ago to keep me company on my Mac. Now he's also on my GitHub profile, and he can be on yours too!

![A profile card: a name and a line about work on the left, and on the right a small round pink creature hopping, with a speech bubble that says how many commits were made today.](examples/thrilled-light.svg)

His mood depends on your commits. He naps when you're away, gets curious on a light day, and hops on days with LOTS of commits. He also has different entrances (reload to see) based on his mood!

This isn't meant to be a productivity tool/pet/thing, so there are no streaks, he only compares you with yourself, and he doesn't have any "negative" moods based on your activity.

## Put him on your profile

Your profile is the repository with the same name as your GitHub username. Add `.github/workflows/mochi.yml` to it:

```yaml
name: mochi
on:
  schedule:
    - cron: "23 */6 * * *"
  workflow_dispatch:
permissions:
  contents: write
jobs:
  mochi:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: sohamd22/mochi-github@v1
        with:
          name: Your Name
          role: what you do at where you do it
          fields: a few, things, you love
```

Run it once from the Actions tab. Then put him at the top of your README:

```html
<p>
  <picture>
    <source media="(min-width: 501px) and (prefers-color-scheme: dark)" srcset="mochi-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="mochi-dark-phone.svg">
    <source media="(max-width: 500px)" srcset="mochi-light-phone.svg">
    <img alt="Mochi, whose mood follows my commits" src="mochi-light.svg" width="830">
  </picture>
</p>
```

On a phone you get a taller version of the card, with him under your name, because the wide one gets too small to read there. Keep the `<source>` lines in this order, or people who set GitHub to dark mode will get the phone card on their computers too.

If you added him before there was a phone version, run the workflow again and then swap your snippet for this one.

He's redrawn every six hours. `github-actions[bot]` makes those commits, not you, so his mood won't recursively change :)

If you want the logo of where you work next to its name, add it to your profile repository as an SVG and add two more lines under `role`:

```yaml
          logo: logo.svg
          color: "#2a6df4"
```

The logo goes in front of whatever follows " at " in your role, on a little scrap of paper in that color.

## How he feels

- **Napping:** no commits for four days or more. He's asleep, so he skips his entrance.
- **Daydreaming:** no commits for two or three days. He drifts past and your name fades in behind him.
- **Curious:** a light day. He looks over your name with a magnifying glass.
- **Focused:** a normal day for you. He writes your name out.
- **Thrilled:** one of your biggest days. He bounces along your name.

"Normal" and "biggest" are relative to your own last year, not anyone else's: a normal day is at least your median, and a big day is in your top 10%. You can see all five in `examples/`.

## What he wears

Everything he wears is there for a reason:

- **A pencil behind his ear:** you've been busy. Either today was a focused or thrilled day, or your week was at least as busy as usual.
- **Reading glasses:** you reviewed a pull request this week.
- **A party hat:** you made a new repository this week.
- **A nightcap:** he's napping.
- **A scarf:** it's winter. If you're in the southern hemisphere, add `south: true` under `with:` in the workflow.
- **A beanie:** it's your first day back after a couple of quiet ones, in the colder months.
- **A witch hat:** it's Halloween!

## Try him out

```sh
python3 card.py --user you                    # saves mochi-light.svg, mochi-dark.svg and their phone versions
python3 card.py --user you --mood thrilled    # or napping, daydreaming, curious, focused
```

You only need Python, there is nothing to install.

Everything is in one file, `card.py`, so you can change whatever you like: his colors, what he says, what counts as a big day.

There's no server and no account either. He's just four SVG files in your own repository, animated with CSS. If someone has reduced motion turned on, he stays still.

## Credits

- [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk) for the font.

The code is MIT licensed. The font is under the SIL Open Font License; see `OFL.txt`.
