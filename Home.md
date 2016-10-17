Welcome to the Information-Retrieval-Project wiki!

In this project, I aimed to use k-mean classification method to classify some scripts.
to achieve this goal, I need to represent the document(scripts) as a vector of words(associated with their numbers -as a vector of word counts)

1. I need to tokenize the documents to extract the words- for this purpose I use nltk library
2. I need to Count up the number of times each word appears in the document. (I calculate the tf/idf for each word)
   Also I should exclude extremely common words (aka "stopwords") like "the", "a", etc.
3. I must Choose a set of "feature" words that will be included in my vector. 
   for this step I select feature words based on the classes that I have. 


