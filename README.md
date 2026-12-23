# SPDT (PDD) Authors Atlas

**Open the atlas: https://atlas-science.github.io/SPDT_atlas/**

A map of the people of **SPDT (PDD), the SIGMETRICS Symposium on Parallel and Distributed Tools**: a meeting on tools for parallel programs: programs that find mistakes and lost time when many processors work together.

- Every circle is a person who took part in SPDT (PDD).
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at SPDT (PDD).
Type a name or a word of a title in the search box.

## Where it was held

SPDT (PDD) has its own organizers. It began as the Workshop on Parallel and Distributed Debugging (PDD) of 1988, 1991 and 1993. In 1996 it met with SIGMETRICS at the Federated Computing Research Conference; the other meetings were held on their own.

| Host | Conference | Years in this atlas |
|---|---|---|
| SIGMETRICS | The ACM International Conference on Measurement and Modeling of Computer Systems | 1996 |
| none | held on its own | 1988, 1991, 1993, 1998 |

## Where the data come from

- The papers and the names of the chairs come from dblp (https://dblp.org/db/conf/spdt/, https://dblp.org/db/conf/pdd/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the exact days in 1996 and 1998.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
