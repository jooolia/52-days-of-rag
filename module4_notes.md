# Module 4

Transformer architechture comes from the 2017 paper "Attention is all you need"

encoder-decoder models- encoder would process the original text to develop understanding and then decoder would generate a new version in a different langugage based on the deep understanding. 

Most LLMs now only used a decoder-only model. ChatGPT etc are decoder-only models. 
o

encoders are contained in embedding models. 

Attention is a calculation the LLM does whenever it reads text. In training, its weights get adjusted. When I use the model, the weights are fixed and attention just runs.

- many different attention heads capture different things or features about the word in question.

So going through
- Prompt is split into tokens. then each token is assigned an initial dense vector representation which is like a guess of it's meaning. Then each token gets a positional vector in the prompt. These vectors are then sent for processing.
- First the attention mechanism. Each token is considered alongside every other token in the prompt. So each token is considered to see which other tokens have the largest impact on the meaning.  "once a token has weighed the other tokens, it absorbs information from them and changes its own vector."

- - Attention score = "does this word have the features I'm looking for?" (my query · its key)
- Higher score → bigger share of that word's information mixed into my vector
- What counts as a "feature" was learned in training. When I use the model, those rules are fixed
- Context comes from which words are actually in the sentence: same rules, different words, different meaning. So meaning for attention "it" is looking for certain features like is a word singular, a thing, a subject etc and other words will get a relevance score based on that. 

- <img width="726" height="572" alt="image" src="https://github.com/user-attachments/assets/c1d1cb05-cb2b-449c-8f87-4ff212f75a67" />

Attention: each token scores every earlier token by relevance (query · key), turns the scores into weights, and updates its own vector with a weighted mix of the others' information. A token's vector goes from generic ("it") to context-specific ("it = the job"). Many layers and heads repeat this, building meaning step by step.

Smaller models can use 8-16 attention heads, but larger ones can use over 100. 

The there is a feed forward part where based on the token's original embedding, position and attention it assigns updated vector embeddings for each token. (like a second guess). Most LLMs do this iteration 8 to 64 times. Then it is ready to start generating. 

choose probable tokens most often. 

greedy decoding - telling the llm to  not make a random choice but actually pick the token with the highest probability, so llm is deterministic. but the downside is that the text will feel "predictable" or stilted. It can also get stuck producing the same sequence of words over and over again. 

temperature - this changes the shape of an llm's probability distribution. the defautl temperature of 1 gives you the original distribution. Lower temperatrure gives a spikier distribution where only the most likely tokens are generated and have high probabilities. And with above 1 the distributions get flatter. temperature of 0 is greedy decoding. If temperature is too high it will just generate nonsense. 

top k sampling - choose only among top k most likely tokens.

top p sampling - choose only among those with a p greater than the value. for example 85%. this can be more dynamic than top k as there can be different numbers of tokens that meet the cut-off. 

repetition penalty - decreases the probability score of words that have already appeared.

logit biasing - increase or decrease the probability of specific tokens. for example biasing down profanity

f(**d) turns a dictionary d into key=value arguments. In a function definition, def f(**kwargs) collects extra arguments into a dictionary







