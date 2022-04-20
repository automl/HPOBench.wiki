# A list of all available benchmarks

For more details, we refer to the code of each benchmark in `hpobench.benchmark.<family>`.

## benchmarks.ml

| Family | Name | Type | Note |
|--------|------|------|------|
| [pybnn(x)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/pybnn.py)  | BNNOn* | raw | There are 4 benchmark in total (`ToyFunction`, `BostonHousing`, `ProteinStructure`, `YearPrediction`) |
| [lr_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/lr_benchmark.py)  | LRBenchmark                      | raw            | Works on OpenML Dataset IDs |
| [nn_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/nn_benchmark.py)  | NNBenchmark                      | raw            | Works on OpenML Dataset IDs |
| [rf_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/rf_benchmark.py)  | RandomForestBenchmark            | raw            | Works on OpenML Dataset IDs |
| [svm_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/svm_benchmark.py) | SVMBenchmark                     | raw            | Works on OpenML Dataset IDs |  
| [tabular_benchmark(x)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/tabular_benchmark.py) | TabularBenchmark             | tabular        | Tabular benchmarks for the benchmarks above ('lr', 'svm', 'xgb', 'rf', 'nn') |
| [histgb_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/histgb_benchmark.py) | HistGBBenchmark               | raw            | Works on OpenML Dataset IDs |
| [xgboost_old](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/xgboost_old.py) | XGBoost*Benchmark    | raw | Works with OpenML task ids. `extended` contains Additional Parameter `Booster |
| [svm_benchmark_old](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/svm_benchmark_old.py) | SupportVectorMachine        | raw | Works with OpenML task ids. |

## benchmarks.rl

| Family | Name | Type | Note |
|--------|------|------|------|
| [cartpole](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/rl/CartpoleFull.py)                      | CartpoleFull         | raw | Not deterministic.                    |
| [cartpole(x)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/rl/CartpoleReduced.py)                   | CartpoleReduced         | raw | Not deterministic. Uses a smaller searchspace than `full` |
| [learna_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/rl/Learna.py)                          | LeaRNA   | Not deterministic.                        |
| [learna_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/rl/MetaLearna.py)                        | MetaLearna   | Not deterministic.                        |

## benchmarks.nas

| Family | Name | Type | Note |
|--------|------|------|------|
| [tabular_benchmarks(+)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/tabular_benchmarks.py) | *Benchmark        | tabular | There are 4 benchmarks (`SlizeLocalization`, `ProteinStructure`, `NavalPropulsion`, `ParkinsonsTelemonitoring`) |
| [tabular_benchmarks(+,x)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/tabular_benchmarks.py) | *BenchmarkOriginal | tabular | Same as above, but with a higher lowest fidelity of `3` |
| [nasbench_101(+)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_101.py) | NASCifar10*Benchmark | tabular | There are 3 benchmark in total (A, B, C) |
| [nasbench_201(+)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_201.py) | *NasBench201Benchmark| tabular | There are 3 benchmarks in total (Cifar10Valid, Cifar100, ImageNet). Note: We assume that there are 3 seeds per configuration (777,888,999). For configurations with less seeds we re-use of the existing ones (See [#138](https://github.com/automl/HPOBench/issues/138)). |
| [nasbench_201(+,x)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_201.py) | *NasBench201BenchmarkOriginal | tabular | Same as above, but with a higher lowest fidelity of `12` |
| [nasbench_1shot1(+)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_1shot1.py) | NASBench1shot1SearchSpace*Benchmark | tabular | There are 3 benchmarks in total (1,2,3) |



## benchmarks.surrogates

| Family | Name | Type | Note |
|--------|------|------|------|
| [paramnet_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/surrogates/paramnet_benchmark.py) | ParamNet*OnStepsBenchmark          | paramnet           | surrogate | Random forest surrogate. There are 6 benchmarks in total (Adult, Higgs, Letter, Mnist, Optdigits, Poker) |
| [paramnet_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/surrogates/paramnet_benchmark.py) | ParamNetReduced*OnStepsBenchmark   | paramnet           | surrogate | Same as above, but with a reduced search space |
| [paramnet_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/surrogates/paramnet_benchmark.py) | ParamNet*OnTimeBenchmark           | paramnet           | surrogate | Same as above, but with time as the fidelity |
| [paramnet_benchmark(x)](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/surrogates/paramnet_benchmark.py) | ParamNetReduced*OnTimeBenchmark    | paramnet           | surrogate | Same as above, but with a reduced search space and time as the fidelity |
| [svm_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/surrogates/svm_benchmark.py) | SurrogateSVMBenchmark              | surrogate_svm      | surrogate | Random forest surrogate of a SVM on MNIST | 

## benchmarks.od

| Family | Name | Type | Note |
|--------|------|------|------|
| [od_ae](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/od/od_ae.py)  | ODAutoencoder | raw | Works on 15 datasets (`annthyroid`, `arrhythmia`, `breastw`, `cardio`, `ionosphere`, `mammography`, `musk`, `optdigits`, `pendigits`, `pima`, `satellite`, `satimage-2`, `thyroid`, `vowels`, `wbc`) |
| [od_kde](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/od/od_kde.py) | ODKernelDensityEstimation | raw | Works on 15 datasets (see above). **No fidelities available** |
| [od_ocsvm](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/od/od_ocsvm.py) | ODOneClassSupportVectorMachine | raw | Works on 15 datasets (see above). **No fidelities available** |

**Note**:
  * (x) benchmarks that have been used in the HPOBench paper, other benchmarks are considered experimental
  * (+) Tabular benchmarks might take a few minutes to load.

**Note:** All containers are uploaded [here](https://gitlab.tf.uni-freiburg.de/muelleph/hpobench-registry/container_registry)