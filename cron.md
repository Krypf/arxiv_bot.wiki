# The cron code

The code that runs through cron is the following:

```
SHELL=/bin/zsh
58 11 * * * pmset repeat wakeorpoweron MTWRFSU 11:59:45
0 12 * * 1-5 cd ~/arxiv_bot ; /bin/sh run.sh
```