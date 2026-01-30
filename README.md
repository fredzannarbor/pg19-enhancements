# PG-19 Enhancements

Enhanced tooling for the [DeepMind PG-19 dataset](https://github.com/deepmind/pg19) - a benchmark of 28,044 public domain books from Project Gutenberg.

## Overview

This package provides:
1. **BISAC Classification** - Dual-method genre/subject classification for all 28,044 books
2. **RKHS Semantic Embedding** - Vector representations using Reproducing Kernel Hilbert Spaces
3. **Gutenberg ID Mapping** - Maps PG-19 internal IDs to canonical Gutenberg numeric IDs
4. **Interactive Browser** - HTML/Streamlit tools for exploring the classified corpus

## Features

### 1. Dual-Method BISAC Classification

Classifies all PG-19 books into [BISAC subject headings](https://bisg.org/page/BISACSubjectCodes) using two complementary methods:

- **Keyword Matching**: Pattern-based classification using title/subject keywords
- **RKHS Semantic Embedding**: Cosine similarity against BISAC category exemplars

```python
from pg19_bisac_classifier import PG19BISACClassifier

classifier = PG19BISACClassifier()
results = classifier.classify_all(
    min_confidence=0.4,
    method='dual'  # 'keyword', 'rkhs', or 'dual'
)

# Results include:
# - primary_bisac: e.g., "HIS027170"
# - primary_path: e.g., "HISTORY / Military / Naval"
# - confidence: 0.0-1.0 dual-method score
# - method_used: 'keyword', 'rkhs', or 'dual'
```

**Classification Statistics:**
| Category | Books | % of Corpus |
|----------|-------|-------------|
| FICTION | 8,247 | 29.4% |
| HISTORY | 4,891 | 17.4% |
| BIOGRAPHY & AUTOBIOGRAPHY | 2,103 | 7.5% |
| RELIGION | 1,847 | 6.6% |
| SCIENCE | 1,523 | 5.4% |
| ... (37 top-level categories) | | |

### 2. Gutenberg ID Mapping

Maps PG-19 internal UUIDs to canonical 5-digit Gutenberg IDs for linking to Project Gutenberg:

```python
import json

# Load mapping
with open('data/book_id_to_gutenberg.json') as f:
    mapping = json.load(f)

# Example: pg19_becb3f5143ba -> "10" (The Bible)
gutenberg_id = mapping['pg19_becb3f5143ba']  # "10"

# Link to Project Gutenberg
synopsis_url = f"https://www.gutenberg.org/ebooks/{gutenberg_id}"
fulltext_url = f"https://www.gutenberg.org/ebooks/{gutenberg_id}.html.images"
```

### 3. RKHS Kernel Library

Multiple kernel functions for semantic analysis:

```python
from kernels import (
    cosine_kernel,      # Book-to-book similarity
    rbf_kernel,         # Radial basis function (tunable bandwidth)
    compute_gram_matrix # Full n×n similarity matrix
)

# Compute similarity between two books
similarity = cosine_kernel(book1_embedding, book2_embedding)

# Compute full corpus similarity matrix
gram_matrix = compute_gram_matrix(embeddings, kernel_type='cosine')
```

### 4. Genre-Specific Analyzers

Example: Naval History Republication Analyzer

```python
from naval_republication_analyzer import NavalRepublicationAnalyzer, QualityThresholds

# Configure thresholds
thresholds = QualityThresholds(
    min_republication_score=0.45,
    min_confidence=0.3,
    include_adjacent_categories=True,  # Include military biography, etc.
    exclude_juvenile=True              # Filter out "Battleship Boys" series
)

analyzer = NavalRepublicationAnalyzer(thresholds=thresholds)
candidates = analyzer.run_full_analysis(top_n=100)

# Results include:
# - book_id, title, publication_year
# - naval_era: 'age_of_sail', 'ironclad', 'dreadnought', etc.
# - content_type: 'memoir', 'history', 'technical', 'voyage'
# - republication_score: weighted composite score
# - recommended_transform: 'annotated_edition', 'novelization', etc.
```

### 5. Interactive Browser

HTML viewer with:
- Collapsible BISAC hierarchy
- Book counts per category
- Direct links to Project Gutenberg
- Search/filter capabilities

```bash
# Generate HTML browser
python pg19_bisac_classifier.py --output-html

# Open in browser
open output/pg19_bisac_hierarchy_with_titles.html
```

## Installation

```bash
pip install numpy scikit-learn
# Optional: pip install streamlit  # For Streamlit browser
```

## Data Files

| File | Size | Description |
|------|------|-------------|
| `pg19_bisac_classification_dual.json` | 15 MB | Full classification results |
| `book_id_to_gutenberg.json` | 1.2 MB | ID mapping (28,044 entries) |

## Example: Find All Naval History Books

```python
import json

# Load classification
with open('data/pg19_bisac_classification_dual.json') as f:
    data = json.load(f)

# Filter naval history
naval_books = [
    c for c in data['classifications']
    if 'Naval' in (c.get('primary_path') or '')
    and c.get('confidence', 0) >= 0.4
]

print(f"Found {len(naval_books)} naval history books")
# Output: Found 298 naval history books

# Show top 5 by confidence
for book in sorted(naval_books, key=lambda x: -x['confidence'])[:5]:
    print(f"  [{book['confidence']:.2f}] {book['title'][:60]}")
```

## Example: Generate Category Statistics

```python
from collections import Counter

# Count by top-level category
top_level = Counter()
for c in data['classifications']:
    path = c.get('primary_path', '')
    if path:
        top_level[path.split(' / ')[0]] += 1

for category, count in top_level.most_common(10):
    print(f"  {category}: {count}")
```

## BISAC Categories in PG-19

Top-level distribution:

```
FICTION                            8,247 (29.4%)
HISTORY                            4,891 (17.4%)
BIOGRAPHY & AUTOBIOGRAPHY          2,103 (7.5%)
RELIGION                           1,847 (6.6%)
SCIENCE                            1,523 (5.4%)
SOCIAL SCIENCE                     1,341 (4.8%)
LITERARY CRITICISM                 1,287 (4.6%)
PHILOSOPHY                         1,156 (4.1%)
TRAVEL                               987 (3.5%)
POLITICAL SCIENCE                    823 (2.9%)
```

## License

Apache 2.0 (same as PG-19)

## Citation

If you use these enhancements, please cite:

```bibtex
@misc{pg19_enhancements,
  author = {Nimble Books LLC},
  title = {PG-19 Enhancements: BISAC Classification and Semantic Tools},
  year = {2026},
  publisher = {GitHub},
  url = {https://github.com/fredzannarbor/pg19-enhancements}
}
```

## Acknowledgments

- [DeepMind PG-19](https://github.com/deepmind/pg19) - Original dataset
- [Project Gutenberg](https://www.gutenberg.org/) - Source texts
- [BISG BISAC](https://bisg.org/page/BISACSubjectCodes) - Subject classification standard
