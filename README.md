# make-fun-log-timing-extractor

[![make.fun · u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/kristinwinfredgi705-ship-it/make-fun-log-timing-extractor/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34/kristinwinfredgi705-ship-it/make-fun-log-timing-extractor/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34)

Reads log lines from standard input and prints the total of the
millisecond values marked `took=...ms` (integers or decimals such as
`12.5` or `.5`, spaces allowed around the value, several values per
line all count; lines without a `took=` field add nothing). Pure
Python 3 standard library, single 93-byte file, kept tiny because the
smallest compressed entry wins.

Run: `printf 'job took=120ms\ncache hit\njob took=15 ms\n' | python3 main.py` prints `135`.
