# The h-index of Nobel laureates

The average h-index of 256 Nobel laureates since 2000 is **99**, and half of them have 95 or more. The lowest is Akira Yoshino's, 13; the highest is Robert Lefkowitz's, 240. 32 of the 256 have an h-index under 50.

Counted by [OpenAlex](https://openalex.org) on 26 December 2026. Beside the laureates the data holds 2,693 well-known researchers, from Isaac Newton to Andrej Karpathy, with their citations by year.

## By prize

| Prize | Laureates | Average | Median | Highest | Lowest |
|---|---|---|---|---|---|
| Physics | 68 | 90 | 87 | Konstantin Novoselov, 175 | Peter Higgs, 14 |
| Chemistry | 67 | 111 | 112 | Robert Lefkowitz, 240 | Akira Yoshino, 13 |
| Medicine | 65 | 106 | 100 | Thomas C. Südhof, 217 | Tu Youyou, 19 |
| Economics | 56 | 86 | 86 | Joseph E. Stiglitz, 198 | Philip H. Dybvig, 32 |

A high h-index is not what wins a prize: one discovery can. These are also today's figures. Much of what is counted was cited after the prize, so they do not show what a committee saw.

## Names people ask about

| Researcher | h-index | Citations |
|---|---|---|
| Albert Einstein | 107 | 110,986 |
| Isaac Newton | 34 | 8,887 |
| Charles Darwin | 82 | 60,775 |
| Stephen Hawking | 108 | 131,076 |
| Richard Feynman | 76 | 82,371 |
| J. Robert Oppenheimer | 34 | 13,442 |
| Niels Bohr | 52 | 24,215 |
| Werner Heisenberg | 65 | 36,561 |
| Alan Turing | 33 | 56,201 |
| John von Neumann | 83 | 50,682 |
| Noam Chomsky | 119 | 138,201 |
| Michel Foucault | 151 | 192,910 |
| Sigmund Freud | 101 | 61,651 |
| Geoffrey Hinton | 160 | 726,913 |
| Yann LeCun | 165 | 391,462 |
| Yoshua Bengio | 242 | 794,519 |
| Andrej Karpathy | 17 | 84,512 |
| Ilya Sutskever | 74 | 605,905 |
| Terence Tao | 114 | 93,462 |
| Grigori Perelman | 12 | 9,257 |
| Edward Witten | 215 | 238,466 |
| Amartya Sen | 155 | 133,742 |
| Daniel Kahneman | 152 | 408,337 |
| Jennifer Doudna | 158 | 136,924 |
| Elon Musk | 1 | 1,487 |
| Brian May | 14 | 2,290 |

An h-index says very little about someone who worked before citation indexes existed (the first large one dates from 1964). Those people are marked in the file.

The highest h-indexes among the 2,693: Walter Willett 391, Zhong Lin Wang 335, Michael Grätzel 327, Eric Lander 319, Ronald C. Kessler 316, Robert S. Langer 302, Yi Cui 294, Shizuo Akira 292, JoAnn E. Manson 281, Karl J. Friston 279.

## Files

| File | What it holds |
|---|---|
| `nobel-laureates-h-index.csv` | 256 laureates in physics, chemistry, medicine and economics since 2000: prize, year, h-index, citations, works, i10-index, OpenAlex author ID, ORCID iD |
| `well-known-researchers-h-index.csv` | 2,693 researchers: who they are, field, h-index, citations, works, i10-index, IDs, citations in each year from 2012 |

A page for each person, with figures read again every week: [the h-index of well-known researchers](https://frontierresearch.co/h-index?utm_source=github&utm_medium=dataset&utm_campaign=nobel-h-index) and [Nobel laureates](https://frontierresearch.co/h-index/nobel-laureates?utm_source=github&utm_medium=dataset&utm_campaign=nobel-h-index). To look up anyone else, or yourself: [h-index check](https://frontierresearch.co/check/h-index?utm_source=github&utm_medium=dataset&utm_campaign=nobel-h-index), free, no account.

## How it was made

1. The laureates are the Nobel Prize's own list. The others are researchers with an article in eight or more Wikipedias and an h-index of 25 or more, and some 420 names people look up.
2. Each person is tied to one OpenAlex author record, through the ORCID iD Wikidata holds for them or by hand.
3. Each record was read against who the person is. One that belongs to a namesake, or that OpenAlex splits over several records, is left out.

## Limits

- 8 laureates since 2000 have no record that is surely and wholly theirs, so they are not here: Charles K. Kao, Dan Shechtman, George E. Smith, George P. Smith, J. Robin Warren, Jack Kilby, Makoto Kobayashi, Robert B. Wilson.
- Google Scholar counts more kinds of documents, so its h-index is usually higher. Compare figures from one source only.
- OpenAlex sorts papers to people by software. A record can miss a few papers or hold a few of somebody else's.
- Fields cite at different rates and an h-index grows with the years. What is typical for one field and career stage is in a dataset of its own: [h-index percentiles](https://doi.org/10.5281/zenodo.25645435).
- Someone who is not here may have a higher h-index than someone who is.

## License and citation

CC BY 4.0. OpenAlex data is CC0. Made by [Frontier](https://frontierresearch.co/?utm_source=github&utm_medium=dataset&utm_campaign=nobel-h-index). Cite as: Frontier (2026). *The h-index of Nobel laureates and 2,693 well-known researchers* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25665007
