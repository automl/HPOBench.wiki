For `HPOBench: A Collection of Reproducible Multi-Fidelity Benchmark Problems for HPO` we used the following 

### *existing community* benchmarks

| family | container version | name in the paper | benchmarks | Reference |
|--------|-------------------|-------------------|------------|-----------|
| [nas.nasbench_201](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_201.py) | 0.0.5 | NB201 |[`Cifar10ValidNasBench201BenchmarkOriginal`, `Cifar100NasBench201BenchmarkOriginal`, `ImageNetNasBench201BenchmarkOriginal`] | [paper](https://arxiv.org/pdf/2001.00326.pdf) |
| [nas.nasbench_101](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_101.py)  | 0.0.4 | NB101 | [`NASCifar10ABenchmark`, `NASCifar10BBenchmark`, `NASCifar10CBenchmark`] | [paper](https://arxiv.org/pdf/1902.09635.pdf) |
| [nas.tabular_benchmarks](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/tabular_benchmarks.py) | 0.0.5 | NBHPO | [`SliceLocalizationBenchmarkOriginal`, `ProteinStructureBenchmarkOriginal`, `NavalPropulsionBenchmarkOriginal`, `ParkinsonsTelemonitoringBenchmarkOriginal`] | [paper](https://arxiv.org/pdf/1905.04970.pdf)
| [nas.nasbench_1shot1](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/nas/nasbench_1shot1.py)| 0.0.4 | NB1SHOT1 | [`NASBench1shot1SearchSpace1Benchmark`, `NASBench1shot1SearchSpace2Benchmark`, `NASBench1shot1SearchSpace3Benchmark`] | [paper](https://ml.informatik.uni-freiburg.de/wp-content/uploads/papers/20-ICLR-NasBench1Shot1.pdf) |
| [ml.pybnn](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/pybnn.py) | 0.0.4 | BNN | [`BNNOnProteinStructure`, `BNNOnYearPrediction`] | [paper](http://proceedings.mlr.press/v80/falkner18a/falkner18a.pdf) | 
| [rl.cartpole](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/rl/cartpole.py) | 0.0.4 | Cartpole | [`CartpoleReduced`] | [paper](http://proceedings.mlr.press/v80/falkner18a/falkner18a.pdf) |
| [surrogates.paramnet_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/surrogates/paramnet_benchmark.py) | 0.0.4 | Net | [`ParamNetReducedAdultOnTimeBenchmark`, `ParamNetReducedHiggsOnTimeBenchmark`, `ParamNetReducedLetterOnTimeBenchmark`, `ParamNetReducedMnistOnTimeBenchmark`, `ParamNetReducedOptdigitsOnTimeBenchmark`, `ParamNetReducedPokerOnTimeBenchmark`] | [paper](http://proceedings.mlr.press/v80/falkner18a/falkner18a.pdf) |

### and *new* benchmarks

| family | container version | name in the paper | benchmarks | Reference |
|--------|-------------------|-------------------|------------|-----------|
| [ml.tabular_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/tabular_benchmark.py)  | - | LogReg | `TabularBenchmark` for `model = 'lr'` | - |
| [ml.tabular_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/tabular_benchmark.py)  | - | SVM | `TabularBenchmark` for `model = 'svm'` | - |
| [ml.tabular_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/tabular_benchmark.py)  | - | XGBoost | `TabularBenchmark` for `model = 'xgb'` | - |
| [ml.tabular_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/tabular_benchmark.py)  | - | RF | `TabularBenchmark` for `model = 'rf'` | - |
| [ml.tabular_benchmark](https://github.com/automl/HPOBench/blob/master/hpobench/benchmarks/ml/tabular_benchmark.py)  | - | MLP | `TabularBenchmark` for `model = 'nn'` | - |


We host all code to recreate the experiments in this repo: https://github.com/automl/HPOBenchExperimentUtils

The best-known values for all benchmarks we used to plot regret can be found here: https://github.com/automl/HPOBenchExperimentUtils/blob/master/HPOBenchExperimentUtils/utils/plotting_utils.py