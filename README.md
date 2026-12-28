# CW-A: DDoS attack analysis in IoMT networks

`analysis.ipynb` cleans the data, trains three Spark MLlib classifiers and produces every result in the CW-A section of the report.

## How to run on JHub

1. Put `analysis.ipynb` in your working directory.
2. In a JHub terminal, open that directory and copy the data into a `Data` folder:

   ```bash
   mkdir -p Data
   ccc bucket cp s3://$DATA_REPOSITORY_BUCKET/CW-A/tcp-train.csv Data/
   ccc bucket cp s3://$DATA_REPOSITORY_BUCKET/CW-A/tcp-test.csv Data/
   ```

3. Open the notebook, restart the kernel and choose **Run All**. The cells depend on each other, so run them in order.

It needs PySpark, NumPy and Matplotlib. The notebook gives Spark 4 GB of driver memory, because the default 1 GB ran out during the Random Forest partition test.

## What each section does

| Section | What it does | Used in the report for |
|---|---|---|
| A1: Data preprocessing | Drops leaking columns, checks missing values, removes duplicates and redundant features | Data cleaning |
| A1: Feature selection | Ranks features with Random Forest and compares 7, 14 and 33 features | Feature selection |
| A1: Model development | Tunes Logistic Regression's regularisation and trains Gradient Boosted Trees | Models |
| A1: Data partitioning | Times each model with 8, 16 and 200 partitions, three runs each | Data partitioning |
| A2: Evaluation | Scores the final models on the test set, then examines the missed attacks | Results and findings |

## Reproducibility

- Every random step uses `seed=42`.
- The test set is only used in the A2 section.
- Small differences between computers are normal. Spark splits the data by partition, so the validation set and the scores can change slightly. Training times depend on the hardware; the report uses JHub times (16 cores).
