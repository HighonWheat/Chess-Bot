# Chess-Bot training sample

These 24 games let you try the PGN trainer on a fresh clone. Each file contains
12 different games. The featured player won three and lost three as White,
and won three and lost three as Black. The sample is for testing the trainer,
not for measuring playing strength.

## Run the trainer

From the project root, run the following commands in your Python environment.

    python -m pip install chess
    python train.py

Training updates the local weights.json. Running the command again applies
the same games again. Use a fresh copy to reproduce a single training run.

## Game sources

The games were sampled from the first 500 records in each of the project's
local Carlsen.pgn and Nakamura.pgn collections. The corresponding player
archives are listed on [PGN Mentor](https://www.pgnmentor.com/files.html).
Only the main moves and game details are included. Draws, unfinished games
and duplicate move sequences were excluded.

To use the larger collections, place both files directly in data/ as
Carlsen.pgn and Nakamura.pgn. The trainer then reads up to 500 records per
file instead of using data/sample/. The full files are ignored by Git.
