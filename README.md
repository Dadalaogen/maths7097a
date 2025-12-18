# Emotional Geography in 'Around the World in 80 Days': A Computational Analysis

## Repository: MATHS7097 Final Project

This repository contains the final project for MATHS7097, performing a comprehensive computational sentiment analysis of Jules Verne's "Around the World in 80 Days."

## Project Structure

```
maths7097/
│
├── 180-final.rmd          # Main R Markdown analysis file
├── around_world_80_days.csv   # Novel text data (37 chapters)
├── README.md              # This file
```

## Overview

This project explores the emotional geography of Phileas Fogg's 80-day journey using advanced NLP techniques and sentiment analysis methods. We track 15 major locations throughout the novel and analyze how emotional tone varies across different geographical contexts, chapters, and narrative elements.

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/Dadalaogen/maths7097.git
cd maths7097
```

1. Open R/RStudio and install required packages:

```r
# Core packages
install.packages(c("tidyverse", "tidytext", "ggplot2", "knitr", "kableExtra"))

# Additional packages
install.packages(c("textdata", "ggcorrplot", "zoo", "lexicon", "quanteda"))
```

1. Render the analysis:

```r
rmarkdown::render("180-final.rmd")
```

## Data Requirements

The analysis requires `around_world_80_days.csv` with the following structure:

- `chapter`: Chapter number (1-37)
- `text`: Full text content of each chapter
- `X`: Index column (optional, will be removed during processing)

## Analysis Components

### 1. **Data Loading & Exploration**

- Summary statistics of the novel
- Chapter length distribution visualization

### 2. **Location Extraction**

- Identifies 15 major locations from Fogg's route
- Tracks location mentions across all chapters
- Creates location frequency analysis

### 3. **Multi-Method Sentiment Analysis**

- **Traditional Lexicon-Based**: AFINN, Bing, NRC comparison
- **Contextual Analysis**: Incorporates negation, intensifiers, diminishers
- **N-gram Patterns**: Bigram and trigram sentiment patterns
- **Ensemble Method**: Weighted combination of all approaches

### 4. **Emotional Geography Visualization**

- Heatmap of sentiment across locations and chapters
- Journey arc showing emotional progression
- Continental sentiment comparison

### 5. **Advanced Analyses**

- **Aspect-Based Sentiment**: Location-specific emotional analysis
- **Sentiment Shift Detection**: Identifies dramatic emotional changes within chapters
- **Character Analysis**: Sentiment associated with main characters
- **TF-IDF**: Unique keywords for each chapter

## Key Features

### Sentiment Methods Comparison

| Method      | Description                   | Weight in Ensemble |
| ----------- | ----------------------------- | ------------------ |
| Traditional | Direct lexicon matching       | 40%                |
| Contextual  | Linguistic feature adjustment | 50%                |
| N-gram      | Multi-word pattern detection  | 10%                |

### Location Analysis

The 15 major locations tracked throughout the journey:

- **Europe**: London, Paris, Turin, Brindisi, Liverpool
- **Africa**: Suez, Aden
- **Asia**: Bombay, Calcutta, Singapore, Hong Kong, Shanghai, Yokohama
- **Americas**: San Francisco, New York

### Linguistic Features

The contextual analysis incorporates:

- **Negation words**: 12 patterns (not, never, neither, etc.)
- **Intensifiers**: 13 amplifiers (very, extremely, incredibly, etc.)
- **Diminishers**: 9 downtoners (slightly, somewhat, fairly, etc.)
- **Adversatives**: 10 conjunctions (but, however, although, etc.)

## Output

The analysis generates:

1. **PDF Report** (`180-final.pdf`): Complete analysis with all visualizations
2. **Statistical Tables**: Coverage analysis, location sentiments, character analysis
3. **Visualizations**: 10+ publication-ready plots including:
   - Chapter sentiment timeline
   - Emotional geography heatmap
   - Journey progression arc
   - Continental comparison
   - Character sentiment analysis

## Key Findings

The analysis reveals:

- Overall journey sentiment score and trend
- Emotional patterns across geographical regions
- Dramatic sentiment shifts in specific chapters
- Character-specific emotional associations
- Unique thematic keywords per chapter (TF-IDF)

## Technical Details

### R Session Requirements

- **R Version**: 4.0.0+
- **RStudio**: Recommended for interactive execution
- **Memory**: ~2GB RAM for full analysis

### Package Versions

The analysis was developed using:

```r
tidyverse 2.0.0
tidytext 0.4.1
quanteda 3.3.1
lexicon 1.2.1
```

## Customization

### Modify Location List

Edit line ~95 in `180-final.rmd`:

```r
major_locations <- c("Your", "Custom", "Locations")
```

### Change Sentiment Lexicon

Modify the lexicon selection (default: AFINN):

```r
# Options: "afinn", "bing", "nrc"
sentiment_lexicon <- get_sentiments("your_choice")
```

### Adjust Ensemble Weights

Edit the ensemble function weights (line ~1050):

```r
# Default: Traditional 40%, Contextual 50%, N-gram 10%
ensemble_score <- 0.4 * traditional + 0.5 * contextual + 0.1 * (ngram_score * 5)
```

## Troubleshooting

### Common Issues

1. **Missing packages**: Install all required packages listed above
2. **Data file not found**: Ensure `around_world_80_days.csv` is in the project directory
3. **PDF generation fails**: Check LaTeX installation for PDF output
4. **Memory issues**: Consider processing chapters in batches

## Author

- **GitHub**: [@Dadalaogen](https://github.com/Dadalaogen)

## License

This project is available for educational purposes. Please cite appropriately if used in academic work.

## Citation

```bibtex
@misc{maths7097_emotional_geography,
  author = {Dadalaogen},
  title = {Emotional Geography in 'Around the World in 80 Days': A Computational Analysis},
  year = {2024},
  publisher = {GitHub},
  url = {https://github.com/Dadalaogen/maths7097}
}
```

## Acknowledgments

- Text sourced from Project Gutenberg
- Sentiment lexicons from tidytext and lexicon R packages
- Course instruction and guidance from MATHS7097 teaching staff