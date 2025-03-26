## Terminology

- **Base model**: The (not so large) model that will be fine-tuned to
  try to emulate a reasoning model. Options for the base model include
  Qwen2.5-32B-Instruct (the one used in the s1 paper), 
  
- **Level 1 model**: The result of fine-tuning the base model on some
  chain-of-thought data. Examples include s1-32B (the one from the paper).

- **Example-generating model**: The model we use to generate question/answer pair examples for training. (Not used by s1.)

- **Reasoning model**: The model we use to generate chain-of-thought sequences given the questions in the example. (For example, Deepseek-r1.)

- **Evaluation model**: The model we use to evaluate the answers of the Level 1 model on the questions from the Example-generating model.