Add the following to the game's Launch Options within Steam:</br>
```bash
WINEDLLOVERRIDES="winmm,version=n,b" %command%
```