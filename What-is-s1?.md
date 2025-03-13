## Notes on s1

The following is a précis of [the
paper](https://arxiv.org/abs/2501.19393).

### Broad outline

1. Take some existing open-weight, not too large, non–chain-of-thought
   model.
   
2. Curate a small-ish dataset of questions in a particular domain, for
   which chain-of-thought models are state of the art. 
   
3. Get a large, (open!) chain-of-thought model to provide both answers
   and the stream of thought to all the questions. 
   
4. Fine-tune the model in (1) on this prompt/reasoning pairs.

5. Profit.

### Details



