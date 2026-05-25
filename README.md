![Lip Reading on GRID](assets/poster.png)

# Lip Reading on GRID

Reading whole sentences from silent video. Deep Learning course project by **Ahmed Can**, Bahçeşehir University (BAU).

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AhmedDatori/lipreading-grid/blob/main/lipreading_grid.ipynb)

## What it does

The input is a 3-second video of a person speaking, with no audio. The output is the sentence they said, for example `bin blue at f two now`.

I compare three models. They share the same sequence model and loss, and only differ in what they see:

| Model | Input | Encoder | Parameters |
|---|---|---|---|
| Image | 100×50 grayscale mouth crops | 3D CNN | 2.75M |
| Geometry | 40 lip landmarks as a graph | ST-GCN | 2.43M |
| Fusion | both | both, concatenated per frame | 3.59M |

Each encoder gives one 256-d vector per frame. A 2-layer BiGRU reads the 75 frames, and a linear layer predicts one of 28 symbols per frame (blank, space, a–z). Training uses CTC loss, so no frame-level labels are needed.

## Results

Test split of 787 videos from speakers s1–s8, greedy decoding, no language model.

| Model | WER % | CER % |
|---|---|---|
| **Image** | **3.54** | **1.51** |
| Geometry | 10.82 | 4.61 |
| Fusion | 5.78 | 2.32 |

What I learned:

- **The mouth image is the strongest input.** The image model has the lowest error, 3.5% WER.
- **Landmarks alone work, but lose detail.** The geometry model is 3× worse, mostly on the letter (66% correct vs 91%). Many letters look almost the same on the lips (the most common fusion mistakes are `a`↔`n`, `c`↔`d` and `p`→`b`), and 40 points show even less than the image.
- **Fusion did not beat the image model.** It learned to lean on the landmarks: without them its WER goes to 97%, without the image only to 56%. A better fusion would probably need something like randomly dropping one input during training.

### Training

All three models train for 60 epochs on one NVIDIA L4 GPU: 18 min (image), 8 min (geometry), 22 min (fusion).

![Validation WER](figures/val_wer.png)

### Accuracy per word

Every GRID sentence has the same 6 words: command, color, preposition, letter, digit, adverb. The letter is the hardest one.

![Accuracy per word](figures/slot_accuracy.png)

### Damaged inputs

WER % when one input is damaged at test time:

| Model | clean | low res | noise | right half covered | landmark noise | no image | no landmarks |
|---|---|---|---|---|---|---|---|
| Image | 3.5 | 4.0 | 80.2 | 81.6 | 3.5 | – | – |
| Geometry | 10.8 | 10.8 | 10.8 | 10.8 | 94.1 | – | – |
| Fusion | 5.8 | 6.6 | 38.7 | 47.4 | 76.8 | 55.8 | 97.4 |

Low resolution barely matters, but pixel noise and covering half the mouth break the image model. Fusion is more robust to image damage than the image model, because it can fall back on the landmarks.

## How a clip is processed

1. MediaPipe Face Landmarker finds the face in every frame. 40 of its 478 points are on the lips.
2. **Image stream:** a box around the mouth is cut out and resized to 100×50 grayscale.
3. **Geometry stream:** the 40 lip points become a graph with 60 edges (outer ring, inner ring, and links between them). The points are centered and scaled by mouth width, and the velocity between frames is added.

![Two streams](figures/two_streams.png)

## Run it

Open `lipreading_grid.ipynb` in Google Colab, choose a GPU runtime (L4 or A100) and run all cells. The notebook downloads GRID, preprocesses it (about 30 minutes on 12 CPU cores), trains the three models (about 50 minutes on an L4) and evaluates them. The saved notebook already contains every output.

## Files

```
lipreading_grid.ipynb   the full project, with outputs
requirements.txt        packages
assets/poster.png       poster
figures/                plots made by the notebook
results/                test results, training history, predictions for every test clip
```

## Data

[GRID audiovisual corpus](https://spandh.dcs.shef.ac.uk/gridcorpus/), Cooke, Barker, Cunningham and Shao (2006), CC BY 4.0.
