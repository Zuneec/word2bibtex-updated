# word2bibtex

A Python utility to convert Microsoft Word Sources.xml to BibTeX-compatible format.

## About

This script converts Microsoft Word's bibliography sources (stored in `Sources.xml`) to a standard BibTeX `.bib` file that can be used with LaTeX and other citation management systems.

**Original Author:** TIGRESS Collaboration (<https://github.com/TIGRESS-Collaboration/word2bibtex>)

**Python 3 Compatible:** Updated for modern Python versions
**Direct .bib file output:** Automatically creates wordSources.bib instead of requiring output redirection

## Features

- Converts Word Sources.xml to BibTeX format
- Handles various source types (articles, books, websites, etc.)
- Processes author names and corporate authors
- Automatically creates `wordSources.bib` output file
- Python 3 compatible (upgraded from original Python 2.7)

## Requirements

- Python 3.6+
- lxml (`pip install lxml`)

## Installation

1. Install the required dependency:

   ```bash
   pip install lxml
   ```

## Usage

### For Non-Coders

1. **Export your Sources.xml from Microsoft Word:**
   - **Option 1:** In Word, go to `References` → `Manage Sources` → `Export` → `Save As` and save as `Sources.xml`
   - **Option 2:** Direct access from Word's bibliography folder: `C:\Users\{username}\AppData\Roaming\Microsoft\Bibliography\Sources.xml`
   - Place the `Sources.xml` file in the same folder as `word2bibtex.py`

2. **Run the conversion:**
   - Open a command prompt/terminal
   - Navigate to the folder containing the files
   - Run: `python word2bibtex.py`

3. **Get your BibTeX file:**
   - The script will create `wordSources.bib` in the same folder
   - This file contains all your sources in BibTeX format
   - You can now use this file with LaTeX, Overleaf, or other citation managers

### For Developers

```bash
# Install dependency
pip install lxml

# Run the script
python word2bibtex.py

# Output will be saved as wordSources.bib
```

## Input Format

The script expects a `Sources.xml` file exported from Microsoft Word. This file contains Word's bibliography database.

## Output Format

The script generates a `wordSources.bib` file with standard BibTeX entries like:

```bibtex
@article{AuthorYear,
  title = {Article Title},
  author = {Author Name},
  journal = {Journal Name},
  year = {2023},
  volume = {1},
  pages = {1-10}
}
```

## Supported Source Types

- Journal Articles
- Books
- Book Sections
- Conference Proceedings
- Websites/Internet Sources
- Reports
- Miscellaneous sources

## Troubleshooting

- **"Sources.xml not found"**: Make sure the Sources.xml file is in the same directory as the script
- **"ModuleNotFoundError: No module named 'lxml'"**: Install lxml with `pip install lxml`
- **Unicode errors**: The script now uses UTF-8 encoding to handle special characters

## License

This project is based on the original work by the TIGRESS Collaboration and maintains the same open-source philosophy.

