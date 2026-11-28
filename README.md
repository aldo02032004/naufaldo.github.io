# Notebook collection

Smaller notebooks from my media-monitoring work on Indonesian news and social media. Each one opens in Google Colab with one click. The larger projects, such as [SQL for claim fraud and risk](https://github.com/aldo02032004/sql-claim-fraud-risk), each have their own repository; they are listed on my [GitHub profile](https://github.com/aldo02032004).

| Notebook | What it does | Main libraries | Open |
|---|---|---|---|
| [Daily report](daily_report.ipynb) | Turns one day's monitoring export into a report. For politics, it draws a keyword treemap with a topic and headline per tile written by a local LLM, plus author sentiment. For environment, it draws an issue map with issue and island bars. | pandas, `great` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aldo02032004/naufaldo.github.io/blob/main/daily_report.ipynb) |
| [Weekly visualization](weekly_visualization_great_example.ipynb) | Builds the weekly charts with helpers from the shared `great` package instead of code pasted into each notebook | pandas, `great` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aldo02032004/naufaldo.github.io/blob/main/weekly_visualization_great_example.ipynb) |
| [Word cloud](wordcloud_visualization.ipynb) | Draws one word cloud per sentiment from the terms most distinctive to it (TF-IDF), after dropping retweet duplicates, news copy, slang and stopwords | `great` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aldo02032004/naufaldo.github.io/blob/main/wordcloud_visualization.ipynb) |
| [Figurative language classification](figurative_language_classification_ml.ipynb) | Classifies figurative language (sarcasm, irony, hyperbole) in Indonesian text, comparing a linear SVM with a fine-tuned IndoBERT | scikit-learn, Transformers, PyTorch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aldo02032004/naufaldo.github.io/blob/main/figurative_language_classification_ml.ipynb) |

`great` is the shared helper package from [GREAT-Tools](https://github.com/azmkto/GREAT-Tools). The daily, weekly and word cloud notebooks install it in their first cell.
