# Tiny LLM Story Dataset

A high-quality story-based training dataset optimized for 50M parameter language models.

## Dataset Specifications
- **Total Tokens**: 1M+ 
- **Vocabulary**: 20K+ unique words
- **Format**: Simple English, short sentences
- **Deduplication**: Automatic duplicate removal
- **Stories**: Diverse narratives with natural language patterns

## Usage

```python
from datasets import load_dataset

# Load the dataset
dataset = load_dataset('csv', data_files='stories_dataset.csv')
```

## Files
- `stories_dataset.csv`: Complete training dataset with stories
- `vocabulary.txt`: Unique vocabulary list (20K+ words)
- `dataset_stats.json`: Statistics and metadata

---
Generated for optimal small model training.
