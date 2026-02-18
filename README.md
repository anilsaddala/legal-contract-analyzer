# Legal Contract Analyzer 🤖⚖️

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Transformers](https://img.shields.io/badge/🤗-Transformers-yellow)
![License](https://img.shields.io/badge/License-MIT-green)
![GitHub](https://img.shields.io/github/stars/anilsaddala/legal-contract-analyzer?style=social)

AI-powered system for automated legal contract analysis using fine-tuned BERT models.

## 📊 Model Performance

| Model | Accuracy | F1 Score | Precision | Recall |
|-------|----------|----------|-----------|---------|
| Clause Classification | 100% | 100% | 100% | 100% |
| Risk Detection | 94% | 91% | 88% | 94% |

## 📁 Clause Categories

The model classifies clauses into 10 categories:
- Confidentiality
- Indemnification
- Termination
- Governing Law
- Force Majeure
- Limitation of Liability
- Warranty
- Payment Terms
- Assignment
- Dispute Resolution

## 🚀 Quick Start

### Installation
```bash
# Clone the repository
git clone https://github.com/anilsaddala/legal-contract-analyzer.git
cd legal-contract-analyzer

# Install Git LFS (for large model files)
git lfs install
git lfs pull

# Install dependencies
pip install torch transformers
