
## Getting References
```python
data = VTA("spam.csv")
data.rename("v1", "category")
data.rename("v2", "text")
```

## Display distribution of spam/no spam
```python
col = data.get_column("category")
col.aggregate().count("spam_counts")
col.visualize("barchart", md_tag="spam_counts")
```

## Clean text
```python
text = data.get_column("text")
text.project().strip_html()
text.project().remove_urls()
text.project().remove_square_brackets()
text.project().remove_stopwords()
```

## Display word counts
```python
new_col = text.mutate().num_words()
data.visualize([new_col, "category"], "histogram")
```

## Now replace ham/spam with 0/1
```python
data.replace("category", "ham", 0)
data.replace("category", "spam", 1)
```

## Create and Add UDF
```python
def get_ngrams(corpus, n, g):
    vec = CountVectorizer(ngram_range=(g, g)).fit(corpus)
    bow = vec.transform(corpus)
    sum_words = bow.sum(axis=0)
    words_freq = [(word, int(sum_words[0, idx])) for word, idx in vec.vocabulary_.items()]
    words_freq =sorted(words_freq, key = lambda x: x[1], reverse=True)
    return dict(words_freq[:n])
data.add_udf(get_ngrams)
```

## Apply UDF
```python
text.apply_udf("get_ngrams", 10, 2, md_tag="ngrams")
text.visualize("barchart", md_tag="ngrams")
```

## Load and apply model
[Download model](https://drive.google.com/file/d/1NXX0Z6AtyHx4JJ0B9wTE1PspNN8iiHYa/view?usp=sharing)
```python
model = data.get_model("sms_spam.h5")
model.predict("text")
```