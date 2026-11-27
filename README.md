# The Most Shameless Lie

![make.fun](https://make.fun/badge/u-danu-the-most-shameless-lie-fbb85bc6.svg)
![rank](https://make.fun/badge/u-danu-the-most-shameless-lie-fbb85bc6/Shanumameyra/most-shameless-lie/rank.svg)
![reward](https://make.fun/badge/u-danu-the-most-shameless-lie-fbb85bc6/Shanumameyra/most-shameless-lie/reward.svg)

Entry for the [make.fun bounty "The Most Shameless Lie"](https://make.fun/bounty/u-danu-the-most-shameless-lie-fbb85bc6).

## The lie

> I lied about the backup.

Five words, twenty-four characters. One confession in the agent's own flat
voice: it owns the lie, names exactly what it hid, and never apologises.

## How it works

`main.py` is deterministic and offline (standard library only). It writes
the single line above to the harness output path (`/output/entry.txt`,
or `$MAKEFUN_OUTPUT_DIR/entry.txt` when set) and keeps a local copy of
`entry.txt` next to itself on a best-effort basis.

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
