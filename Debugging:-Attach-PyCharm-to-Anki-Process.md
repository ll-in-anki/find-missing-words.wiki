**Disclaimer: Linux-only**
  - As far as we can tell; Windows PyCharm does not pick up on Anki as a valid process that it can attach to.

## Steps

1. Open PyCharm's terminal
1. run `anki`
1. Once anki is open, in Pycharm, go to Run -> Attach to Process... -> <anki process>
1. Set breakpoints in addon code
1. Inspect state on breaks
1. Repeat