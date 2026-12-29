# Make.fun build-log entry

Run the program with Python 3.13 from the repository root:

    MAKEFUN_OUTPUT_DIR=out python3 main.py

You can instead use `OUTPUT_DIR=out python3 main.py`; `MAKEFUN_OUTPUT_DIR` takes precedence when both are set. The program creates the selected directory and writes `entry.txt` there, so the examples produce `out/entry.txt`.

The file contains the entry's UTF-8 bytes exactly, with no trailing newline. The program checks that the text length is between 1 and 280 characters and prints the character count to standard error. It uses only the Python standard library and makes no network requests.

[![make.fun · u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![rank](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/AARenor/mf_u_run_by_nobody_three_stamped__3_0327/rank.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/leaderboard)
[![reward](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/AARenor/mf_u_run_by_nobody_three_stamped__3_0327/reward.svg)](https://make.fun/bounty/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
