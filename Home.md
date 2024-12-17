Welcome to auroral-precipitation-ml!

We are developing a generic particle simulation using recursive ensemble learning in order to predict auroral precipitation caused by space weather.

Accuracy is computed across the `test.tsv`, predictions within +-10% of the ground truth are considered correct

Model Benchmark History:

| Model         | Description | Accuracy | 
|-------------------|---------------|-------------------------|
| Physics-based  | Naomi M's physics-based model|           |
| gaussian_1  | 2 Layer FF network with gaussian output nodes |      23.46%     |
| ff_1  | 2 Layer FF network with single output node |     75.43%      |
| ff_2  | 6 Layer FF network with single output node, dropout, layernorm |      84.9%     |
| tf_1  | 4 layer transformer encoder followed by 3 layer FF network |      1.36%     |

https://docs.google.com/spreadsheets/d/1niMtHCGGtTrGJFD1Y50ufvw7mjoCEtKU82tLJ9MBimw/edit?gid=0#gid=0

