# Awesome-Machine-Learning-Ensemble-Automl-Tools

# Awesome-Machine-Learning-Ensemble-Automl-Tools



Top Machine Learning Ensemble Automl Tools (Opensource) 🌟 Star if you like it! 🌟



A curated list of top machine learning ensemble libraries, Automated Machine Learning (AutoML) frameworks, tabular foundation models, gradient boosting engines, and hyperparameter optimization suites—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.



---



## Table of Contents



- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)

  - [Full-Featured AutoML & Multi-Layer Ensembling Frameworks](#full-featured-automl--multi-layer-ensembling-frameworks)

  - [Lightweight & Specialized Model Ensembling Libraries](#lightweight--specialized-model-ensembling-libraries)

  - [High-Performance Gradient Boosting & Tabular Engines](#high-performance-gradient-boosting--tabular-engines)

  - [Neural Architecture Search (NAS) & Deep Learning AutoML](#neural-architecture-search-nas--deep-learning-automl)

  - [Hyperparameter Optimization (HPO) & Automated Feature Engineering](#hyperparameter-optimization-hpo--automated-feature-engineering)

- [Contributing](#contributing)



---



## SaaS/Hosted Platforms

Commercial, cloud-hosted AutoML suites, enterprise AI modeling studios, and no-code predictive analytics platforms.

### Sector Overview & Market Dynamics
The Automated Machine Learning (AutoML) market was valued at approximately $1.4B–$2.0B in 2024 and is projected to surge past $4.7B by 2025–2026, advancing at a rapid CAGR exceeding 38%–45%. The sector exhibits a barbell market structure: heavily concentrated at the cloud infrastructure layer among hyperscalers (Microsoft, Alphabet, Amazon) capturing enterprise-wide spend, alongside a moderately fragmented ecosystem of independent specialists (DataRobot, Dataiku, H2O.ai, Akkio, Pecan) competing on specialized multi-model ensembling, domain workflows, and low-code usability.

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



## Open-Source Equivalents & Tools



Free and open-source software (FOSS) AutoML engines, multi-layer stacking/blending libraries, gradient boosting frameworks, NAS toolkits, and hyperparameter optimizers.



### Full-Featured AutoML & Multi-Layer Ensembling Frameworks



* **[AutoGluon (AWS Open-Source)](https://github.com)** - State-of-the-art open-source AutoML toolkit excelling at tabular, multimodal, and time-series tasks via multi-layer stacking and weighted ensembling.

* **[FLAML (Microsoft)](https://github.com)** - Fast, lightweight open-source Python library for automated machine learning and tuning engineered to find accurate models with minimal compute cost.

* **[H2O-3 (Open-Source AutoML)](https://github.com)** - Distributed, in-memory open-source machine learning platform featuring automated training, grid search, and Stacked Ensembles.

* **[MLJAR Supervised](https://github.com)** - Open-source AutoML Python package for tabular data with automatic feature engineering, algorithm selection, ensembling, and Markdown explanations.

* **[TPOT](https://github.com)** - Open-source Python Automated Machine Learning tool that optimizes complete machine learning pipelines and ensembles using genetic programming.

* **[auto-sklearn](https://github.com)** - Automated machine learning toolkit built around scikit-learn leveraging Bayesian optimization, meta-learning, and ensemble construction.

* **[PyCaret](https://github.com)** - Low-code open-source machine learning library in Python automating end-to-end model comparison, blending, stacking, and tuning.

* **[LightAutoML (LAMA)](https://github.com)** - Fast, customizable open-source AutoML framework developed for financial and large-scale tabular datasets with multi-level blending.



### Lightweight & Specialized Model Ensembling Libraries



* **[Semble (MinishLab)](https://github.com)** - Fast, lightweight open-source Python library for model ensembling and combining predictions across diverse machine learning models.

* **[scikit-learn Ensemble (`sklearn.ensemble`)](https://github.com)** - Foundational open-source implementations of Voting, Stacking, Bagging, Random Forests, and Gradient Boosting classifiers/regressors.

* **[MLxtend (Machine Learning Extensions)](https://github.com)** - Open-source Python library by Sebastian Raschka featuring flexible `StackingCVClassifier`, `StackingRegressor`, and `EnsembleVoteClassifier` utilities.

* **[DESlib (Dynamic Ensemble Selection)](https://github.com)** - Open-source Python library implementing state-of-the-art Dynamic Classifier and Ensemble Selection algorithms.

* **[Combo](https://github.com)** - Comprehensive open-source Python toolbox for combining machine learning models and scores across classification, clustering, and anomaly detection.



### High-Performance Gradient Boosting & Tabular Engines



* **[XGBoost](https://github.com)** - Scalable, portable, and distributed open-source gradient boosting library serving as the cornerstone of tabular ensembling.

* **[LightGBM (Microsoft)](https://github.com)** - Fast, distributed, high-performance gradient boosting framework based on histogram decision tree algorithms.

* **[CatBoost (Yandex)](https://github.com)** - High-performance open-source gradient boosting library featuring symmetric trees and native handling of categorical features.

* **[TabPFN (Prior Labs)](https://github.com)** - Open-source Tabular Foundation Model using in-context learning to deliver instant, state-of-the-art predictions on small-to-medium tabular datasets.

* **[InterpretML (Explainable Boosting Machines)](https://github.com)** - Microsoft's open-source glassbox boosting library matching black-box ensemble accuracy with full interpretability.



### Neural Architecture Search (NAS) & Deep Learning AutoML



* **[AutoKeras](https://github.com)** - Open-source AutoML system built on Keras for automated neural architecture search across image, text, and structured data.

* **[Auto-PyTorch](https://github.com)** - Open-source AutoML framework combining Bayesian optimization and neural architecture search for deep learning on tabular and image tasks.

* **[NNI (Neural Network Intelligence - Microsoft)](https://github.com)** - Comprehensive open-source AutoML toolkit automating neural architecture search, feature engineering, and model compression.

* **[Ludwig (Predibase)](https://github.com)** - Declarative open-source deep learning and AutoML framework allowing users to train and fine-tune multimodal models via YAML configs.



### Hyperparameter Optimization (HPO) & Automated Feature Engineering



* **[Optuna](https://github.com)** - Next-generation open-source hyperparameter optimization framework featuring define-by-run APIs, pruning, and multi-objective search.

* **[Ray Tune](https://github.com)** - Scalable open-source distributed hyperparameter tuning library supporting ASHA, Population Based Training, and Optuna/Hyperopt backends.

* **[Hyperopt](https://github.com)** - Classic open-source distributed asynchronous hyperparameter optimization library using Tree-structured Parzen Estimators (TPE).

* **[Featuretools](https://github.com)** - Leading open-source Python framework for automated feature engineering using Deep Feature Synthesis on relational and temporal datasets.

* **[tsfresh](https://github.com)** - Open-source Python package that automatically calculates and selects hundreds of time-series characteristics for ML pipelines.



---



## Contributing



Contributions are welcome! Feel free to open a Pull Request to add more open-source AutoML frameworks, ensemble libraries, gradient boosting engines, or hyperparameter optimization tools.



1. Fork the repository.

2. Add your project under the appropriate category with a concise description.

3. Submit a Pull Request.
