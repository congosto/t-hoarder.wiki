The script [`twarc2thoarder.py`](https://github.com/congosto/t-hoarder_kit/blob/master/scripts/twarc2thoarder.py) processes a twarc2 search result file, let's say `results-twarc2.jsonl`, and converts it to t-hoarder format (a tab separated file) that can be processed with the regular t-hoarder scripts. This is not the only great feature: as it flattens the file from a multinested tweets (tweet, RT, quoted) to a simple `tsv`. 

**twarc2** has a flatten feature ""Flatten" tweets, or move expansions inline with tweet objects and ensure that each line of output is a single tweet", but I prefer this one as solves (there is an [ongoing process of development and discussion about this in twarc2](https://github.com/DocNow/twarc/issues/547)):

* `twarc2thoarder.py` only provides as a result the tweets, and not the mentioned tweets, which is something I don't expect, as they provide tweets outside the time delimited search query.
* `twarc2thoarder.py` provides the full text of the tweet (not only the first part of the tweet.

Note: this issues might have been solved in `twarc2 flatten` by the time you read this. See twarc2 tutorial https://twarc-project.readthedocs.io/en/latest/twarc2_en_us/

## How to run `twarc2thoarder.py`

Python 2.7 is needed:

`python twarc2thoarder.py results-twarc2.jsonl results_in_thoarder-format.txt`