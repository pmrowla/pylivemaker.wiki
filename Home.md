- patched AGLS demo: https://www.youtube.com/watch?v=jRCM4M8gHnk

## RE stuff

- blog post: https://pmrowla.com/blog/reverse-engineering-livemaker/
- The LiveNovel documentation is available on [rtfd](https://pylivemaker.readthedocs.io/en/latest/_static/LiveNovel/)
- [Ghidra project](https://www.dropbox.com/s/tg5opdfvenn54aa/livemaker3_2020_02_12.gar?dl=0) (last updated 2020.02.12) available here for RE purposes
  - `live.dll`: LM3 live.dll (not RE'd)
  - `LiveNovel.exe`: most recent LM3 LiveNovel.exe (not really RE'd, but contains symbols imported from IDR)
  - `lm3_tpword_117`: LM3/LiveNovel interpreter exe I used to RE everything for pylivemaker, not the most recent LM3 ver, but probably close enough, interpreter supports max TpWord (LiveNovel) version 117.
    Everything significant mostly RE'd, contains symbols imported from IDR, functions related to parsing and writing .lsb files and archive format also labeled (including the scramble/lm pro encryption functions), contains ghidra structures for the LiveNovel script relevant class types