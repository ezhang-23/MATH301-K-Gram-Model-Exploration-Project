# Comparative Analysis of Colloquial and Formal Language on K-gram Model output

## Project Overview
This project investigates linguistic differences amongst k-gram model output given 2 types of training data. The first dataset mimicking colloquial language and the second representing formal writing/speech. The broader goal is to examine what impact does training data impact language generation within simple language models. Additionally, this project also analyzes the impact of model complexity on quality of model output.

## Research Objectives
1. Investigate the difference in sentence generation for models trained on formal English and colloquial English.
2. Examine the impact of adding Laplace smoothing on the quality of K-gram model sentence generation

## Datasets
- Open Subtitles: Contains character subtitles from movies and shows. This dataset mimics everyday conversational english
- Brown Corpus: Contains scholarly text ranging from news articles to academic text to government documents. This dataset represents formal English text.

## Methodology
1. Data Collection and processing
2. Developing K-gram Model classes/functions
3. Training Baseline model and Smoothing model using both datasets
4. Sentence generation
5. Linguistics evaluation and model comparison analysis

## Results 
Model comparison: While both models were able to generate sentences for certain common sentence starting words, we saw when we began using random contexts the baseline model failed to produce outputs while the smoothing model was still able to produce sentences. 

Linguistic evaluation: We see that the training data did impact sentence generation. The formal English model produced longer sentences (19 vs 5 words), slightly less grammar errors per sentence (1.92 vs 1.48), and a greater proportion of proper words (0.18% vs 0%). 

## Conclusion
Model comparison: From this analysis we see that the even incorporating add-1 smoothing to a trigram language model broadens the scope of contexts for which the model can generate sentences. This reveals that smoothing, like expected, increases the scope of language models. 

Linguistic evaluation: We see that the training data used indeed does impact the language model's generated sentences. For instance, the formal English model mimicked the style and structure of texts commonly seen in academic or government writing. Conversely, the topic and structure of the colloquial English model's sentences were similar to conversational language we may speak everyday. 

## Limitations and future work
First, we could experiment with different values of K. Throughout this project, we only used trigram models.
Increasing K would allow our models to consider more previous words, which could potentially help them generate sentences that make more sense. However, this could also make it more difficult to find matching contexts in the training data.
We could also explore different smoothing methods to see if there are better ways of handling unfamiliar word combinations.
Another improvement would be to control the sizes of our training datasets.
Since our colloquial dataset was much larger than our formal English dataset, it is difficult to determine how much of the difference in our results was caused by the type of data rather than the amount of data.
We could address this by training both models on datasets of equal size.

## Contributors
Eric Zhang
Kreekor Karaguzian

## References

Open Subtitles Dataset: https://huggingface.co/datasets/suolyer/pile_opensubtitles

Brown Corpus: https://www.nltk.org/book/ch02.html

Speech and Language Processing (3rd edition draft): https://web.stanford.edu/~jurafsky/slp3/

NLTK Package: https://www.nltk.org/api/nltk.lm.html?utm_source=chatgpt.com

Language Tool Package: https://language-tool-python.readthedocs.io/en/latest/references/examples.html#basic-usage


