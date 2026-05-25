### Test set

| model    |   WER % |   CER % |
|:---------|--------:|--------:|
| image    |    3.54 |    1.51 |
| geometry |   10.82 |    4.61 |
| fusion   |    5.78 |    2.32 |

### WER (%) with one damaged input

|          |   clean |   lowres |   noise |   occlude |   lm_noise | no_image   | no_geometry   |
|:---------|--------:|---------:|--------:|----------:|-----------:|:-----------|:--------------|
| image    |     3.5 |      4   |    80.2 |      81.6 |        3.5 | -          | -             |
| geometry |    10.8 |     10.8 |    10.8 |      10.8 |       94.1 | -          | -             |
| fusion   |     5.8 |      6.6 |    38.7 |      47.4 |       76.8 | 55.8       | 97.4          |
