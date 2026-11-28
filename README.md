# 🚀 Awesome Machine Learning Ensemble & AutoML Tools 🤖

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Machine Learning Ensemble &amp; AutoML Tools Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Ensemble-Automl-Tools/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Machine-Learning-Ensemble-Automl-Tools?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Machine-Learning-Ensemble-Automl-Tools/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Machine-Learning-Ensemble-Automl-Tools?style=social" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  <strong>Curated catalog of top machine learning ensemble algorithms, Automated Machine Learning (AutoML) frameworks, tabular foundation models, gradient boosting engines, and hyperparameter optimization suites.</strong>
</p>

<p align="center">
  <em>Featuring enterprise cloud AutoML studios alongside production-grade, state-of-the-art open-source equivalents. 🌟 Star if you find this useful! 🌟</em>
</p>

---

## 📑 Table of Contents

- [☁️ SaaS / Cloud-Hosted AutoML Suites](#️-saas--cloud-hosted-automl-suites)
  - [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
  - [Enterprise SaaS Comparison](#enterprise-saas-comparison)
- [🛠️ Open-Source Equivalents & Tools](#️-open-source-equivalents--tools)
  - [🏆 Full-Featured AutoML & Multi-Layer Ensembling Frameworks](#-full-featured-automl--multi-layer-ensembling-frameworks)
  - [🧩 Lightweight & Specialized Model Ensembling Libraries](#-lightweight--specialized-model-ensembling-libraries)
  - [⚡ High-Performance Gradient Boosting & Tabular Engines](#-high-performance-gradient-boosting--tabular-engines)
  - [🧠 Neural Architecture Search (NAS) & Deep Learning AutoML](#-neural-architecture-search-nas--deep-learning-automl)
  - [🎯 Hyperparameter Optimization (HPO) & Automated Feature Engineering](#-hyperparameter-optimization-hpo--automated-feature-engineering)
- [📈 Star History](#-star-history)
- [🤝 Contributing](#-contributing)
- [💖 Support](#-support)

---

## ☁️ SaaS / Cloud-Hosted AutoML Suites

Commercial cloud AutoML suites, enterprise predictive AI modeling platforms, and no-code business machine learning studios.

### Sector Overview & Market Dynamics
The Automated Machine Learning (AutoML) market was valued at approximately $1.4B–$2.0B in 2024 and is projected to surge past $4.7B by 2025–2026, advancing at a rapid CAGR exceeding 38%–45%. The sector exhibits a barbell market structure: heavily concentrated at the cloud infrastructure layer among hyperscalers (Microsoft, Alphabet, Amazon) capturing enterprise-wide compute spend, alongside a moderately fragmented ecosystem of independent specialists (DataRobot, Dataiku, H2O.ai, Akkio, Pecan) competing on specialized multi-model ensembling, domain workflows, and low-code usability.

### Enterprise SaaS Comparison

| Platform | Company Valuation / Market Cap / Revenue | Pricing (Starting Tier) | Free Tier / Trial Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Automated ML (Azure Machine Learning)](https://microsoft.com)** | ~$3.66T Market Cap (~$346B Revenue) | Pay-as-you-go compute from ~$0.096/hr (`Standard_DS2_v2` instance; workspace creation is $0) | 30-day trial with $200 free cloud credits (capped at 4 vCPUs quota limit during trial) | Microsoft's cloud-based AutoML service automating algorithm selection, featurization, and voting/stacking ensemble generation. |
| **[Google Cloud Vertex AI AutoML](https://google.com)** | ~$3.36T Market Cap (~$471B Revenue) | Pay-as-you-go from ~$3.15/node-hr for Tabular Training / Batch Inference | 90-day trial with $300 free credits; perpetual free tier includes 6 node-hours/mo for AutoML Tables and 5,000 units/mo for Natural Language | Managed Google Cloud service for training high-accuracy tabular, image, text, and video models using neural architecture search and ensembling. |
| **[AWS SageMaker Autopilot](https://amazon.com)** | ~$2.75T Market Cap (~$777B Revenue) | Pay-as-you-go compute from ~$0.05/hr (`ml.m5.large` processing/training; no upfront platform fee) | 2-month free tier covering 250 hrs/mo of `ml.t3.medium` notebooks; underlying Autopilot training compute is billed on standard On-Demand rates | Automated machine learning capability in Amazon SageMaker that explores data, selects algorithms, tunes hyperparameters, and builds ensembles. |
| **[Altair RapidMiner](https://altair.com)** | ~$10.6B Valuation (Acquired by Siemens; ~$665M Revenue) | Paid commercial tiers start from ~$5,000/user/year (Altair Units / AI Studio licenses) | Free Edition (Free forever, strictly capped at 10,000 data rows per process); full access free for academic/students | Commercial visual data science and AutoML environment featuring drag-and-drop workflow design and automated model comparison. |
| **[DataRobot](https://datarobot.com)** | ~$6.3B Peak Valuation (~$280M ARR) | Entry-level enterprise plans benchmark from ~$25,000/year (billed annually; customized quote) | 30-day self-service free trial (capped at 15 vector DBs, 1,000 LLM calls, batch predictions only) | Enterprise AI platform automating feature engineering, multi-model ensembling, model validation, and MLOps deployment at scale. |
| **[Dataiku](https://dataiku.com)** | ~$3.7B Valuation (~$350M ARR) | Business/Enterprise tiers starting from ~$25,000–$50,000/year based on compute and node seats | Free Edition (Free forever self-hosted, limited to 3 users); 14-day Dataiku Cloud free trial (no credit card required, 4 CPUs / 32GB RAM limit) | Collaborative enterprise AI and data science platform combining visual AutoML pipelines, code notebooks, and automated model governance. |
| **[Alteryx Machine Learning](https://alteryx.com)** | ~$3.5B Valuation (Acquired by Clearlake & Insight; ~$970M Revenue) | Cloud Starter begins at ~$250/user/month; full Enterprise ML bundles range ~$4,000–$8,000/user/year | 30-day free trial of Alteryx Analytics Cloud (full access to AutoML and feature engineering workflows) | Guided cloud AutoML and automated feature engineering platform built for enterprise business analysts. |
| **[H2O AI Cloud (Driverless AI)](https://h2o.ai)** | ~$1.7B Valuation (~$75M ARR) | Enterprise hybrid/cloud subscriptions benchmark from ~$25,000/license/year | 21-day public cloud trial license; 2-hour instant hands-on test drive on H2O Aquarium Cloud | Commercial automated machine learning platform offering automatic feature engineering, genetic-algorithm ensembling, and explainable AI. |
| **[Pecan AI](https://pecan.ai)** | ~$116M Total Funding (~$200M–$400M est. Series C Valuation) | Starter plan benchmarks at ~$950/month (billed annually; predictive pipelines usage-based) | 14-day guided proof-of-concept trial upon demo request with sample company data | Cloud predictive analytics platform automating data preparation, feature engineering, and model training via natural language prompts. |
| **[Akkio](https://akkio.com)** | ~$18M Total Funding (Series A VC-backed; ~$50M–$80M est. valuation) | Self-serve starter tiers start at ~$49–$60/month per user (custom agency plans on quote) | 14-day free trial with full data connector exploration and model building capabilities | No-code cloud AutoML and predictive AI platform tailored for fast business forecasting, lead scoring, and data transformation. |

---

## 🛠️ Open-Source Equivalents & Tools

Free and open-source software (FOSS) AutoML engines, multi-layer stacking and blending toolkits, gradient boosting decision trees, neural architecture search libraries, and Bayesian hyperparameter optimizers. Each project is ranked by community GitHub_Stars.

### 🏆 Full-Featured AutoML & Multi-Layer Ensembling Frameworks

* **[AutoGluon (AWS Open-Source)](https://github.com/autogluon/autogluon)** [![Stars](https://img.shields.io/github/stars/autogluon/autogluon?style=social&color=white)](https://github.com/autogluon/autogluon/stargazers) - State-of-the-art open-source AutoML toolkit excelling at tabular, multimodal, and time-series tasks via multi-layer stacking and weighted ensembling.
* **[TPOT](https://github.com/EpistasisLab/tpot)** [![Stars](https://img.shields.io/github/stars/EpistasisLab/tpot?style=social&color=white)](https://github.com/EpistasisLab/tpot/stargazers) - Open-source Python Automated Machine Learning tool that optimizes complete machine learning pipelines and ensembles using genetic programming.
* **[PyCaret](https://github.com/pycaret/pycaret)** [![Stars](https://img.shields.io/github/stars/pycaret/pycaret?style=social&color=white)](https://github.com/pycaret/pycaret/stargazers) - Low-code open-source machine learning library in Python automating end-to-end model comparison, blending, stacking, and tuning.
* **[auto-sklearn](https://github.com/automl/auto-sklearn)** [![Stars](https://img.shields.io/github/stars/automl/auto-sklearn?style=social&color=white)](https://github.com/automl/auto-sklearn/stargazers) - Automated machine learning toolkit built around scikit-learn leveraging Bayesian optimization, meta-learning, and ensemble construction.
* **[H2O-3 (Open-Source AutoML)](https://github.com/h2oai/h2o-3)** [![Stars](https://img.shields.io/github/stars/h2oai/h2o-3?style=social&color=white)](https://github.com/h2oai/h2o-3/stargazers) - Distributed, in-memory open-source machine learning platform featuring automated training, grid search, and Stacked Ensembles.
* **[FLAML (Microsoft)](https://github.com/microsoft/FLAML)** [![Stars](https://img.shields.io/github/stars/microsoft/FLAML?style=social&color=white)](https://github.com/microsoft/FLAML/stargazers) - Fast, lightweight open-source Python library for automated machine learning and tuning engineered to find accurate models with minimal compute cost.
* **[MLJAR Supervised](https://github.com/mljar/mljar-supervised)** [![Stars](https://img.shields.io/github/stars/mljar/mljar-supervised?style=social&color=white)](https://github.com/mljar/mljar-supervised/stargazers) - Open-source AutoML Python package for tabular data with automatic feature engineering, algorithm selection, ensembling, and Markdown explanations.
* **[LightAutoML (LAMA)](https://github.com/sb-ai-lab/LightAutoML)** [![Stars](https://img.shields.io/github/stars/sb-ai-lab/LightAutoML?style=social&color=white)](https://github.com/sb-ai-lab/LightAutoML/stargazers) - Fast, customizable open-source AutoML framework developed for financial and large-scale tabular datasets with multi-level blending.
* **[Penn Machine Learning Benchmarks (PMLB)](https://github.com/EpistasisLab/penn-ml-benchmarks)** [![Stars](https://img.shields.io/github/stars/EpistasisLab/penn-ml-benchmarks?style=social&color=white)](https://github.com/EpistasisLab/penn-ml-benchmarks/stargazers) - Curated benchmark dataset suite specifically maintained for evaluating and stress-testing AutoML algorithms and ensemble pipelines.
* **[EvalML](https://github.com/alteryx/evalml)** [![Stars](https://img.shields.io/github/stars/alteryx/evalml?style=social&color=white)](https://github.com/alteryx/evalml/stargazers) - Open-source AutoML library by Alteryx that builds, optimizes, and evaluates ML pipelines with domain-specific objective functions and model understanding.
* **[GAMA](https://github.com/amore-labs/gama)** [![Stars](https://img.shields.io/github/stars/amore-labs/gama?style=social&color=white)](https://github.com/amore-labs/gama/stargazers) - Extensible open-source AutoML tool using asynchronous evolutionary algorithms to discover optimal scikit-learn pipelines without idle worker bottlenecks.

### 🧩 Lightweight & Specialized Model Ensembling Libraries

* **[scikit-learn Ensemble (`sklearn.ensemble`)](https://github.com/scikit-learn/scikit-learn)** [![Stars](https://img.shields.io/github/stars/scikit-learn/scikit-learn?style=social&color=white)](https://github.com/scikit-learn/scikit-learn/stargazers) - Foundational open-source implementations of Voting, Stacking, Bagging, Random Forests, and Gradient Boosting classifiers/regressors.
* **[imbalanced-learn](https://github.com/scikit-learn-contrib/imbalanced-learn)** [![Stars](https://img.shields.io/github/stars/scikit-learn-contrib/imbalanced-learn?style=social&color=white)](https://github.com/scikit-learn-contrib/imbalanced-learn/stargazers) - Essential open-source toolkit providing ensemble balancing techniques including EasyEnsemble, BalancedRandomForest, and RUSBoost for skewed datasets.
* **[MLxtend (Machine Learning Extensions)](https://github.com/rasbt/mlxtend)** [![Stars](https://img.shields.io/github/stars/rasbt/mlxtend?style=social&color=white)](https://github.com/rasbt/mlxtend/stargazers) - Open-source Python library by Sebastian Raschka featuring flexible `StackingCVClassifier`, `StackingRegressor`, and `EnsembleVoteClassifier` utilities.
* **[Scikit-plot](https://github.com/reiinakano/scikit-plot)** [![Stars](https://img.shields.io/github/stars/reiinakano/scikit-plot?style=social&color=white)](https://github.com/reiinakano/scikit-plot/stargazers) - Visual evaluation and ensembling diagnostic suite for plotting ROC curves, precision-recall, and classifier model performance.
* **[ML-Ensemble (mlens)](https://github.com/flennerhag/mlens)** [![Stars](https://img.shields.io/github/stars/flennerhag/mlens?style=social&color=white)](https://github.com/flennerhag/mlens/stargazers) - High-performance parallelized ensemble learning library in Python for multi-layer stacking, blending, sub-ensemble generation, and super learners.
* **[Combo](https://github.com/yzhao062/combo)** [![Stars](https://img.shields.io/github/stars/yzhao062/combo?style=social&color=white)](https://github.com/yzhao062/combo/stargazers) - Comprehensive open-source Python toolbox for combining machine learning models and scores across classification, clustering, and anomaly detection.
* **[DESlib (Dynamic Ensemble Selection)](https://github.com/scikit-learn-contrib/DESlib)** [![Stars](https://img.shields.io/github/stars/scikit-learn-contrib/DESlib?style=social&color=white)](https://github.com/scikit-learn-contrib/DESlib/stargazers) - Open-source Python library implementing state-of-the-art Dynamic Classifier and Ensemble Selection algorithms (KNORA-E, KNORA-U, FIRE).
* **[imbalanced-ensemble](https://github.com/ZhiningLiu1998/imbalanced-ensemble)** [![Stars](https://img.shields.io/github/stars/ZhiningLiu1998/imbalanced-ensemble?style=social&color=white)](https://github.com/ZhiningLiu1998/imbalanced-ensemble/stargazers) - SOTA ensemble learning library designed for class-imbalanced, long-tailed classification tasks supporting re-sampling and cost-sensitive ensemble methods.

### ⚡ High-Performance Gradient Boosting & Tabular Engines

* **[XGBoost](https://github.com/dmlc/xgboost)** [![Stars](https://img.shields.io/github/stars/dmlc/xgboost?style=social&color=white)](https://github.com/dmlc/xgboost/stargazers) - Scalable, portable, and distributed open-source gradient boosting library serving as the cornerstone of competitive tabular ensembling.
* **[LightGBM (Microsoft)](https://github.com/microsoft/LightGBM)** [![Stars](https://img.shields.io/github/stars/microsoft/LightGBM?style=social&color=white)](https://github.com/microsoft/LightGBM/stargazers) - Fast, distributed, high-performance gradient boosting framework based on histogram decision tree algorithms and leaf-wise tree growth.
* **[CatBoost (Yandex)](https://github.com/catboost/catboost)** [![Stars](https://img.shields.io/github/stars/catboost/catboost?style=social&color=white)](https://github.com/catboost/catboost/stargazers) - High-performance open-source gradient boosting library featuring symmetric oblivious trees and native handling of categorical features.
* **[TabPFN (Prior Labs)](https://github.com/PriorLabs/TabPFN)** [![Stars](https://img.shields.io/github/stars/PriorLabs/TabPFN?style=social&color=white)](https://github.com/PriorLabs/TabPFN/stargazers) - Open-source Tabular Foundation Model using in-context learning transformers to deliver instant, zero-tuning predictions on tabular datasets.
* **[InterpretML (Explainable Boosting Machines)](https://github.com/interpretml/interpret)** [![Stars](https://img.shields.io/github/stars/interpretml/interpret?style=social&color=white)](https://github.com/interpretml/interpret/stargazers) - Microsoft's open-source glassbox boosting library matching black-box ensemble accuracy with full exact interpretability and pairwise interactions.
* **[PyTorch TabNet](https://github.com/dreamquark-ai/tabnet)** [![Stars](https://img.shields.io/github/stars/dreamquark-ai/tabnet?style=social&color=white)](https://github.com/dreamquark-ai/tabnet/stargazers) - PyTorch implementation of Google's TabNet architecture combining sequential attention masking and gradient boosting tree inductive biases.
* **[PyTorch Tabular](https://github.com/manujosephv/pytorch_tabular)** [![Stars](https://img.shields.io/github/stars/manujosephv/pytorch_tabular?style=social&color=white)](https://github.com/manujosephv/pytorch_tabular/stargazers) - Deep learning tabular framework unifying multiple deep architectures (NODE, FT-Transformer, TabNet, AutoInt) and ensembling strategies for tabular data.

### 🧠 Neural Architecture Search (NAS) & Deep Learning AutoML

* **[NNI (Neural Network Intelligence - Microsoft)](https://github.com/microsoft/nni)** [![Stars](https://img.shields.io/github/stars/microsoft/nni?style=social&color=white)](https://github.com/microsoft/nni/stargazers) - Comprehensive open-source AutoML toolkit automating neural architecture search, feature engineering, hyperparameter tuning, and model compression.
* **[Ludwig (Predibase)](https://github.com/ludwig-ai/ludwig)** [![Stars](https://img.shields.io/github/stars/ludwig-ai/ludwig?style=social&color=white)](https://github.com/ludwig-ai/ludwig/stargazers) - Declarative open-source deep learning and AutoML framework allowing users to train, fine-tune, and ensemble multimodal models via YAML configurations.
* **[AutoKeras](https://github.com/keras-team/autokeras)** [![Stars](https://img.shields.io/github/stars/keras-team/autokeras?style=social&color=white)](https://github.com/keras-team/autokeras/stargazers) - Open-source AutoML system built on Keras and TensorFlow for automated neural architecture search across image, text, and structured data.
* **[Auto-PyTorch](https://github.com/automl/Auto-PyTorch)** [![Stars](https://img.shields.io/github/stars/automl/Auto-PyTorch?style=social&color=white)](https://github.com/automl/Auto-PyTorch/stargazers) - Open-source AutoML framework combining Bayesian optimization, meta-learning, and neural architecture search for deep learning on tabular and image tasks.
* **[Archai (Microsoft)](https://github.com/microsoft/archai)** [![Stars](https://img.shields.io/github/stars/microsoft/archai?style=social&color=white)](https://github.com/microsoft/archai/stargazers) - Platform for Neural Architecture Search (NAS) and Pareto-frontier model optimization across latency, memory, and hardware compute constraints.

### 🎯 Hyperparameter Optimization (HPO) & Automated Feature Engineering

* **[Ray Tune (Ray)](https://github.com/ray-project/ray)** [![Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers) - Industry-standard distributed hyperparameter tuning framework supporting multi-node scale, ASHA early stopping, Population Based Training (PBT), and Optuna backends.
* **[Optuna](https://github.com/optuna/optuna)** [![Stars](https://img.shields.io/github/stars/optuna/optuna?style=social&color=white)](https://github.com/optuna/optuna/stargazers) - Next-generation open-source hyperparameter optimization framework featuring define-by-run dynamic search spaces, pruning algorithms, and multi-objective Pareto search.
* **[Cleanlab](https://github.com/cleanlab/cleanlab)** [![Stars](https://img.shields.io/github/stars/cleanlab/cleanlab?style=social&color=white)](https://github.com/cleanlab/cleanlab/stargazers) - Standard open-source library for data-centric AI that automatically detects and corrects label errors in datasets to boost ensemble accuracy and robustness.
* **[sktime](https://github.com/sktime/sktime)** [![Stars](https://img.shields.io/github/stars/sktime/sktime?style=social&color=white)](https://github.com/sktime/sktime/stargazers) - Unified scikit-learn compatible framework for machine learning, automated time-series forecasting, multivariate classification, and ensemble modeling.
* **[tsfresh](https://github.com/blue-yonder/tsfresh)** [![Stars](https://img.shields.io/github/stars/blue-yonder/tsfresh?style=social&color=white)](https://github.com/blue-yonder/tsfresh/stargazers) - Open-source Python package that automatically calculates and selects hundreds of statistical and spectral time-series characteristics for ML pipelines.
* **[Featuretools](https://github.com/alteryx/featuretools)** [![Stars](https://img.shields.io/github/stars/alteryx/featuretools?style=social&color=white)](https://github.com/alteryx/featuretools/stargazers) - Leading open-source Python framework for automated feature engineering using Deep Feature Synthesis (DFS) on relational and temporal datasets.
* **[Hyperopt](https://github.com/hyperopt/hyperopt)** [![Stars](https://img.shields.io/github/stars/hyperopt/hyperopt?style=social&color=white)](https://github.com/hyperopt/hyperopt/stargazers) - Classic open-source distributed asynchronous hyperparameter optimization library leveraging Tree-structured Parzen Estimators (TPE).
* **[Ax (Adaptive Experimentation - Meta)](https://github.com/facebook/Ax)** [![Stars](https://img.shields.io/github/stars/facebook/Ax?style=social&color=white)](https://github.com/facebook/Ax/stargazers) - Meta's accessible platform for adaptive experimentation, Gaussian process optimization, and Bayesian tuning of machine learning pipelines.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Machine-Learning-Ensemble-Automl-Tools&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Machine-Learning-Ensemble-Automl-Tools&type=date&legend=top-left)

---

## 🤝 Contributing

Contributions are warmly welcome! Whether you are maintaining a new open-source AutoML framework, a gradient boosting engine, a tabular foundation model, or an ensemble library:

1. Fork the repository.
2. Create a descriptive feature branch (`git checkout -b add-my-framework`).
3. Add your tool under the appropriate category along with its official GitHub link, live Stars_Badge, and a concise summary.
4. Ensure items remain sorted in descending order by GitHub Stars_Count.
5. Submit a Pull Request.

---

## 💖 Support

If you found this curated list helpful for your research, projects, or enterprise workflows:

- 🌟 **Star this repository** to help others discover it!
- 🍴 **Fork it** to contribute or bookmark your favorite tools.
- 📢 **Share it** with your data science, machine learning, and AI engineering colleagues.
- ☕ **Support the maintainer:** You can buy a coffee and support continuous updates on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

Thank you for being part of the open-source machine learning and AutoML community! 🙏
