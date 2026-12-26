# Hangman

**Guess the word before the drawing is finished.** The classic game, in Python and Tkinter.

![Python 3](https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/UI-Tkinter-2ea44f)

<img src="docs/screenshot.png" width="230" alt="A game in progress: two letters found, a partly drawn figure and the guessed letters">

```bash
git clone https://github.com/Baraa-Rj/Hangman-Game
cd Hangman-Game
python3 main.py
```

Type a letter and press **Guess**. Six wrong letters end the game. Letters you have already tried do not count twice.

To add your own words, extend `word_list` at the top of [`main.py`](main.py).

There is nothing to install apart from Python. On Ubuntu and Debian, Tkinter is a separate package: `sudo apt install python3-tk`.
