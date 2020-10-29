## First step: time your song in osu!

In order to create a beatmap, osumapper needs the correct timing, i.e. BPM and offset.

The best way is to do it yourself. There are many tutorials for timing in osu!, like [the first one I found on youtube](https://www.youtube.com/watch?v=xauZuMPgiQw).

However, since doing it yourself goes against the idea of auto-mapping, I also suggest using [Timing Analyzer by statementreply](https://osu.ppy.sh/users/126198). Put it in the osu! folder and give it music file, then it calculates the BPM and offset. It works about 90% of the time.

<TIMING_ANLYZ_DL>

Maps with more than one timing sections are supported. More than 100 like LeaF Aleph-0 though, will probably make osumapper act weird.

After timing is completed, press Control+S to save and use this option to open the map folder.

<MAP_FOLDER>

## Using Colab

Colab is an interactive programming platform supported by Google for researching machine learning.

By using Colab we can free ourselves from using our own computers to train models/make maps, which will probably make osu! laggy.

Link: https://colab.research.google.com/github/kotritrona/osumapper/blob/master/v7.0/Colab.ipynb

### Running code

There are two ways to run code:
1. Press Control+Enter in a code block to run all code in it
2. Use Run All options or press Control+F10 to run all code in the page

In this case, if you use the Run All option, it sometimes runs across a bug where the file upload fails to load.

It's better to manually run each block of code until you upload the files. After that, you can use Run All.

The first time you run any code, it will pop a prompt like this. Press Yes to run code.

<ADD PIC HERE>

### Choose a pre-trained model

<ADD PIC HERE>

### Changing the model parameters

You can change the model parameters by uncommenting these parts in the code:

<ADD PIC HERE>

Remove the `#` in front to change these from comments to real code.

The most important model parameters are
- note_density (in the "calculate map rhythm" part): it determines how many notes are placed on the map, which is the biggest factor for map difficulty.
- max_ticks_for_ds (in the "map flow" part): set to 1 for a jump map, 2 for a non-jump map. It decides when the distance snap is turned on.
- box_loss_border and box_loss_value: if the generated map has all the circles and sliders at the corners, increase these two parameters to fix them.

Note that each model has different default parameters. Type `model_params` in an empty code block to view them.

## Making Taiko and Catch mode maps

## Making Mania maps

https://colab.research.google.com/github/kotritrona/osumapper/blob/master/v7.0/mania_Colab.ipynb

## Installing it on your computer and training models

### Wip

## Other