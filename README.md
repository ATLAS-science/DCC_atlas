# DCC Authors Atlas

**Open the atlas: https://atlas-science.github.io/DCC_atlas/**

A map of the people of **DCC, the International Workshop on Distributed Cloud Computing**: a workshop on clouds that are spread over many places, so that the computer that answers stands near to the user.

- Every circle is a person who took part in DCC.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at DCC.
Type a name or a word of a title in the search box.

## Where it was held

DCC has its own organizers. It moved from conference to conference: UCC in 2013, SIGCOMM in 2014, SIGMETRICS in 2015, 2020 and 2021, PODC in 2016, INFOCOM in 2017, DISC in 2019.

| Host | Conference | Years in this atlas |
|---|---|---|
| SIGCOMM | The ACM Conference on Data Communication | 2014 |
| SIGMETRICS | The ACM International Conference on Measurement and Modeling of Computer Systems | 2015, 2020 |
| PODC | The ACM Symposium on Principles of Distributed Computing | 2016 |
| DISC | The International Symposium on Distributed Computing | 2019 |

## Where the data come from

- The papers come from dblp (https://dblp.org/), the organizers from the proceedings and the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the programmes of 2013, 2017 and 2021, and the organizers of 2016.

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
