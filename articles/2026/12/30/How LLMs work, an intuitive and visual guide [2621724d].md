---
id: "2621724d6d3f1b1a"
title: "How LLMs work, an intuitive and visual guide"
url: "https://jonathanlhuang.com/llms"
link: "https://jonathanlhuang.com/llms"
source: "jonathanlhuang.com"
domain: "jonathanlhuang.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-30T16:38:29Z"
published_date: "2026-12-30"
collected_at: "2026-12-31T13:03:24Z"
authors: ["jonathanhuang"]
language: "en"
summary: "How LLMs work\nSuppose you type The capital of France is into a text box and press Enter. How\nwould you write a program that responds with Paris? LLMs do this by\ntraining a series of weights. When run through the model, these weights allow it\nto predict the next word.\nBefore we dig into how LLMs work, though, it’s worth understanding a different kind of model for how you might predict the next…"
tags: []
orgs: []
topics: ["models & research"]
content_source: "fulltext"
word_count: 4111
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51120884"
score: 1071
comments: 228
community: "Hacker News"
---

# How LLMs work, an intuitive and visual guide

jonathanlhuang.com · jonathanhuang · 2026-12-30

How LLMs work
Suppose you type The capital of France is into a text box and press Enter. How
would you write a program that responds with Paris? LLMs do this by
training a series of weights. When run through the model, these weights allow it
to predict the next word.
Before we dig into how LLMs work, though, it’s worth understanding a different kind of model for how you might predict the next word in a sentence.
Bigram language model
One of the simplest ways to predict the next word is through the bigram language model. It works by constructing a table where every row represents the probability of the next word given the current word.
With this table, you can simply look at the current word’s row and sample from
it. For example, given the sentence The capital of France is, you can look at
the is row and take the next word according to its probability. In this case,
we would get Paris 50% of the time and Berlin 30% of the time.
sample(table["is"])
Our vocabulary, however, can’t just be made up of words. Since we also have to predict punctuation and when to end our generation, we need to include these in our vocabulary as well. Each of these elements is considered a token in our vocabulary. Our example has a vocabulary of 12 tokens.
To create the table for the bigram language model, we can take a large collection of text like the internet and count what comes next after a certain token. We can do this for every token in our vocabulary and then turn the counts into a probability. In this case, a bigram is a pair of consecutive tokens, that is then used to estimate the probability of the second token given the first.
Up to this point, our bigram language model is just used to generate the next token. To generate full sentences, we can feed the generated token back into our bigram language model to generate the next token. We stop when we pick the end marker token.
tokens = tokenize("The capital of France is")
while True:
    probabilities = predict_next_token(tokens)
    next_token = sample(probabilities)
    if next_token == "END":
        break
    tokens.append(next_token)
This type of text generation, where we feed each choice back into the next prediction, is autoregressive. The model generates text one token at a time, using its previous outputs as context for the next prediction.
Problems with the bigram language model
The obvious problem with this approach is that any sequence that ends in the
word is will have the same probabilities. If our original sequence was
The capital of Germany is, it would still use the is row to generate the
next token, and output Paris, 50% of the time.
One simple solution is to use more context. Instead of using just one token as
our lookup key, we could use the last two tokens as our lookup key. Now
France is and Germany is have separate rows. In fact, we don’t have to stop
at two. We could look back 3 or 10 tokens.
This, however, presents another problem. As we increase the number of tokens we look back, the size of our table grows exponentially.
If we just look back tokens, we would have 20,736 entries in our table.
The other problem is that the longer our lookup key gets, the less likely we are
to have seen that exact sequence of tokens before. Suppose we want to write
“Paris is the capital of France,” but our model never saw this sequence during
training. Once we type Paris is, our model looks up those two tokens, but
since it has never seen Paris is, every entry in that row is zero, and we have
no way to sample the next token.
Transformer-based LLMs
Like our bigram language model, a transformer-based LLM predicts the next token
by generating a probability distribution over all the tokens in our vocabulary.
Given The capital of France is, we still want a list of 12 probabilities that
we can sample from.
def predict_next_token(tokens: list[int]) -> list[float]:
    ...
In our bigram language model, we could look up these probabilities in our table.
Unlike a bigram language model, where the table is fixed no matter the input, an
LLM creates a new table for each input sequence. Each row predicts the next
token using all the tokens up to and including that row. For example,
given , we can sample from
the  row to predict the next token.
Similarly, to predict what comes after the entire sentence, we can sample from
the last row.
This allows every row to take into account all the previous tokens. If we change
France to Germany, the model can adjust its predictions, and the
probabilities for the is row change accordingly.
An LLM generates these probabilities by first encoding what it learns during
training into a set of numbers called weights. It uses these weights in a
series of matrix multiplications and other operations to compute the
probabilities given the input sequence. To see how this works, we’ll walk
through one forward pass of an LLM, i.e. what happens when we call
predict_next_token once.
def predict_next_token(tokens: list[int]) -> list[float]:
    ...
Representing language with numbers
LLMs only understand numbers so the first step is to convert our sentence into a
list of numbers. One easy way to do this is to give each token an ID
corresponding to its index in our vocabulary. Splitting our text into token IDs
is called tokenization. For our sentence, we get [0, 1, 2, 3, 5].
We now have IDs for each token, but we also want related tokens to be close to
each other. For example, France is closely related to Paris and somewhat
related to Germany. Our IDs are arbitrary and don’t give us that information
and so we create an embedding table called WE. The embedding table
is a lookup that turns each token into a list of numbers, which are learned
during training.
In our example, each embedding has 3 numbers, meaning we have an
embedding_dimension of 3. We can think of these numbers as points in 3D space.
Points that are closer together are more related. These numbers are determined
during training and can represent semantic meaning like geography, meaning,
emotion etc.
Given our token IDs and embedding matrix, we can now turn our tokens into embeddings. For The capital of France is, we have a Input sequence length×Embedding dimension matrix. Each row is the embedding of the corresponding token in our sentence.
To get the embedding for , we’d look up WE[3], which gives us [0.81, 0.32, -0.42]. We can do this for every token in our input sequence at once.
Transformer layers
Once we have converted our tokens into embeddings, the next step is to run those embeddings through transformer layers.
One of the big problems with our bigram language model was that it didn’t take
previous context into account. Both  and  would look up the is token and sample from the same distribution.
With our embedding matrix, we still have the same problem since the embedding
for is is the same in both sentences.
What we want is for the representation of is to contain information about what
came before it. In particular, we want it to know that we’re talking about the
capital of France in one sentence and the capital of Germany in the other. This
is what a transformer layer allows us to do. Each layer takes our existing
representations and updates them with additional information.
There are two main components to a transformer layer:
- Attention allows information to move between tokens
- Multilayer perceptron (MLP) processes information within a token independently
LLMs commonly have many transformer layers, and each one runs after the other.
for layer in layers:
    x = x + layer.attention(x)
    x = x + layer.mlp(x)
Both functions take in a 5 × 3 matrix
and return a 5 × 3 matrix. Each time we
call one of them, we add its output to what we already have. We call these
additions residual connections. The running values stored in x are called
the .
What’s interesting about the residual stream is that every layer can read from it and add to it. This means that information computed by one layer can be used in subsequent layers. For example, consider “The capital of the country where the Eiffel Tower is located is”. An earlier layer might help establish that the Eiffel Tower is in France. A later layer can use that information to determine that we’re looking for the capital of France.
The next two sections dig deeper into the attention and MLP components of a transformer layer. If you would like, you can skip those two sections and read the rest of the article in order to gain a high-level understanding of how LLMs work without diving into transformers.
Attention
Attention is the first major component of a transformer layer. Its main purpose
is to get information about France into the representation of is.
One easy way to get information about France into the row for is is to take
the average of all five rows and add it to the last row.
If we did this for every token, we’d get a 5
× 5 matrix of
attention weights. Each row
tells us how much one token takes from each of the tokens across the columns. In
our made up example, the is row takes 20% from each token while previous rows
only take from the tokens that have appeared so far.
But why take the same amount from each token? Instead, we might want to take
more from some tokens and less from others. We could use a weighted average
instead. In the is row, we now take 60% from France and only 5% from The.
In this case, we’ve picked these numbers by hand, but our model needs to pick these weights automatically. It needs to answer two questions.
- How much of each row should we take?
- What information do we want from each row?
Queries and keys
To construct the 5 × 5 attention matrix, a transformer layer first assigns a query and a key to each token.
The  represents what information the
token is looking for, and the  represents
what information the token has. Both are vectors and when you take the dot
product of a query vector with a key vector (e.g. Qis · KFrance) you get a
score that indicates how much attention the token is should pay to the token
France. Doing this for all pairs of tokens gives us the full attention score
matrix.
In fact, you can compute all the dot products at once using matrices by multiplying the query matrix with the transpose of the key matrix:
In our example, we use a The number of values in each query or key vector. of 4 for both queries and
keys, but it could be any number. Regardless, we get the same 5
× 5 resulting matrix as before. Each
cell now holds a score.
But how did we get the Q and K matrices in the first place?
We get Q and K by multiplying the input Matrix X by two different weight matrices, for query weights and for key weights that the model learns during training.
Because each row of X has 3 numbers (e.g. the embedding dimension is 3), each weight matrix needs 3 rows for matrix multiplication to be valid. We can then choose the number of columns for each weight matrix. This is the head dimension, and in this example, we chose a head dimension of 4.
Now, we have our query and key matrices, allowing us to compute the attention scores by computing QKT.
There’s actually one more step we want to do before we calculate our scores.
Rotary Position Embedding (RoPE)
and tell us how much one token should pay attention to another, but it doesn’t account for word order. Consider these two sentences:
The dog chased the cat because
The cat chased the dog because
Both sentences contain the same tokens. Without positional information, our
attention layer would calculate the same weighted average for because in both
sentences even though the meanings of the sentences are different.
To factor in position, RoPE rotates each query and key two dimensions at a time by applying a rotation matrix to each pair of dimensions.
Since our head dimension is 4, we apply this calculation twice per row, once for dimensions 1 and 2 and once for dimensions 3 and 4. We then compute the dot product for each pair and add the results.
We can choose the angle of rotation by pair of dimension. The table shows simplified rotations as an example. In standard RoPE, the rates are predetermined by a formula.
Calculating attention scores
With the rotated queries and keys, our attention mechanism can now take into account the relative positions of tokens in the sequence. We can now put this all together and calculate the attention scores for each query-key pair, using:
One note on normalization: As we add more dimensions, dot products tend to vary more. Large differences between scores can cause one token to get almost all the attention. To keep the scores on a similar scale across different attention heads, we divide each dot product by the square root of the head dimension. In our example, that’s \(\sqrt{4}\) = 2.
An attention score represents how well the information a token is looking for matches what another token advertises through its key. The higher the score relative to the others in the same row, the more attention it will receive.
Causal masking
There’s one problem with our score matrix. When we’re calculating the
representation of capital, we shouldn’t know that
France comes later in the sentence. After all, we
might be using that representation to predict what comes next.
To prevent this, we set the scores of all future tokens to negative infinity (−∞). Each token can still attend to itself and all the tokens before it.
Softmax
How do we turn these into percentages? We could divide each score by the sum of all the scores. That works for this particular row, but a dot product can also be negative. We could end up with negative percentages or even divide by zero.
One way around this is to raise e to the power of each score first. This gives us a positive number for every finite score. We then divide each number by the sum of those numbers in the same row.
This function is called softmax. A masked score of −∞ becomes zero when we exponentiate it, so future tokens receive no attention.
We apply softmax to each row to get our attention weights. We’ll use softmax again when we calculate the probability of the next token.
def softmax(scores):
    # Subtract the row maximum to prevent overflow.
    scores = scores - scores.max(axis=-1, keepdims=True)
    numbers = np.exp(scores)
    return numbers / numbers.sum(axis=-1, keepdims=True)
Values
We’ve now calculated attention weights that tell us how much each token should
pay attention to other tokens given their position, but we don’t know what of
each token to take. In our example, is should take
64.64% from France. But
64.64% of what? We could simply take
64.64% of the entire representation of France.
However, there might be a lot of information encoded in that representation that
isn’t useful for our current prediction.
We can transform the representation of each token into the information we’d like it to share with other tokens by introducing another learned matrix, , that determines what information each token makes available.
The resulting vectors are called .
We multiply the by the to get . Each row now represents the information one token gathers from itself and the tokens before it. It may look like the columns in each row correspond to a previous token, but the columns in this case are just whatever dimensions we chose for the head representation. In our example, it’s 4, but it could be any number depending on the model’s design.
Putting it all together
We now have everything we need to compute the final output. All we need to do now is convert our 5 × 4 head representation into a 5 × 3 output representation since our initial input was 5 × 3. To do so, we introduce one last learned matrix, , and multiply the head representation by this matrix to get the final output:
The full pseudocode for computing attention is shown below:
def attention(x):           # (5, 3)
    Q = rope(x @ W_Q)       # (5, 4)
    K = rope(x @ W_K)       # (5, 4)
    V = x @ W_V             # (5, 4)
    scores = Q @ K.T        # (5, 5)
    scores /= np.sqrt(Q.shape[-1])
    masked_scores = causal_mask(scores)
    weights = softmax(masked_scores)
    head = weights @ V      # (5, 4)
    output = head @ W_O     # (5, 3)
    return output
Since our input and output representations have the same dimensions, we can now add our to the . This is the that allows the model to combine new information with the existing token representations.
Multilayer perceptron (MLP)
After the attention mechanism, the next component in a transformer block is the multilayer perceptron (MLP).
for layer in layers:
    x = x + layer.attention(x)
    x = x + layer.mlp(x)
The multilayer perceptron (MLP) is a fundamental building block of neural networks. It transforms the into a new output representation through a sequence of “hidden layers.” Transformers commonly only have a single hidden layer in their MLPs, with activations written as
Up projection
The first step is to project the input into our hidden layer’s space. We use a weight matrix for this projection, . This weight matrix has a hidden dimension of 6, meaning it maps the 3-dimensional input to a 6-dimensional hidden representation.
Each hidden dimension, or column, can be thought of as a “neuron” in the hidden layer, and we can choose how many neurons we want by setting the hidden dimension accordingly.
Activation function
After multiplying the input by the weight matrix, we then apply an activation function in order to introduce a non-linearity.
There are many reasons we want this non-linearity.
- It allows the model to capture non-linear relationships in the data. For example, imagine we want to predict how comfortable someone will feel based on the temperature using the graph below A linear transformation, which is what our weight matrix performs, cannot capture such non-linear relationships on its own.
- If we were to stack two linear layers without a non-linearity in between, we could replace them with a single linear layer. This is because matrix multiplication is associative - we can multiply the two weight matrices together first and apply the resulting matrix to any input. \[(XW_1)W_2 = X(W_1W_2)\]
There are many activation functions we could choose from, such as the (Rectified Linear Unit), or functions. Each has their own properties and use cases. In our example, we will use the ReLU activation function, which outputs the input directly if it is positive. Otherwise, it outputs zero. Mathematically, it is defined as
With our chosen activation function, ReLU, we can now apply it to the result of our linear transformation. This gives us for each neuron in the hidden layer.
Putting it all together
Just like in the attention mechanism, we now want to add our projected activations back into the residual stream. To do so, we need to convert our activations from the hidden layer back to the original dimensionality of the residual stream. We can do this by introducing another learned matrix, often called the down projection (). In our case, the matrix has a shape of 6 × 3.
The full pseudocode for this MLP block can be summarized as follows.
def mlp(X):              # (5, 3)
    h = ReLU(X @ W_up)   # (5, 6)
    output = h @ W_down  # (5, 3)
    return output
Since our input and output representations have the same dimensions, we can now add our to the . This is the that allows the model to combine new information with the existing token representations.
Remember that our vocabulary consists of 12 tokens. That means we need to convert our final hidden representation (5 × 3) into a representation that matches the vocabulary size (5 × 12).
We do this by introducing one last matrix, the unembedding matrix (). The unembedding matrix is a 3 × 12 matrix (embedding dimension × vocabulary size) that projects our final hidden representation into the vocabulary space. We call the resulting matrix logits:
Just like the scores we calculated in attention, they can be negative and they don’t necessarily add up to 1. As such, we use softmax to turn those logits into probability scores, just like we did in the attention mechanism.
We now have a probability distribution over our vocabulary for each token in the
sequence. The last row tells us the likelihood of each token being the next
token given our sentence The capital of France is and in our case, the most
likely next token would be Paris.
Summary
As we’ve seen, LLMs consist of a series of weights . These weights are used everywhere - in embedding layers, transformer layers (e.g. attention and multilayer perceptrons), and in the unembedding layer. The specific numbers are learned during training, and when trained properly, they allow LLMs to accurately predict the next token by constructing a table of probabilities, even when the LLM has never seen the exact sequence before.
LLMs can differ by the way they tokenize text, the architecture of their layers, and the specific training data they are exposed to. For example, GPT-3 uses an embedding dimension of 12,288 with 96 transformer layers.
Qwen4-35B only has an embedding dimension of 2,048 with only 40 transformer layers, but instead of using our standard MLP at the end of a transformer layer, it uses a Mixture of Experts, which replaces that one MLP with a collection of smaller MLPs called experts. Each expert has its own set of weights that the model learns during training. In Qwen4-35B, each of these layers has 256 experts to choose from, and a learned router uses each token’s current representation to choose eight of them
Understanding how LLMs work can help give intuition into what they are and why they can behave as they do:
- LLMs as compression algorithms. Many researchers view LLMs as models that compress vast amounts of text because they learn to represent patterns in that text in their weights. For example, GPT-3 was trained on roughly 1,200 GB of text while its model size was about 350 GB. This doesn’t mean, however, that the model can perfectly reconstruct the original training data.
- Hallucination. LLMs generate text based on learned patterns and probabilities, and as we’ve seen from our example logits, they may assign non-zero probabilities to sequences that are not factually correct. These tokens can still be selected during generation, leading to hallucinations. Even if we always select the most likely next token, the model can still be wrong.
- Early LLMs often struggled to count the number of “r’s” in “strawberry.” Because a single token can contain several letters, counting tokens won’t tell us how many times a letter appears.
- Repeating your instruction at the end of a prompt can improve accuracy. Say you ask an LLM to summarize a long article, followed by the article itself. Because of causal masking, each token can only attend to itself and the tokens that came before it. This means that when the model constructs the representations of the tokens in your instruction, it hasn’t seen the article yet. By repeating your instruction at the end, you allow the model to construct a representation of that same instruction that now incorporates information from the entire article.
On the flip side, because LLMs rely on billions of learned weights, which are just numbers in the end, there are still many things we are still learning. For example, we can transform the final hidden representation into predictions for the next token, but does the intermediate residual stream carry meaningful information? It turns out, the answer is yes. Researchers have shown that the residual stream does contain interpretable features and representations that contribute to the model’s predictions. Similarly, how exactly are LLMs representing knowledge internally? Do embedding dimensions or neurons in the MLPs encode specific types of information? These are all active areas of research in understanding the inner workings of LLMs.
