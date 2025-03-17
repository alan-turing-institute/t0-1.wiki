This page is a set of ideas for use-cases for “AI in government,”
where “AI” is taken to be broader than chatbots.

## A. “Small models, running locally”

### 1. Summarisation

The task is to produce a _précis_ of a long document on a topic
aligned to the Department. We fine tune (unsupervised) a general model
on a corpus of documents from this department (eg, whatever is in its
KM system?).

### 2. Department-specific RAG

The task is to find material from the department's KM system. We
fine-tune (unsupervised) a general model on this corpus. Also tokenise
the corpus. Then, in response to a query, a subset of the corpus is
returned (through "the usual document retrieval process", however that
works) and incorporated into the context of the query to the LLM.


## B. Not necessarily small models

### 1. Translate unstructured GP records to structured

Make SNOMED (?) structured records from unstructured GP patient
records. Challenge here is (a) getting hold of GP records; and perhaps
as importantly (b) figuring out how to evaluate the result.

### 2. Provide explanation of the result of a statistical inference

I [JG] do not see how this one is supposed to work. One proposed
option is something around an existing model for predicting hospital
readmissions. 
