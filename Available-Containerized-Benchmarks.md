
| Benchmark Name                    | Container Name     | Additional Info                      |
| :-------------------------------- | ------------------ | ------------------------------------ |
| BNNOn*                            | pybnn              | There are 4 benchmark in total (ToyFunction, BostonHousing, ProteinStructure, YearPrediction) |
| CartpoleFull                      | cartpole           | Not deterministic.                    |
| CartpoleReduced                   | cartpole           | Not deterministic.                    |
| SliceLocalizationBenchmark        | tabular_benchmarks | Loading may take several minutes.     |
| ProteinStructureBenchmark         | tabular_benchmarks | Loading may take several minutes.     |
| NavalPropulsionBenchmark          | tabular_benchmarks | Loading may take several minutes.     |
| ParkinsonsTelemonitoringBenchmark | tabular_benchmarks | Loading may take several minutes.     |
| NASCifar10*Benchmark              | nasbench_101       | Loading may take several minutes. There are 3 benchmark in total (A, B, C) |
| *NasBench201Benchmark             | nasbench_201       | Loading may take several minutes. There are 3 benchmarks in total (Cifar10Valid, Cifar100, ImageNet)   |
| NASBench1shot1SearchSpace*Benchmark | nasbench_1shot1   | Loading may take several minutes. There are 3 benchmarks in total (1,2,3) |
| ParamNet*OnStepsBenchmark          | paramnet           | There are 6 benchmarks in total (Adult, Higgs, Letter, Mnist, Optdigits, Poker) |
| ParamNet*OnTimeBenchmark           | paramnet           | There are 6 benchmarks in total (Adult, Higgs, Letter, Mnist, Optdigits, Poker) |
| SurrogateSVMBenchmark              | surrogate_svm      | Random Forest Surrogate of a SVM on MNIST | 
| Learna⁺                            | learna_benchmark   | Not deterministic.                        |
| MetaLearna⁺                        | learna_benchmark   | Not deterministic.                        |
| XGBoostBenchmark⁺ (old)            | xgboost_benchmark  | Works with OpenML task ids. |
| XGBoostExtendedBenchmark⁺ (old)    | xgboost_benchmark  | Works with OpenML task ids + Contains Additional Parameter `Booster |
| SupportVectorMachine⁺ (old)        | svm_benchmark      | Works with OpenML task ids. |
| ODAutoencoder                      | outlier_detection  | Includes 15 data sets.                    |
| ODKernelDensityEstimation          | outlier_detection  | Includes 15 data sets.                    |
| ODOneClassSupportVectorMachine     | outlier_detection  | Includes 15 data sets.                    |
| HistGBBenchmark*                   | ml_mmfb            | There are 3 benchmarks in total (Multi-Multi-Fidelity, MF, BB) | 
| LRBenchmark*                       | ml_mmfb            | There are 3 benchmarks in total (Multi-Multi-Fidelity, MF, BB) | 
| NNBenchmark*                       | ml_mmfb            | There are 3 benchmarks in total (Multi-Multi-Fidelity, MF, BB) | 
| RandomForestBenchmark*             | ml_mmfb            | There are 3 benchmarks in total (Multi-Multi-Fidelity, MF, BB) | 
| SVMBenchmark*                      | ml_mmfb            | There are 3 benchmarks in total (Multi-Multi-Fidelity, MF, BB) | 
| RandomForestBenchmark*             | ml_mmfb            | There are 3 benchmarks in total (Multi-Multi-Fidelity, MF, BB) |  
| RandomForestBenchmark*             | ml_tabular_benchmarks | Works on models: ['lr', 'svm', 'xgb', 'rf', 'nn']           | 

⁺ these benchmarks are not yet final and might change

**Note:** All containers are uploaded [here](https://gitlab.tf.uni-freiburg.de/muelleph/hpobench-registry/container_registry)