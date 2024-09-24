Welcome to auroral-precipitation-ml!

We are developing a generic particle simulation using recursive ensemble learning in order to predict auroral precipitation caused by space weather.

Accuracy is computed across the `test.tsv`

Model Benchmark History:

| Model         | Description | Accuracy within 1000ms abs deviation | 
|-------------------|---------------|-------------------------|
| Physics-based  | Naomi M's physics-based model|           |
| gaussian_1  | 2 Layer FF network with gaussian output nodes |      -     |
| ff_1  | 2 Layer FF network with single output node |     -      |
| ff_2  | 6 Layer FF network with single output node, dropout, layernorm |      84.9%     |

