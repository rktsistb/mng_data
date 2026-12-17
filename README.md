# Mongolian dictionary data

The data of the rKTs Mongolian dictionary ([rkts.org/mng/](https://www.rkts.org/mng/)): dictionary entries (`xml/`),
definition indices (`indices/`; the search autocomplete's index is built on the server from `xml/root.xml`), the
grammar (`gramm/poppe.xml`, `gramm/img/`) and the page scans of the dictionaries (`img/`, about 4.4 GB, served under
`/mng/img/`). The dictionary's code lives in [rktsistb/rkts_code](https://github.com/rktsistb/rkts_code)
(`src/mng/`).

The server serves this repository read-only and fetches `main` every 15 minutes: a commit pushed here is live within
that time, without a redeploy. Only fast-forwards are applied; rewritten history (force push) stops the updates until
someone fixes the server's checkout.

History: the data folders of [brunogml/mongol](https://github.com/brunogml/mongol), without the code. The page
scans were added again in one go (their earlier history is not included).
