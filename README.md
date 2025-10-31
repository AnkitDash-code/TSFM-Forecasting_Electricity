<div align="center">

# ⚡ Electrical Load Forecasting Project 🏠

### *Short-term Energy Consumption Prediction using Advanced Time-Series Models*

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

---

### 🎯 Quick Overview

| 📦 V1: Ensemble | 🔗 V2: Causal | 🧠 V3: Foundation ⭐ |
|:---------------:|:-------------:|:--------------------:|
| XGBoost + LightGBM + cuML | Causal Neural Networks | IBM Granite TTM |
| 🎯 Accuracy-focused | 💡 Interpretable | 🚀 Production-ready |
| Complex features | Discovers causality | Transfer learning |
| GPU recommended | CPU friendly | GPU optimized |

**Recommended:** ⭐ **V3 for production** • V2 for research • V1 for competitions

---

</div>

## 📊 Project Overview

This project implements **short-term electrical load forecasting** for residential buildings using state-of-the-art time-series machine learning models. The goal is to predict future electrical consumption (`meter_reading`) based on historical usage patterns, building characteristics, and temporal features.

### 🎯 Objective
Predict hourly electrical consumption for 96 buildings across multiple time windows using historical data and building metadata.

---

## 📁 Dataset Description

| File | Description | Size/Records |
|------|-------------|--------------|
| 📈 **train.csv** | Historical electrical consumption data | >50MB |
| 📋 **test.csv** | Test data with input/target rows | 676,802 rows |
| 🏢 **metadata.csv** | Building characteristics & appliances | 96 buildings |
| 📄 **sample_submission.csv** | Submission format template | 84,602 predictions |

**Building Features:**
- 🏠 Structure: `region`, `rooms`, `no_of_people`, `area_in_sqft`
- 💡 Appliances: `lights`, `ceiling_fans`, `air_coolers`, `air_conditioners`, `fridge`, `tv`, `water_heaters`, `washing_machine`, `mixer`, `iron`, `micro_wave`
- ⚙️ Other: `inverter`

---

## � Technical Methodology & Workflow

### 🎯 Competition Context

This project was developed for a **Kaggle short-term building electricity load forecasting competition**, combining cutting-edge time-series foundation models with classical baselines and ensemble strategies to create robust, competition-ready submission pipelines.

<details>
<summary><b>📊 Workflow Overview</b> (Click to expand)</summary>

The workflow encompassed:
- 📥 Reading and preprocessing competition data
- 🔧 Resolving model and shape mismatches
- 🧪 Validating outputs across multiple notebooks
- 📤 Generating Kaggle-compliant submission files

</details>

---

### 🤖 Foundation Model Approaches

<details>
<summary><b>🚀 Zero-Shot Forecasting (Amazon Chronos)</b> (Click to expand)</summary>

**Purpose:** Fast baseline generation without training

**Implementation:**
- 📦 **Model:** Amazon Chronos pre-trained models
- ⚡ **Speed:** Immediate predictions without fine-tuning
- 📊 **Output:** Median forecasts for early validation
- 🎯 **Use Case:** Rapid baseline establishment

**Advantages:**
- ✅ No training required
- ✅ Fast inference
- ✅ Good starting point for comparison
- ✅ Validates data pipeline quickly

</details>

<details>
<summary><b>🧠 Fine-Tuned IBM Granite TSFM</b> (Click to expand)</summary>

**Purpose:** Production-grade forecasting with transfer learning

**Implementation:**
- 🏗️ **Architecture:** Tiny Time Mixer (TTM)
- 📚 **Pre-training:** Diverse time-series datasets
- 🔧 **Fine-tuning:** Competition-specific adaptation
- 📋 **Recipes:** Standardized training procedures

**Key Features:**
- ✅ Robust time-series preprocessing
- ✅ Exogenous features support
- ✅ Multi-channel capability
- ✅ Reproducible training pipeline
- ✅ Context length: 512 timesteps
- ✅ Forecast horizon: 96 timesteps

**Challenges Resolved:**
- 🔧 Context-length mismatches between preprocessing and model configs
- 🔧 Tensor shape alignment during training/inference
- 🔧 Installation and recipe standardization

</details>

<details>
<summary><b>⏱️ TimesFM Fine-Tuning (Experimental)</b> (Click to expand)</summary>

**Purpose:** Explore Google's TimesFM foundation model

**Implementation Challenges:**
- ⚠️ **Version Mismatches:** API compatibility issues
- ⚠️ **Univariate Constraints:** Checkpoint limitations
- ⚠️ **Shape Errors:** Input dimension restrictions

**Lessons Learned:**
- 📝 Specific checkpoints have univariate input constraints
- 📝 Package/API versions critical for compatibility
- 📝 Documentation of limitations essential

**Status:** Attempted with constraints acknowledged

</details>

---

### 📈 Classical Baseline Models

<details>
<summary><b>📊 Facebook Prophet Integration</b> (Click to expand)</summary>

**Purpose:** Seasonal baseline for comparison

**Features:**
- 📅 **Seasonality:** Built-in daily, weekly, yearly patterns
- 🔧 **Simplicity:** Minimal configuration required
- 📊 **Interpretability:** Clear trend and seasonal components
- 🎯 **Benchmark:** Compare against foundation models

**Use Case:**
- Simple, explainable baseline
- Validate that complex models outperform simple approaches
- Quick sanity check for predictions

</details>

<details>
<summary><b>🔧 Additional Classical Models</b> (Click to expand)</summary>

**Maintained for Ensembling:**
- 📈 Linear regression variants
- 🌲 Tree-based models (excluding XGBoost in final ensemble)
- 📊 Statistical forecasting methods
- 🔄 Rolling average baselines

**Ensemble Strategy:**
- Explicitly excluded XGBoost from final submission
- Combined complementary strengths across models
- Weighted averaging based on validation performance

</details>

---

### 🎭 Ensemble Architecture

<details>
<summary><b>🌟 Multi-Faceted TSFM Ensemble</b> (Click to expand)</summary>

**Design Philosophy:**
```
Foundation Models (Zero-shot + Fine-tuned)
         ↓
Classical Baselines (Prophet, Statistical)
         ↓
Hierarchical Transformer Combination
         ↓
Weighted Ensemble Output
         ↓
Kaggle Submission File
```

**Components:**
1. **Zero-shot Chronos:** Fast baseline predictions
2. **Fine-tuned Granite TTM:** Primary forecasting engine
3. **Prophet:** Seasonal patterns
4. **Classical Models:** Complementary signals

**Combination Strategy:**
- 🎯 Hierarchical transformer approach
- ⚖️ Weighted by validation performance
- 🔄 Model diversity for robustness
- 🚫 XGBoost explicitly excluded

**Output:**
- ✅ Valid Kaggle submission format
- ✅ Ensemble predictions for 84,602 rows
- ✅ Competition-ready CSV file

</details>

---

### 🔧 Data Preprocessing & Features

<details>
<summary><b>📊 Robust Time-Series Preprocessing</b> (Click to expand)</summary>

**Pipeline Steps:**

1. **Data Loading & Merging**
   - Train/test split alignment
   - Metadata integration by building_id
   - Duplicate handling

2. **Missing Value Treatment**
   - Removed columns: `inverter`, `area_in_sqft`
   - Forward-fill for temporal gaps
   - Building-level imputation

3. **Feature Engineering**
   - ⏰ Temporal: hour, day_of_week, month, is_weekend
   - 🔄 Cyclical encoding: sin/cos transformations
   - 🏠 Building characteristics integration
   - 💡 Appliance load aggregation

4. **Exogenous Features**
   - Multi-channel feature support
   - Static categorical columns (region, appliances)
   - Control columns (temporal, building features)
   - Enhanced learning signals across buildings

5. **Normalization**
   - Building-specific min-max scaling
   - Per-series standardization
   - Context-aware normalization

**Reproducibility:**
- 📋 Standardized preprocessing notebooks
- 🔄 Consistent feature pipeline across runs
- 📝 Documented transformation steps

</details>

---

### 🐛 Troubleshooting & Technical Fixes

<details>
<summary><b>🔧 Context-Length Mismatches</b> (Click to expand)</summary>

**Problem:**
- Preprocessing configured for different context length than model
- Training/inference errors due to shape incompatibility

**Solution:**
- ✅ Aligned preprocessing context_length = 512
- ✅ Model forecast_length = 96
- ✅ Validated tensor shapes at each pipeline stage
- ✅ Documented config requirements

**Prevention:**
- Single source of truth for hyperparameters
- Validation checks before training
- Clear error messages

</details>

<details>
<summary><b>🔧 TimesFM API & Version Issues</b> (Click to expand)</summary>

**Challenges:**
- Package version incompatibilities
- API changes between releases
- Checkpoint format differences

**Resolutions:**
- 📝 Documented working versions
- 🔄 Adapted to current API structure
- ⚠️ Clarified univariate constraints
- 📋 Version pinning in requirements

**Key Learning:**
- Foundation model APIs evolve rapidly
- Checkpoint compatibility critical
- Document version dependencies

</details>

<details>
<summary><b>🔧 Tensor Shape & Runtime Errors</b> (Click to expand)</summary>

**Common Issues:**
1. **Input Shape Mismatches**
   - Expected: (batch, context_length, features)
   - Fixed: Proper reshaping and validation

2. **Feature Dimension Errors**
   - Multi-channel vs. univariate constraints
   - Channel ordering and naming

3. **Batch Size Issues**
   - GPU memory limitations
   - Adjusted batch sizes: 1024 for V3

4. **Padding Requirements**
   - Buildings with <512 history
   - Zero-padding implementation
   - Mask handling

**Resolution Workflow:**
1. 🔍 Diagnose shape at error point
2. 🔧 Trace back to preprocessing
3. ✅ Fix and validate
4. 📝 Document for future reference

</details>

---

### 📊 Evaluation & Outputs

<details>
<summary><b>🎯 Validation Strategy</b> (Click to expand)</summary>

**Metrics:**
- 📉 **MAE (Mean Absolute Error):** Primary metric
- 📊 **RMSE (Root Mean Squared Error):** Secondary metric
- 📈 **Coverage:** Percentage of predictions generated

**Comparison Framework:**
```
Zero-shot Chronos (Baseline)
    ↓
Fine-tuned Granite TTM (Primary)
    ↓
Classical Baselines (Prophet, etc.)
    ↓
Ensemble (Combined)
```

**Validation Flow:**
- Side-by-side notebook comparisons
- Validation set performance tracking
- Cross-model consistency checks

</details>

<details>
<summary><b>📤 Kaggle Submission Pipeline</b> (Click to expand)</summary>

**Output Files:**
- `submission.csv` - V3 Granite TTM predictions
- `submission_causal.csv` - V2 Causal model predictions
- `enhanced_submission.csv` - V1 Ensemble predictions

**Submission Format:**
```csv
row_id,meter_reading
169,0.523
170,0.487
171,0.612
...
```

**Validation Checks:**
- ✅ Correct number of rows (84,602)
- ✅ No missing predictions
- ✅ Non-negative values
- ✅ Proper row_id alignment
- ✅ Role filtering (target rows only)

**Quality Assurance:**
- Statistical sanity checks (mean, std, range)
- Comparison against training distribution
- Outlier detection and handling

</details>

---

## �🚀 Version History & Evolution

<div align="center">

```mermaid
graph LR
    A[V1: Multi-Model<br/>Ensemble] -->|More Interpretable| B[V2: Causal<br/>Inference]
    B -->|Production Ready| C[V3: Foundation<br/>Model]
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#e1ffe1
```

</div>

---

### 📦 Version 1: Multi-Model Ensemble with GPU Acceleration

> **Focus:** Maximize accuracy through ensemble methods and extensive feature engineering

**📓 Notebook:** `time-series-forecasting-foresight-v1.ipynb`  
**🎯 Approach:** Traditional ML + IBM Granite TSFM  
**⏱️ Development Phase:** Initial exploration

#### ✨ Key Features:

<details>
<summary><b>🔧 Feature Engineering Pipeline</b> (Click to expand)</summary>

**Temporal Features:**
- ⏰ `hour`, `day_of_week`, `month`, `day_of_month`
- 📅 `is_weekend`, `is_business_hour`

**Lag Features:**
- ⏮️ `meter_reading_lag1` (1-hour lag)
- ⏮️ `meter_reading_lag24` (24-hour lag)

**Rolling Statistics:**
- 📊 24-hour rolling mean
- 📊 24-hour rolling standard deviation

**Derived Features:**
- 🏠 `total_appliances`, `high_energy_appliances`
- 👥 `people_per_room`, `area_per_person`

**Automated Feature Synthesis:**
- 🤖 Featuretools deep feature synthesis
- 📈 Aggregation primitives
- 🔗 Multi-entity relationships

</details>

<details>
<summary><b>🎯 Feature Selection Strategy</b> (Click to expand)</summary>

1. **Variance Threshold:** Remove low-variance features
2. **SelectKBest:** Top 50 features using f_regression
3. **StandardScaler:** Feature normalization

</details>

<details>
<summary><b>🚀 Model Architecture</b> (Click to expand)</summary>

| Model | Type | Acceleration |
|-------|------|--------------|
| 🌲 **RAPIDS cuML RF** | Random Forest | GPU (CUDA) |
| 📈 **RAPIDS cuML LR** | Linear Regression | GPU (CUDA) |
| 🎯 **XGBoost** | Gradient Boosting | GPU (`tree_method='gpu_hist'`) |
| ⚡ **LightGBM** | Gradient Boosting | GPU (`device='gpu'`) |
| 🧠 **IBM Granite TSFM** | Foundation Model | TinyTimeMixer |
| 🌳 **Sklearn RF** | Random Forest | CPU (fallback) |
| 📊 **Sklearn GB** | Gradient Boosting | CPU (fallback) |

**Selection Criteria:** Automatic best model selection based on MAE

</details>

#### 📈 Results & Performance:
- ✅ Multi-model comparison across 6-8 algorithms
- ✅ GPU acceleration: **10-50x speedup**
- ✅ Automated model selection pipeline
- ✅ Cross-validation with MAE/RMSE metrics

#### ⚠️ Limitations:
- ❌ Complex feature engineering pipeline
- ❌ Heavy GPU dependency
- ❌ TSFM integration incomplete
- ❌ Risk of overfitting with many features

---

### 🔗 Version 2: Causal Inference Approach

> **Focus:** Discover true causal relationships and provide explainable predictions

**📓 Notebook:** `time-series-forecasting-foresight-v2.ipynb`  
**🎯 Approach:** Causal Discovery + Neural Networks  
**⏱️ Development Phase:** Research & interpretability

#### ✨ Key Features:

<details>
<summary><b>🔍 Causal Structure Discovery</b> (Click to expand)</summary>

**Algorithms:**
- 🧪 **PC Algorithm** (Peter-Clark) for causal graph learning
- 🧠 **Domain Knowledge Integration** for energy systems
- 📊 **Bayesian Network Estimation**

**Causal Relationships Discovered:**
```
Temporal → Appliances → Energy Consumption

hour, day_of_week ──→ lights, AC ──→ meter_reading
rooms, area_sqft  ──→ appliances ──→ meter_reading
no_of_people      ──→ water_heater ─→ meter_reading
```

</details>

<details>
<summary><b>🧠 Causal Neural Network Architecture</b> (Click to expand)</summary>

```python
Input (Features)
    ↓
Feature Embedding (64 dims)
    ↓
Multi-Head Attention (4 heads)  # Focus on causal parents
    ↓
Causal Reasoning Layer (128 dims)
    ↓
Dropout (0.3)
    ↓
Prediction Layer (32 → 1)
```

**Special Features:**
- 🎯 Attention focuses on true causal parents
- 🔗 Causal weight projection
- 🛡️ Dropout regularization (0.2-0.3)

</details>

<details>
<summary><b>💡 Explainable AI Features</b> (Click to expand)</summary>

**Provides:**
- 📝 Natural language explanations
- 📊 Causal effect quantification
- 🔬 Intervention-based reasoning

**Example Explanation:**
> "Energy consumption is primarily driven by: air conditioning usage (strength: 0.85), time of day (peak hours, strength: 0.72), lighting load (19 units, strength: 0.68)"

</details>

#### 📈 Results & Performance:
- ✅ Interpretable predictions with causal reasoning
- ✅ Discovers hidden relationships in data
- ✅ Generates natural language explanations
- ✅ Focus on "why" rather than just "what"

#### ⚠️ Limitations:
- ❌ Causal discovery is computationally expensive
- ❌ Requires sufficient data for reliable inference
- ❌ Neural network may be overkill for simple patterns
- ❌ No direct comparison with V1 baselines

---

### 🧠 Version 3: IBM Granite TTM Foundation Model

> **Focus:** Production-ready solution leveraging pre-trained foundation models

**📓 Notebook:** `time-series-forecasting-foresight-v3.ipynb`  
**🎯 Approach:** Transfer Learning with Tiny Time Mixer  
**⏱️ Development Phase:** Production deployment

#### ✨ Key Features:

<details>
<summary><b>🎯 IBM Granite TTM Configuration</b> (Click to expand)</summary>

**Model Specifications:**
- 📏 **Context Length:** 512 timesteps
- 🔮 **Forecast Length:** 96 timesteps
- 📊 **Multi-Channel Support:** All building features
- 🏗️ **Architecture:** Tiny Time Mixer (TTM)

**Pre-trained Knowledge:**
- ✅ Trained on diverse time-series datasets
- ✅ Transfer learning from foundation model
- ✅ Fine-tuned for electrical consumption

</details>

<details>
<summary><b>🔧 Data Preprocessing</b> (Click to expand)</summary>

**Cleaning Steps:**
1. Removed columns with missing values: `inverter`, `area_in_sqft`
2. Unique `building_id` handling in metadata merge
3. Timestamp-based sorting for temporal consistency

**Multi-Channel Configuration:**
```python
{
    "timestamp_column": "timestamp",
    "id_columns": ["building_id"],
    "target_columns": ["meter_reading"],
    "static_categorical_columns": [region, appliances],
    "control_columns": [temporal, building_features]
}
```

</details>

<details>
<summary><b>⏱️ Time-Based Block Sampling</b> (Click to expand)</summary>

**Strategy:**
- 📦 **Block Size:** 512-1000 timesteps
- 📊 **Sample Ratio:** 1% train, 0.5% validation
- 🔗 **Preserves:** Temporal dependencies
- ✅ **Ensures:** Contiguous sequences

**Why Block Sampling?**
- Maintains temporal patterns
- Reduces training time
- Prevents data leakage

</details>

<details>
<summary><b>🎓 Fine-tuning Strategy</b> (Click to expand)</summary>

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| 🧊 **Frozen Backbone** | ✅ Yes | Preserve pre-trained knowledge |
| 📉 **Learning Rate** | 0.000298 | Optimized via lr_finder |
| 📦 **Batch Size** | 1024 | GPU memory optimized |
| 🔄 **Epochs** | 6 | With early stopping |
| ⏸️ **Early Stopping** | Patience=5 | Prevent overfitting |
| 🔧 **Optimizer** | AdamW | Weight decay regularization |
| 📈 **Scheduler** | OneCycleLR | Dynamic learning rate |

</details>

<details>
<summary><b>🛡️ Robust Prediction Pipeline</b> (Click to expand)</summary>

**Handles Edge Cases:**
- ⚠️ Buildings with <512 history → Zero-padding
- 📊 Min-max normalization per building
- 🔄 Fallback predictions for failures
- ✅ Ensures 100% prediction coverage

**Statistics:**
- ✅ Buildings with sufficient context (≥512)
- 🔧 Buildings requiring zero-padding (<512)
- ❌ Buildings with fallback predictions
- 📈 Total: 84,602 predictions generated

</details>

#### 📈 Results & Performance:
- ✅ **Transfer Learning:** Leverages pre-trained TTM knowledge
- ✅ **Multi-Channel:** Integrates all features naturally
- ✅ **Scalability:** GPU-efficient training
- ✅ **Production-Ready:** Structured, maintainable pipeline
- ✅ **Coverage:** 100% prediction coverage with fallbacks

#### 🎯 Advantages:
| Advantage | Description |
|-----------|-------------|
| 🚀 **Fast Training** | Frozen backbone reduces parameters |
| 🧠 **Pre-trained** | Benefits from foundation model knowledge |
| 🔧 **Low Maintenance** | Minimal feature engineering required |
| 📊 **Robust** | Handles variable-length histories |
| 🎯 **Accurate** | State-of-the-art time-series model |

#### ⚠️ Challenges Addressed:
- ✅ Buildings with insufficient history (<512)
- ✅ Missing prediction coverage
- ✅ Denormalization without full statistics
- ✅ Failed prediction handling with fallbacks

---

## 📊 Comparison: V1 vs V2 vs V3

<div align="center">

| Aspect | 📦 V1: Multi-Model | 🔗 V2: Causal | 🧠 V3: Foundation |
|--------|-------------------|---------------|-------------------|
| **Philosophy** | Ensemble many models | Discover causality | Transfer learning |
| **Complexity** | 🔴 High | 🟡 Medium | 🟢 Low |
| **Training Time** | 🟢 Fast (GPU) | 🔴 Slow | 🟢 Fast |
| **Interpretability** | 🔴 Low (black-box) | 🟢 High (causal) | 🟡 Medium |
| **Feature Engineering** | 🔴 Extensive manual | 🟢 Minimal | 🟢 Minimal |
| **GPU Required** | ⚠️ Yes (optimal) | ✅ No | ⚠️ Yes (recommended) |
| **Production Ready** | 🟡 Moderate | 🔴 Research-level | 🟢 Yes |
| **Best For** | 🏆 Competitions | 📚 Research | 🚀 Production |

</div>

---

## 🛠️ Technical Stack

### 📚 Libraries & Dependencies

<table>
<tr>
<th>Version</th>
<th>Core Libraries</th>
<th>ML Frameworks</th>
<th>Specialization</th>
</tr>
<tr>
<td><b>V1</b></td>
<td>
• pandas<br>
• numpy<br>
• scikit-learn
</td>
<td>
• XGBoost<br>
• LightGBM<br>
• RAPIDS cuML
</td>
<td>
• granite-tsfm<br>
• featuretools<br>
• feature_engine
</td>
</tr>
<tr>
<td><b>V2</b></td>
<td>
• pandas<br>
• numpy<br>
• scikit-learn
</td>
<td>
• PyTorch<br>
• NetworkX
</td>
<td>
• pgmpy<br>
• Bayesian Networks
</td>
</tr>
<tr>
<td><b>V3</b></td>
<td>
• pandas<br>
• numpy
</td>
<td>
• PyTorch<br>
• Transformers
</td>
<td>
• tsfm_public<br>
• IBM Granite TTM
</td>
</tr>
</table>

### 💻 Hardware Requirements

| Component | Minimum | Recommended | V3 Optimal |
|-----------|---------|-------------|------------|
| **GPU** | - | NVIDIA GTX 1060 | RTX 3090/A100 |
| **VRAM** | - | 6GB | 24GB+ |
| **RAM** | 8GB | 16GB | 32GB |
| **Storage** | 2GB | 5GB | 10GB |
| **CUDA** | - | 11.0+ | 11.8+ |

---

## 🚀 Quick Start Guide

### 📋 Prerequisites

<details>
<summary><b>V1: Multi-Model Ensemble</b></summary>

```bash
pip install "granite-tsfm[notebooks]==0.3.1"
pip install sktime featuretools feature_engine
pip install xgboost lightgbm
pip install scikit-learn pandas numpy
```

**For GPU acceleration (optional):**
```bash
# RAPIDS cuML (requires CUDA)
conda install -c rapidsai -c conda-forge -c nvidia \
    cuml=23.10 python=3.10 cudatoolkit=11.8
```

</details>

<details>
<summary><b>V2: Causal Inference</b></summary>

```bash
pip install pgmpy networkx
pip install torch torchvision
pip install pandas numpy scikit-learn
pip install matplotlib seaborn
```

</details>

<details>
<summary><b>V3: Foundation Model (Recommended)</b></summary>

```bash
pip install "tsfm_public[notebooks] @ git+https://github.com/ibm-granite/granite-tsfm.git@v0.2.18"
pip install torch torchvision
pip install transformers datasets
pip install pandas numpy
```

**GPU Setup:**
```bash
# Verify CUDA installation
python -c "import torch; print(torch.cuda.is_available())"
```

</details>

### ▶️ Execution Steps

1. **📂 Setup Data:**
   ```bash
   # Place all CSV files in project directory
   ls *.csv
   # Expected: train.csv, test.csv, metadata.csv, sample_submission.csv
   ```

2. **🔧 Update File Paths:**
   - Change `/kaggle/input/...` to your local paths
   - Update in all three notebooks

3. **🏃 Run Notebooks:**
   ```bash
   # Recommended order (optional)
   jupyter notebook time-series-forecasting-foresight-v1.ipynb
   jupyter notebook time-series-forecasting-foresight-v2.ipynb
   jupyter notebook time-series-forecasting-foresight-v3.ipynb
   ```

4. **📊 Generate Predictions:**
   - V1: `enhanced_submission.csv`
   - V2: `submission_causal.csv`
   - V3: `submission.csv`

---

## 📁 Project Structure

```
📁 Electrical Forecasting/
│
├── 📊 Data Files
│   ├── train.csv                    # 🔴 Training data (>50MB)
│   ├── test.csv                     # 📋 Test data (676K rows)
│   ├── metadata.csv                 # 🏢 Building metadata (96 buildings)
│   └── sample_submission.csv        # 📄 Submission format
│
├── 📓 Notebooks
│   ├── time-series-forecasting-foresight-v1.ipynb  # 📦 Multi-Model Ensemble
│   ├── time-series-forecasting-foresight-v2.ipynb  # 🔗 Causal Inference
│   └── time-series-forecasting-foresight-v3.ipynb  # 🧠 Foundation Model (TTM)
│
├── 📄 Documentation
│   └── README.md                    # 📖 This file
│
└── 📊 Output (Generated)
    ├── enhanced_submission.csv      # V1 predictions
    ├── submission_causal.csv        # V2 predictions
    └── submission.csv               # V3 predictions
```

---

## 💡 Key Learnings & Evolution

<div align="center">

### 🔄 Development Journey

```mermaid
graph TD
    A[Problem: Predict Energy Load] --> B[V1: Try Everything]
    B --> C[Too Many Features]
    C --> D[V2: Find True Causes]
    D --> E[Too Complex]
    E --> F[V3: Use SOTA Model]
    F --> G[Production Ready! ✨]
    
    style A fill:#ff9999
    style B fill:#99ccff
    style C fill:#ffcc99
    style D fill:#cc99ff
    style E fill:#ffcc99
    style F fill:#99ff99
    style G fill:#66ff66
```

</div>

### 🎯 V1 → V2: From Correlation to Causation

| Aspect | Problem in V1 | Solution in V2 |
|--------|---------------|----------------|
| 🔍 **Discovery** | Many features are correlated | Causal discovery finds true relationships |
| 🤔 **Understanding** | Black-box predictions | Explainable causal reasoning |
| ⚡ **Performance** | Fast but opaque | Slower but interpretable |

**Key Insight:** *Correlation ≠ Causation*  
Example: Ice cream sales correlate with drowning, but neither causes the other (summer causes both).

---

### 🎯 V2 → V3: From Custom to Foundation Models

| Aspect | Problem in V2 | Solution in V3 |
|--------|---------------|----------------|
| 🏗️ **Architecture** | Custom causal NN from scratch | Pre-trained foundation model |
| ⏱️ **Development** | Time-consuming implementation | Ready-to-use TTM model |
| 🎯 **Performance** | Limited by training data | Benefits from diverse pre-training |
| 🚀 **Deployment** | Research-level code | Production-ready pipeline |

**Key Insight:** *Don't reinvent the wheel - leverage pre-trained models*

---

### 📈 Overall Evolution Summary

<table>
<tr>
<th>Phase</th>
<th>Approach</th>
<th>Learning</th>
<th>Outcome</th>
</tr>
<tr>
<td><b>V1</b></td>
<td>🎯 Maximize accuracy</td>
<td>More features ≠ better model</td>
<td>Strong baseline, complex</td>
</tr>
<tr>
<td><b>V2</b></td>
<td>🔍 Understand causality</td>
<td>Interpretability matters</td>
<td>Explainable, slower</td>
</tr>
<tr>
<td><b>V3</b></td>
<td>🚀 Production ready</td>
<td>Foundation models are powerful</td>
<td>✅ Best balance</td>
</tr>
</table>

---

## 🔮 Future Improvements

### 🎯 Short-term Enhancements

- [ ] **Ensemble V1 + V3:** Combine traditional ML with TTM predictions
- [ ] **Hyperparameter Tuning:** Grid/random search for optimal parameters
- [ ] **Cross-Validation:** Implement proper time-series CV (e.g., TimeSeriesSplit)
- [ ] **Feature Selection:** Recursive feature elimination for V1
- [ ] **Error Analysis:** Deep dive into prediction failures

### 🚀 Advanced Features

- [ ] **🌤️ Weather Integration:** Add temperature, humidity, precipitation data
- [ ] **🏢 Hierarchical Forecasting:** Building → Region → Total
- [ ] **📊 Probabilistic Predictions:** Confidence intervals with quantile regression
- [ ] **🔔 Anomaly Detection:** Identify unusual consumption patterns
- [ ] **🔄 Online Learning:** Continuously update model with new data

### 🧪 Research Directions

- [ ] **🔗 Causal Attention TTM:** Integrate V2 causal insights into V3 architecture
- [ ] **📈 Multi-Task Learning:** Simultaneously predict multiple time horizons
- [ ] **🎭 Transfer Learning:** Pre-train on similar energy datasets
- [ ] **🧠 Neural Architecture Search:** AutoML for optimal model design
- [ ] **💡 Explainability:** SHAP/LIME for V1, attention visualization for V3

### ⚙️ Engineering Improvements

- [ ] **📦 Model Compression:** Quantization for faster inference
- [ ] **🐳 Dockerization:** Containerize for easy deployment
- [ ] **🔌 API Development:** REST API for real-time predictions
- [ ] **📊 Monitoring Dashboard:** Track model performance over time
- [ ] **⚡ Streaming Pipeline:** Process data in real-time with Kafka/Spark

---

## 📚 References & Resources

### 📖 Research Papers

- **Tiny Time Mixer (TTM):** [IBM Research](https://github.com/ibm-granite/granite-tsfm)
- **Causal Discovery:** PC Algorithm - Spirtes, Glymour, Scheines (2000)
- **Time-Series Forecasting:** [Forecasting: Principles and Practice](https://otexts.com/fpp3/)

### 🛠️ Tools & Libraries

- **IBM Granite TSFM:** [GitHub Repository](https://github.com/ibm-granite/granite-tsfm)
- **RAPIDS cuML:** [GPU-Accelerated ML](https://rapids.ai/)
- **pgmpy:** [Probabilistic Graphical Models](https://pgmpy.org/)
- **Featuretools:** [Automated Feature Engineering](https://www.featuretools.com/)

### 🎓 Learning Resources

- **Time-Series Analysis:** [Coursera - Sequences, Time Series and Prediction](https://www.coursera.org/learn/tensorflow-sequences-time-series-and-prediction)
- **Causal Inference:** [MIT 6.S897 Machine Learning for Healthcare](https://mlhc19mit.github.io/)
- **Foundation Models:** [Hugging Face Transformers](https://huggingface.co/docs/transformers/)

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🐛 **Report Bugs:** Open an issue with detailed information
2. 💡 **Suggest Features:** Share your ideas for improvements
3. 🔧 **Submit PRs:** Fix bugs or add new features
4. 📖 **Improve Docs:** Enhance README or add tutorials
5. ⭐ **Star the Repo:** Show your support!

---

## 📊 Results Summary

<div align="center">

### 🏆 Final Recommendations

| Use Case | Recommended Version | Rationale |
|----------|-------------------|-----------|
| 🏆 **Kaggle Competition** | V1 (Multi-Model) | Maximum accuracy, ensemble power |
| 📚 **Research Paper** | V2 (Causal) | Interpretable, novel approach |
| 🚀 **Production System** | V3 (TTM) | Maintainable, scalable, SOTA |
| 🎓 **Learning Project** | All versions | See evolution of techniques |

### ✨ Key Achievements

```
📊 Total Predictions: 84,602
🏢 Buildings Covered: 96
📈 Time Horizons: 96 hours
🎯 Prediction Target: Hourly meter readings
✅ Coverage: 100%
```

</div>
