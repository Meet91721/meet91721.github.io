---
layout: post
title: "Positional Embedding, empirically!"
date: 2026-05-08
blog: true
wide_layout: true
toc: true
---

Positional embedding is a god like concept, everybody talks about it, reads about it(papers/scriptures), but barely anyone seems to explain it intuitively.

In this blog we will start by making a super small and simple language model without positional embedding, train it on even more simpler dataset, and then keep increasing the difficulty of the dataset, until we figure out cases where it fails. We will add visualization of attention scores for each token to see how positional embeddings solves the problem.

Some basic understandings of the transformer architecture will be required for this blog. (Otherwise why would you even care about positional embeddings)

<h2 id="model-1">Model 1 Description:</h2>

Our model will contain only the 3 layers:

<div class="img-wrap">
  <img src="{{ '/assets/images/7E9E7105-38DF-4941-A1F0-CEAA2BABF79B.png' | relative_url }}" alt="Input sequence">
</div>

**Torch Code:**
```python
class Model(nn.Module):
    def __init__(self, vocab_size, embedding_dim):
        super(Model, self).__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.attention = nn.MultiheadAttention(embedding_dim, num_heads=1, batch_first=True)
        self.fc = nn.Linear(embedding_dim, vocab_size)

    def forward(self, x):
        embedded = self.embedding(x)
        attn_output, _ = self.attention(embedded, embedded, embedded)
        output = self.fc(attn_output)
        return output
```

We will be using CrossEntropyLoss loss function, SGD optimizer for both the models in this blog.

<h3 id="dataset-1">Dataset 1: Clockwise Sequence</h3>

Vocabulary: Digits 0 through 9.  
Sequence: A continuous circular clockwise sequence (0 to 1 to 2 ... to 9 to 0).  
Task: Given a sequence of 4 numbers, predict the 5th number.

<div class="img-wrap">
  <img src="{{ '/assets/images/61C4E4EA-94CF-492A-B396-D83CD399174B.png' | relative_url }}" alt="circular_numbers.png">
</div>

**Dataset:**

<div class="img-wrap">
  <img src="{{ '/assets/images/2A7C7704-D210-489D-B39A-8198C0592244.png' | relative_url }}" alt="Pasted Graphic 4.png">
</div>

Trained the model on 2e-2 learning rate, and for 500 epochs. The model achieved the minimum loss of 0.0019. [Model1-Dataset1](https://github.com/Meet91721/positional-embeddings/blob/main/code1.ipynb)

<div class="img-wrap">
  <img src="{{ '/assets/images/359B9ABC-503C-4B01-B5E9-4E447EE54822.png' | relative_url }}" alt="unknown.png">
</div>

**Model’s prediction (on right) for the given input (on left):**

<div class="img-wrap">
  <img src="{{ '/assets/images/99B0A59E-E25E-4FB8-B582-ECB30540389D.png' | relative_url }}" alt="Pasted Graphic 3.png">
</div>

This looks good. It looks like the model understands the pattern and can predict the next token, based on the input sequence. And it looks like the model understands the relative positions of the tokens and based on that it is predicting the next token, but before confirming that `model understands relative positioning` let us make the task a little more complex.

<h3 id="dataset-2">Dataset 2: Bidirectional Challenge</h3>

Instead of having only the clockwise sequences, let us also have the anticlockwise sequence. If the model is understanding the relative positions of the tokens, then it should be able to understand if the input sequence is in clockwise direction or anticlockwise direction and predict the next token accordingly.

<div class="img-wrap">
  <img src="{{ '/assets/images/63D2D9DA-40E0-4DA7-A34E-754F24D3D8CC.png' | relative_url }}" alt="circular_numbers-combined.png">
</div>

Now, our new dataset is:

<div class="img-wrap">
  <img src="{{ '/assets/images/CC64DA6D-780F-4B86-A2B5-CC0733585272.png' | relative_url }}" alt="Pasted Graphic 5.png">
</div>

Using the same model with 5e-3 learning rate and training it for 3001 epochs. We got the minimum loss of 0.0011. [Model1-Dataset2](https://github.com/Meet91721/positional-embeddings/blob/main/code2.ipynb)

<div class="img-wrap">
  <img src="{{ '/assets/images/A3F87AB3-3B38-4604-A01F-3A546E7A31AC.png' | relative_url }}" alt="unknown.png">
</div>

And the predictions are as follows:

<div class="img-wrap">
  <img src="{{ '/assets/images/D9AF4D97-DF68-4CBD-B9FC-C06E403A5A62.png' | relative_url }}" alt="Pasted Graphic 6.png">
</div>

(Note that all the test dataset till now was same as training dataset.)

It was able to correctly verify if the input sequence is in clockwise or if it is in anticlockwise direction and then correctly predicted the next number. Seems like attention mechanism inherently has the sequential understandings and we do not need the positional embeddings at all!!

But before concluding, let us try some random and non sequential inputs:

**Try 1:**
<div class="img-wrap">
  <img src="{{ '/assets/images/2D8DF56E-92B2-4E9C-8BF3-8699C8F2453E.png' | relative_url }}" alt="[4, 3, 5, 2]">
</div>

**Try 2:**
<div class="img-wrap">
  <img src="{{ '/assets/images/D2112959-93BE-4AD3-A5A3-AD0C8EC69843.png' | relative_url }}" alt="18, 1, 0, 4]">
</div>

Both of these are invalid and out of the training dataset, and it seems like the prediction is also some random token.  
Somehow the predictions in try 1 is predicted with very high probabilities, while the 2nd trial was predicted with relatively lesser probabilities.  
At the first glance it looks like these are all just some random prediction.  
However, if we change the sequence of the input data in try1 and rewrite it like this:  
5,4,3,2  
9,0,1,2  
5,6,7,8  
1,0,9,8  
Then it totally makes sense to predict whatever it predicted. Which means that the predictions are not just random predictions.  
We wanted the model to understand the relative positions of the tokens and finally predict the next number in the sequence, however, what the model learned is that:  
For a given set of numbers `s`, and the ending number `n` the prediction should be `p`.  
For this reason, model sees both the inputs: [4,3,5,2] and [5,4,3,2] as the same since they both have same set of numbers and are ending with the same number, and hence it predicted 1. (Because latter was learned during the training time).


So I thought of increasing the complexity of the dataset such that just memorising the available characters is not enough: *Palindromes*

<div class="img-wrap">
  <img src="{{ '/assets/images/D1C2F513-AFFF-411F-B993-7D4FBD6FC43C.jpeg' | relative_url }}" alt="Hey, are you">
</div>
(Inserting some random palindrome meme to keep the reader awake)

<h3 id="dataset-3">Dataset 3: Palindrome sequences</h3>

If the model really understands the token positioning, then it should also be able to say the character present at a particular position. So our new dataset will contain palindromes of length 5, and the model's task is to predict the last or the second last element of the palindrome.

<div class="img-wrap">
  <img src="{{ '/assets/images/C8062F41-7948-469B-9C2D-FD2A430DAEFA.png' | relative_url }}" alt="Pasted Graphic 9.png">
</div>
(Note that we are introducing `10` as a padding token, it will be used when the model has to predict the second last element; to make the sequence of length 5, we will pad the input sequence with 10 at the beginning)



We will try the same model with a learning rate of 5e-3 and train for 7000 epochs and the minimum loss that the model achieved is 1.5219. [Model1-Dataset3](https://github.com/Meet91721/positional-embeddings/blob/main/code3.ipynb)

<div class="img-wrap">
  <img src="{{ '/assets/images/8FCA32CB-BD49-4354-B5BC-E0EFED9D056A.png' | relative_url }}" alt="unknown.png">
</div>
   
Most of the model’s prediction were just random guesses:

<div class="img-wrap">
  <img src="{{ '/assets/images/95376425-D6A3-42F5-93C0-FB3E4222E200.png' | relative_url }}" alt="Pasted Graphic 10.png">
</div>

Generating a palindrome is not so different/difficult task from generating the next number in a sequence, but it excels at one and fails at another.


*All this time the model never learned or processed any positional information. It was just giving an illusion of understanding the positional information, while it was just somehow memorising the inputs and outputs.*

<div class="img-wrap">
  <img src="{{ '/assets/images/FFD722BE-C5B9-4562-B015-397C44E8B609.webp' | relative_url }}" alt="ddTeD98MgS3gjmdecAugi8rsaOqLYtDBbEWT33Ur5qA.jpg.webp">
</div>
(Dog portraying itself as a lion, just like our model trying to say that it understands the positions)


<h2 id="model-2">Model 2 Description:</h2>

Now we will introduce the positional embeddings in our model

<div class="img-wrap">
  <img src="{{ '/assets/images/3BD7DFF8-CC29-44B2-91AF-046C5F4ADB74.png' | relative_url }}" alt="Input sequence">
</div>

**Torch Code:**
<div class="model-diff-code">
{% highlight python mark_lines="5 10" %}
class Model(nn.Module):
    def __init__(self, vocab_size, embedding_dim):
        super(Model, self).__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim)
        self.positional_embedding = nn.Parameter(torch.randn(size=(4,embedding_dim,)))
        self.attention = nn.MultiheadAttention(embedding_dim, num_heads=1, batch_first=True)
        self.fc = nn.Linear(embedding_dim, vocab_size)

    def forward(self, x):
        embedded = self.embedding(x) + self.positional_embedding
        attn_output, attn_output_weights = self.attention(embedded, embedded, embedded)
        output = self.fc(attn_output)
        return output, attn_output_weights
{% endhighlight %}
</div>

With a learning rate of 1e-2 and trained for 5000 epochs, the model achieved the minimum loss of 0.002. [Model2-Dataset3](https://github.com/Meet91721/positional-embeddings/blob/main/code4.ipynb)

<div class="img-wrap">
  <img src="{{ '/assets/images/A15E9532-3C44-40B4-887A-D598B416FE54.png' | relative_url }}" alt="unknown.png">
</div>

It looks like the model is trained correctly.   
But as the saying goes **"દૂધનો દાઝ્યો છાશ પણ ફૂંકીને પીવે"** (Dudh no dajyo chhas pan fuki ne pive) (**“Once bitten, twice shy.”** equivalent), I won’t believe this until I have some strong evidence that proves the model is actually understanding and paying attention to positions.


<div class="img-wrap">
  <img src="{{ '/assets/images/2E4F70C2-77AF-4AE9-B4EE-35B168BE14AB.png' | relative_url }}" alt="sceptic cat">
</div>


Let’s see how much attention was paid to which token:


For the sequence: [0,3,6,3], it is supposed to pay the highest attention to the token at the 0th place for predicting the last element of a palindrome:

<div class="img-wrap">
  <img src="{{ '/assets/images/A530A72E-A1A5-467C-8320-337A7A544CB6.png' | relative_url }}" alt="Seq: tensor([0, 3, 6, 3], device='cuda:0') -> Target: 0, Pred: 0">
</div>
As we can see that for the last query token 3 the highest score was given to the first key token 0.  

___
Now, let us see an example of repetition:

For a sequence [0,7,0,7], there are 2 zeroes present in the input but the model correctly pays highest attention to the first 0 and ignores the 0 at 3rd position.  

<div class="img-wrap">
  <img src="{{ '/assets/images/A47C0630-665A-4600-8C0D-DF314D94449B.png' | relative_url }}" alt="Seq: tensor([O, 7, 0, 7], device='cuda:0') -> Target: 0, Pred: 0">
</div>

___
An example for predicting last second token:  
Input: [10,2,5,2]  
As mentioned above, 10 is just a padding token and can be ignored.  
The elements in sequence are just 2,5,2  
Which means that it has to next predict 5.  
Looking at the attention scores, it can be seen that it paid highest attention to the token 5.  

<div class="img-wrap">
  <img src="{{ '/assets/images/08154565-5AED-4109-94FB-16A38C5CC4E8.png' | relative_url }}" alt="Seq: tensor([10, 2, 5, 2], device='cuda:0') -> Target: 5, Pred: 5">
</div>


## Real-world Positional Embedding

These experiments used simple numbers and small models so that anyone can easily reproduce the results without high hardware requirements.  
But how is positional embedding used in case of natural language? (Note that the below examples are inspired from a friend who was inspired from 3b1b video)

In the case of Adjectives
Consider the English sentence: "The quick brown fox jumps over the lazy dog."

here if we would visualise the attention scores (assuming bidirectional transformer architecture), the adjective tokens "quick" and "brown" will pay attention to the token "fox" and the adjective token "lazy" will pay attention to "dog".

In the case of Polysemy
Consider this sentence: "apple is a tech company, and I like eating apple a lot. Doctor recommends eating apple is a good habit."

In this case, the "apple" from the doctor’s recommendation will have a higher attention score to the "apple" which I like to eat, compared to the one which is a tech company. 

Positional embeddings allow the model to distinguish between identical tokens used in different contexts.

---

Thanks [@lakshit](https://x.com/lakshitkava), [@Pal_J](https://codeforces.com/profile/Pal_J), [@realdinskid](https://tracker.gg/valorant/profile/riot/realdinskid%236247/) and [@bloatware](https://dwijbavisi.github.io/bloatware/pages/ideas/readMe/index.html) for reviewing the blog.  
Also, thanks to [lightning-ai](https://lightning.ai/) for providing free GPU resources to train the models.

### Further Reading & Resources
You may refer to these blogs/videos for more on embeddings and neural networks:

*   **Word Embedding** - [Lilian Weng](https://lilianweng.github.io/posts/2017-10-15-word-embedding/)
*   **Rotary Position Embedding** - [Martin Krasser](https://krasserm.github.io/2022/12/13/rotary-position-embedding/)
*   **Neural Networks Playlist** - [3Blue1Brown](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) (I haven’t watched this, but have heard good things about it)

---

For more discussion, you can reach out to me at [ma91721@gmail.com](mailto:ma91721@gmail.com).

---

100% human written, (except the visualizations). (•̀ᴗ•́)و ̑̑ (yeah)

100% AI generated html and css for the blog page. (≧︿≦) (duh)


