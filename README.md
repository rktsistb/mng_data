# Mongolian dictionary data

The data of the rKTs Mongolian dictionary ([rkts.org/mng/](https://www.rkts.org/mng/)): dictionary entries (`xml/`),
definition indices (`indices/`) and the grammar (`gramm/poppe.xml`, `gramm/img/`). The dictionary's code lives in
[rktsistb/rkts_code](https://github.com/rktsistb/rkts_code) (`src/mng/`).

The page scans of the dictionaries (about 4 GB) are not in this repository: they are a plain folder on the server,
served under `/mng/img/`.

The server serves this repository read-only and fetches `main` every 15 minutes: a commit pushed here is live within
that time, without a redeploy. Only fast-forwards are applied; rewritten history (force push) stops the updates until
someone fixes the server's checkout.

History: the data folders of [brunogml/mongol](https://github.com/brunogml/mongol), without the code and without
the page scans.
