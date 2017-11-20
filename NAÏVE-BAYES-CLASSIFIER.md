The Naïve Bayes algorithm is a Probabilistic classification algorithm based on Bayes theorem that assumes all the attributes are conditionally and mutually independent for the given value. This is a simple technique for assigning class labels to problem instances represented as feature vectors where the labels are drawn from a finite set.

Features are individual measurable properties of a phenomenon being observed. The reasons for choosingNaïve Bayes Classifier are:

* Commonly used in text classification
* Uses bag of words as features
* Popular and verified statistical technique for e-mail classification
* Low rate of false positive

Algorithm used to find the likeliness of a SMS falling in one of the four categories:

1. Occurrences of Xij, Where Xij refers to the occurrence of each ith word for every jth category.

2. Compute Di as Xi1+Xi2+…+Xi4

3. Compute the 2 dimensional array likelinessij as Xij/Di

4. Compute probability of SMS being in a given category p(x|j)=pj*(product of likelinessij for every word j).

5. The category with the highest probability is chosen as the predicted category.


Result : 87.58% accuracy.
