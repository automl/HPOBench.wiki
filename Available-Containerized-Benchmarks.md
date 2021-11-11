# A list of all available benchmarks

For more details, we refer to the code of each benchmark in `hpobench.benchmark.<family>`.

## benchmarks.ml

| Family | Name | Type | Note |
|--------|------|------|------|
| pybnn  | BNNOn* | raw | There are 4 benchmark in total (`ToyFunction`, `BostonHousing`, `ProteinStructure`, `YearPrediction`) |
| lr_benchmark  | LRBenchmark                      | raw            | Works on OpenML Dataset IDs |
| nn_benchmark  | NNBenchmark                      | raw            | Works on OpenML Dataset IDs |
| rf_benchmark  | RandomForestBenchmark            | raw            | Works on OpenML Dataset IDs |
| svm_benchmark | SVMBenchmark                     | raw            | Works on OpenML Dataset IDs |  
| tabular_benchmark | TabularBenchmark             | tabular        | Tabular benchmarks for the benchmarks above ('lr', 'svm', 'xgb', 'rf', 'nn') |
| histgb_benchmark(x) | HistGBBenchmark               | raw            | Works on OpenML Dataset IDs |
| xgboost_old | XGBoost*Benchmark(x)    | raw | Works with OpenML task ids. `extended` contains Additional Parameter `Booster |
| svm_benchmark_old | SupportVectorMachine(x)        | raw | Works with OpenML task ids. |

## benchmarks.rl

| Family | Name | Type | Note |
|--------|------|------|------|
| CartpoleFull                      | cartpole         | raw | Not deterministic.                    |
| CartpoleReduced                   | cartpole         | raw | Not deterministic. Uses a smaller searchspace than `full` |
| Learna(x)                            | learna_benchmark   | Not deterministic.                        |
| MetaLearna(x)                        | learna_benchmark   | Not deterministic.                        |

## benchmarks.nas

| Family | Name | Type | Note |
|--------|------|------|------|
| tabular_benchmarks | *Benchmark        | tabular(+) | There are 4 benchmarks (`SlizeLocalization`, `ProteinStructure`, `NavalPropulsion`, `ParkinsonsTelemonitoring`) |
| tabular_benchmarks | *BenchmarkOriginal | tabular(+) | Same as above, but with a higher lower fidelity of `3` |
| nasbench_101 | NASCifar10*Benchmark | tabular(+) | There are 3 benchmark in total (A, B, C) |
| nasbench_201 | *NasBench201Benchmark| tabular(+) | There are 3 benchmarks in total (Cifar10Valid, Cifar100, ImageNet) |
| nasbench_201 | *NasBench201BenchmarkOriginal | tabular(+) | Same as above, but with a higher lower fidelity of `12` |
| nasbench_1shot1 | NASBench1shot1SearchSpace*Benchmark | tabular(+) | There are 3 benchmarks in total (1,2,3) |



## benchmarks.surrogates

| Family | Name | Type | Note |
|--------|------|------|------|
| paramnet_benchmark | ParamNet*OnStepsBenchmark          | paramnet           | surrogate | Random forest surrogate. There are 6 benchmarks in total (Adult, Higgs, Letter, Mnist, Optdigits, Poker) |
| paramnet_benchmark | ParamNetReduced*OnStepsBenchmark   | paramnet           | surrogate | Same as above, but with a reduced search space |
| paramnet_benchmark | ParamNet*OnTimeBenchmark           | paramnet           | surrogate | Same as above, but with time as the fidelity |
| paramnet_benchmark | ParamNetReduced*OnTimeBenchmark    | paramnet           | surrogate | Same as above, but with a reduced search space and time as the fidelity |
| paramnet_benchmark | SurrogateSVMBenchmark              | surrogate_svm      | surrogate | Random forest surrogate of a SVM on MNIST | 

## benchmarks.od

| Family | Name | Type | Note |
|--------|------|------|------|
| od_ae(x)  | ODAutoencoder | raw | Works on 15 datasets (`annthyroid`, `arrhythmia`, `breastw`, `cardio`, `ionosphere`, `mammography`, `musk`, `optdigits`, `pendigits`, `pima`, `satellite`, `satimage-2`, `thyroid`, `vowels`, `wbc`) |
| od_kde(x) | ODKernelDensityEstimation | raw | Works on 15 datasets (see above). **No fidelities available** |
| od_ocsvm(x) | ODOneClassSupportVectorMachine | raw | Works on 15 datasets (see above). **No fidelities available** |

**Note**:
  * (x) experimental benchmarks, i.e. not yet tested or used for benchmarking
  * (+) Tabular benchmarks might take a few minutes to load.

**Note:** All containers are uploaded [here](https://gitlab.tf.uni-freiburg.de/muelleph/hpobench-registry/container_registry)