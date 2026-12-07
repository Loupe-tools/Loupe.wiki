# Probe A Title (with / punctuation)

First paragraph. Links:

- bare [b](zz-probe-b)
- anchor [b anchor](zz-probe-b#second-heading)
- dup anchor [b dup](zz-probe-b#second-heading-1)
- with md [b md](zz-probe-b.md)
- with md anchor [b md anchor](zz-probe-b.md#second-heading)
- dot slash [b dot](./zz-probe-b)
- sub [sub](zz-probe-sub)
- sub with folder [sub folder](sub/zz-probe-sub)
- case [case lower](zz-probe-case) [case exact](Zz-Probe-Case)
- home [home](Home) [home lower](home)
- wiki link [[zz-probe-b]] and [[Label|zz-probe-b]]
- same page [same](#second-in-a)
- absolute [abs](https://github.com/Loupe-tools/Loupe/wiki/zz-probe-b#second-heading)
- repo [repo](https://github.com/Loupe-tools/Loupe/blob/main/FEATURES.md#loupe--feature-reference)
- root relative [rootrel](/Loupe-tools/Loupe/blob/main/VENDORED.md)

## Second in A

<kbd>Ctrl</kbd>+<kbd>K</kbd> <sub>small</sub> <b>bold</b><br>after br. Code: `<img onerror>`.

<img src="https://raw.githubusercontent.com/Loupe-tools/Loupe/main/screenshots/help.png" alt="raw" width="120">
<img src="https://github.com/Loupe-tools/Loupe/blob/main/screenshots/help.png?raw=true" alt="blob raw" width="120">
<img src="https://github.com/Loupe-tools/Loupe/raw/main/screenshots/help.png" alt="gh raw" width="120">
![md image](https://raw.githubusercontent.com/Loupe-tools/Loupe/main/screenshots/help.png)

<details><summary>Sum</summary>

Inside details.

</details>

<table align="center"><tr><td align="center">cell<br><sub>cap</sub></td></tr></table>

| A | B |
|---|---|
| `x` | [b](zz-probe-b) |

```bash
python3 make.py
```
