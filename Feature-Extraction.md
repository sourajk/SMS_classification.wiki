Words are extracted from the text message using suitable text extraction techniques after standard pre-processing. The technique that is used for feature extraction is Term Frequency-Inverse Document Frequency(TF-IDF). It is a weighting method that reflects how important a word is to a document in a collection or corpus.

The features used :

1) Address - Messages with addresses containing phone number are usually Personal, whereas ones with Addresses such as AX-AIR, JM-REG, etc usually belong to other categories.

2) Date - This field is used to determine when the message was sent and at what time, messages received at particular times of the day can tell what category they fall under.

3) Contact - The contact name can be used to determine if a message is personal or not, as most messages from saved contacts tend to be personal.

4) Message Body - The words that constitute the content of the message are features. The words are assigned weights depending on the number of times they occur in the messages. Words with higher weights are considered as important features for the particular category of message.

Term Frequency - Inverse Document Frequency:
This statistical algorithm is intended to reflect how important a word is to a document in a collection or corpus. In the current solution Tf-idf is used as a weighting factor. The tf-idf value increases proportionally to the number of times a word appears in the document, but is often offset by the frequency of the word in the corpus, which helps to adjust for the fact that some words appear more frequently in general.

1.Find the term frequency – number of times the term t occurs in the document tf(t,d).

2.Find the Inverse document frequency-the measure of whether the term is common or rare across all documents idf(t,D) = log(N/(d->D;t->d)) where D is total no. of documents , t is the term and d is the given document.

3.Calculate Tf-Idf as tf(t,d) * idf(t,D).

