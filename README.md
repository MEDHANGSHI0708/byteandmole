# 🧪 ByteAndMole - Advanced Molecular Prediction System

A comprehensive system for chemical reaction prediction, molecular analysis, and drug discovery using state-of-the-art AI/ML techniques.

## 🎯 Features

### 🔬 Core Capabilities
- **Forward Reaction Prediction**: Seq2seq/Transformer models for product prediction (targeting 97.5% accuracy like ReactionT5)
- **Retrosynthesis**: Backward prediction of reactants from products 
- **Yield/Performance Regression**: Predict reaction success rates and yields
- **Reaction Classification**: Categorize reactions by mechanism and conditions
- **Atom Mapping**: Highlight reaction centers and bond changes using attention
- **Physically Constrained Prediction**: Ensure mass/electron conservation
- **Reaction Generation**: Generate novel synthetic pathways
- **Similarity Search**: Find related reactions using molecular fingerprints

### 🧬 Molecular Analysis
- **3D Visualization**: Interactive molecular structures with py3Dmol and NGLView
- **Descriptor Calculation**: 200+ molecular descriptors using Mordred
- **Fingerprint Analysis**: Various molecular fingerprints for similarity analysis
- **Chemical Space Exploration**: UMAP projections of chemical space

### 🤖 AI/ML Models
- **Graph Neural Networks**: PyTorch Geometric and DGL implementations
- **Transformer Models**: Fine-tuned T5 and BERT for chemical reactions
- **Ensemble Methods**: Random Forest and gradient boosting models
- **Deep Learning**: Custom PyTorch architectures for chemical prediction

## 📁 Project Structure

```
byteandmole/
├── data/                   # Datasets and processed data
├── models/                 # Trained models and checkpoints
├── notebooks/             # Jupyter notebooks for analysis
│   └── Moleculepred.ipynb # Main analysis notebook
├── src/                   # Source code modules
├── tests/                 # Unit tests
├── web_app/              # Streamlit/FastAPI web interface
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## 🚀 Quick Start

### Installation
```bash
# Clone repository
git clone https://github.com/your-username/byteandmole.git
cd byteandmole

# Install dependencies
pip install -r requirements.txt
```

### Usage
```python
# Import libraries
from rdkit import Chem
import py3Dmol
import torch
from transformers import T5ForConditionalGeneration

# Load and visualize molecules
mol = Chem.MolFromSmiles("CCO")  # Ethanol
# ... run prediction models
```

## 📊 Performance Targets

- **Forward Prediction**: >95% top-1 accuracy
- **Retrosynthesis**: >70% accuracy  
- **Yield Prediction**: R² > 0.90
- **Reaction Classification**: >90% accuracy

## 🛠️ Technology Stack

- **Chemistry**: RDKit, ChemPy, PubChemPy, Mordred
- **ML/DL**: PyTorch, Transformers, Scikit-learn
- **Graph Networks**: PyTorch Geometric, DGL  
- **Visualization**: py3Dmol, NGLView, Plotly, Bokeh
- **Web Framework**: FastAPI, Streamlit, Gradio
- **Data Science**: Pandas, NumPy, Matplotlib, Seaborn

## 📖 Documentation

See the `notebooks/` directory for detailed examples and tutorials.

## 🤝 Contributing

Contributions welcome! Please see CONTRIBUTING.md for guidelines.

## 📄 License

MIT License - see LICENSE file for details.