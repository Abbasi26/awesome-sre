# Contribution Guidelines

## Adding to this list

Please ensure your pull request adheres to the following guidelines:

- Search previous suggestions before making a new one, as yours may be a duplicate.
- Make sure the list is useful before submitting. That implies it has enough content and every item has a good succinct description.
- Make an individual pull request for each suggestion.
- Use the following format: `[List Name](link)`
- Link additions should be added to the bottom of the relevant category.
- New categories or improvements to the existing categorization are welcome.
- Check your spelling and grammar.
- Make sure your text editor is set to remove trailing whitespace.

Thank you for your contributions!

## Offline duplicate check

The pull-request check compares the README against the contribution's base. It
flags increases in repeated primary HTTP(S) links in list bullets and accepts
unchanged legacy duplicates. It does not fetch URLs or guarantee reachability,
and ignores secondary links, reference links and fenced examples. To run it
locally after fetching your base branch:

```sh
baseline="$(mktemp)"
trap 'rm -f "$baseline"' EXIT
git show origin/master:README.md > "$baseline"
python3 scripts/list_lint.py "$baseline" README.md
```
