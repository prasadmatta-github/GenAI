# What is an LLM (Large Language Model)?

[← Back to Home](../README.md)

[← Previous: Introduction to RAG](./introduction-to-rag.md)

## 1. What is an LLM?

LLM stands for **Large Language Model**.

An LLM is an Artificial Intelligence (AI) model that is trained using a very large amount of text data so that it can understand and generate human-like language.

In simple words:

An LLM is an AI program that can read text, understand the patterns in language, and generate meaningful responses based on what it has learned.

For example, you can ask an LLM:

- What is Artificial Intelligence?
- Explain photosynthesis in simple words.
- Write a Python program to calculate factorial.
- Summarize this document.
- Translate English into French.
- Explain how a database works.

The LLM processes your question and generates a response.

### A simple real-world example

Imagine a student who has read thousands of books, newspapers, articles, and educational materials.

Because the student has read so much information, they can:

- Answer questions.
- Explain concepts.
- Write essays.
- Summarize stories.
- Translate sentences.
- Help other students understand difficult topics.

An LLM works in a similar way.

It learns language patterns from large amounts of training data and uses those learned patterns to generate responses.

However, remember that an LLM is not exactly like a human.

It does not automatically understand the world, verify every fact, or possess human experiences. It generates outputs based on patterns learned during training and information provided in its context.

## 2. Why Do We Need LLMs?

Before LLMs became popular, traditional computer programs generally followed predefined instructions.

For example, consider a traditional chatbot.

If you ask:

> What are your working hours?

The chatbot might recognize this exact question and return a predefined response.

But what happens if you ask:

> Could you tell me when your office opens?

The chatbot may fail because the sentence is different.

Traditional rule-based systems often struggle with different ways of expressing the same meaning.

LLMs help solve this problem by understanding and generating language more flexibly.

### Important reasons why LLMs are needed

#### Reason 1: Natural Language Understanding

Humans communicate using natural languages such as English, Hindi, Telugu, and many others.

LLMs can process language-based questions without requiring users to learn special commands.

**Example:**

Instead of writing a complex database query, a user might ask:

> Show me the total sales for last month.

An application can use an LLM to help translate the request into an appropriate database query.

#### Reason 2: Content Generation

LLMs can generate different types of content.

Examples:

- Emails.
- Reports.
- Documentation.
- Blog articles.
- Code.
- Educational explanations.

#### Reason 3: Information Summarization

Suppose you have a 100-page document.

Reading the complete document may take several hours.

An LLM can help summarize the document into important points.

#### Reason 4: Programming Assistance

LLMs can help developers:

- Understand code.
- Generate code examples.
- Explain errors.
- Suggest improvements.
- Write test cases.
- Generate documentation.

#### Reason 5: Conversational Applications

LLMs make it possible to build applications where users can communicate with AI using normal language.

Examples include:

- AI assistants.
- Customer support chatbots.
- Educational assistants.
- Enterprise knowledge assistants.

## 3. How Does an LLM Work?

Let's understand the working of an LLM step by step.

At a high level, an LLM follows this process:

1. Receive input.
2. Convert the input into tokens.
3. Convert tokens into numerical representations.
4. Process the representations using neural network layers.
5. Predict the next token.
6. Generate tokens one by one.
7. Return the final response.

Let's understand each step.

### Step 1: User Provides Input

A user enters a question.

**Example:**

> What is Artificial Intelligence?

The LLM receives this text as input.

### Step 2: Tokenization

Computers cannot directly process human language in the same way humans read it.

Therefore, text is divided into smaller units called **tokens**.

A token can represent:

- A complete word.
- Part of a word.
- A punctuation mark.
- Another text unit defined by the tokenizer.

**Example:**

Input:

```text
Artificial Intelligence is useful.
```
A tokenizer might produce something similar to:

```python
["Artificial", " Intelligence", " is", " useful", "."]
```

The exact tokens depend on the tokenizer and model.

These tokens are converted into numerical token IDs.

**Example:**
```text
Text:
["Artificial", " Intelligence", " is", " useful", "."]

Token IDs:
[1234, 5678, 234, 987, 45]
```
The numbers above are illustrative, not actual token IDs from a specific model.

**Step 3: Embedding**

After tokenization, token IDs are mapped to numerical vectors.

These vectors are called token embeddings.

**Example:**
```text
Token: "Artificial"

Embedding:
[0.21, 0.45, -0.12, 0.87, ...]
```
An embedding represents a token numerically so that the neural network can process it.

The model also uses positional information to help identify the order of tokens.

**Why is positional information important?**

Consider:
* Dog bites man.
* Man bites dog.
The same words appear, but their order changes the meaning.
The model needs information about token positions to process such differences.

**Step 4: Transformer Architecture**

Most modern LLMs are based on the Transformer architecture.

The Transformer architecture was introduced in the research paper:
> Attention Is All You Need (2017).

One of its important components is the **Attention Mechanism**.

Attention helps the model determine which parts of the input are important when processing a particular token.

**Example:**
> Ravi went to the bank because he wanted to deposit money.

Here, the word "bank" is associated with depositing money.

Attention mechanisms help models process relationships between words and their surrounding context.

The Transformer contains components such as:

* Self-attention.
* Feed-forward neural networks.
* Normalization layers.
* Residual connections.
* Positional information.

These components work together to process token representations.

**Step 5: Predict the Next Token**<br>
One common type of LLM generates text by predicting the next token.

**Example:**
```text
India is a country in
```
The model may assign probabilities to possible next tokens.

**Illustrative probabilities:**

|Next token|Probability|
|----------|-----------|
|Asia|75%|
|Europe|5%|
|Africa|3%|
|Other tokens|17%|

The model selects a token according to its generation strategy.

The selected token is added to the existing sequence.

**Step 6: Generate the Complete Response**
The process continues until the model reaches an appropriate stopping condition.

**Example:**
Input:
> What is RAG?

Generated Response:
> RAG stands for Retrieval-Augmented Generation. It is a technique that allows an LLM to retrieve relevant information from external knowledge sources before generating an answer.

The response is produced token by token.

**Complete LLM Working Architecture**
```text
             USER INPUT
                  |
                  v
              TOKENIZER
                  |
                  v
              TOKEN IDS
                  |
                  v
          TOKEN EMBEDDINGS
                  |
                  v
          POSITIONAL INFORMATION
                  |
                  v
        TRANSFORMER ARCHITECTURE
                  |
                  v
          SELF-ATTENTION LAYERS
                  |
                  v
          NEURAL NETWORK LAYERS
                  |
                  v
          NEXT TOKEN PREDICTION
                  |
                  v
           TOKEN GENERATION
                  |
                  v
           COMPLETE RESPONSE
                  |
                  v
                 USER

```

**4. What is the Transformer Architecture?**<br>
A Transformer is a neural network architecture designed to process sequences of information.

It is widely used in modern language models.

Before Transformers became popular, models such as RNNs and LSTMs were commonly used for sequence-processing tasks.

Transformers introduced an attention-based approach that allows models to process relationships between different positions in a sequence more effectively.

**4.1 What is Self-Attention?**<br>
Self-attention is a mechanism that helps the model identify relationships between tokens in the same input sequence.

**Example:**<br>
> John gave his book to Peter because he had already finished reading it.

To understand this sentence, the model needs to process relationships between words.

Self-attention helps the model consider information from other tokens while processing a particular token.

**4.2 Query, Key, and Value**<br>
Self-attention uses three important concepts:

* Query (Q).
* Key (K).
* Value (V).

Think of a library.

You are searching for a particular book.

* Query: What information are you looking for?
* Key: Information used to identify matching books.
* Value: The actual information available from the matching books.

In a Transformer:

* Query represents what a token is looking for.
* Key represents information used to calculate relevance.
* Value contains information that contributes to the output.

The attention mechanism calculates how much attention should be given to different tokens.

The simplified mathematical formula is:

Attention(Q, K, V) = softmax\left(\frac}\right)V

Where:

* Q = Query matrix.
* K = Key matrix.
* V = Value matrix.
* $d_k$ = Dimension of the key vectors.
* softmax = Function that converts scores into normalized weights.

You do not need to memorize this formula initially. Understanding the purpose of Query, Key, and Value is more important.

**4.3 Encoder and Decoder**<br>
The original Transformer architecture contains two major components.

**Encoder:**<br>
Processes input information and creates contextual representations.

**Decoder:**<br>
Generates output sequences based on available information.

However, not all modern LLMs use both components.

There are three common Transformer model families:

|Model type| Architecture| Common purpose|
|----------|-------------|---------------|
|Encoder-only|Encoder|Understanding and classification|
|Decoder-only|Decoder|Text generation
|Encoder-decoder|Both|Input-to-output transformation

**Examples:**
* BERT: Encoder-only.
* GPT-style models: Commonly decoder-only.
* T5: Encoder-decoder.

**5. What Are the Different Types of LLMs?**<br>
LLMs can be classified in different ways.

**Type 1: Encoder-only Models**
These models focus on understanding input text.

They are commonly used for:

* Text classification.
* Semantic similarity.
* Information extraction.
* Search-related representations.

**Example:**

BERT (Bidirectional Encoder Representations from Transformers).

**Type 2: Decoder-only Models**
These models are commonly used for generating text.

They predict the next token based on previous tokens.

They are useful for:
* Chatbots.
* Content generation.
* Code generation.
* Conversational assistants.

Examples include GPT-style models and Llama models.

**Type 3: Encoder-decoder Models**<br>
These models use an encoder to process input and a decoder to generate output.

They are useful for:
* Translation.
* Summarization.
* Text transformation.
* Question answering.

**Example:**<br>
T5 (Text-to-Text Transfer Transformer).

**Type 4: Multimodal Models**<br>
These models can process more than one type of information.

Examples:
* Text.
* Images.
* Audio.
* Video.

For example, a multimodal AI application may accept an image and a text question:

> What is shown in this picture?

The model processes the available information and generates a response.

**6. What Are the Different Components Involved in LLMs?**
Understanding these components is important before learning RAG.

**6.1 Training Data**
Training data is the information used to train the model.

**Examples:**
* Books.
* Articles.
* Websites.
* Code repositories.
* Educational materials.

The quality, diversity, and composition of training data influence model capabilities.

**6.2 Tokenizer**<br>
A tokenizer converts text into tokens and token IDs.

Different models may use different tokenizers.

**6.3 Embedding Layer**<br>
Converts token IDs into numerical vector representations.

**6.4 Transformer Layers**<br>
Process token representations using attention and neural network operations.

**6.5 Output Layer**<br>
Produces scores for possible next tokens.

These scores are converted into probabilities or otherwise processed by the model's generation strategy.

**6.6 Decoding Strategy**<br>
Determines how the next token is selected.

Common strategies include:
* Greedy decoding.
* Beam search.
* Random sampling.
* Top-K sampling.
* Top-P sampling.

**6.7 Context Window**<br>
The context window is the amount of input and generated information a model can process in a particular request.

It is generally measured in tokens.

**Example:**<br>
Suppose a model supports a context window of 32,000 tokens.

The combined input, instructions, conversation history, retrieved context, and generated output must fit within the model's applicable limits.

A larger context window does not automatically guarantee better answers.

**7. What is LLM Training?**<br>
Training is the process through which a model learns patterns from data.

Let's understand the major stages.

**Stage 1: Data Collection**<br>
Large amounts of text data are collected.

Examples:
* Books.
* Articles.
* Public websites.
* Code.
* Other permitted datasets.

**Stage 2: Data Preparation**
The collected data is prepared for training.

This may include:

* Removing corrupted records.
* Deduplicating content.
* Filtering unsuitable content.
* Formatting data.
* Tokenization.

**Stage 3: Pretraining**<br>
During pretraining, the model learns general language patterns by solving a training objective.

For many decoder-only language models, a common objective is predicting the next token.

**Example:**
Input:

```text
The sun rises in the
```
Expected continuation
```text
east.
```

The model learns from many such examples.

**Stage 4: Fine-Tuning**<br>
After pretraining, a model may be further trained using specialized datasets.

For example:

A general model may be fine-tuned using customer-support conversations.

This can help it learn a particular task or response style.

**Stage 5: Alignment and Preference Optimization**<br>
Some models undergo additional training to make their responses more helpful, safe, and aligned with human preferences.

Different providers use different methods.

Examples include supervised fine-tuning and preference-based optimization methods.

**Complete Training Workflow**

```text
          RAW TRAINING DATA
                  |
                  v
           DATA PREPARATION
                  |
                  v
              TOKENIZATION
                  |
                  v
              PRETRAINING
                  |
                  v
             FINE-TUNING
                  |
                  v
          ALIGNMENT / OPTIMIZATION
                  |
                  v
             EVALUATION
                  |
                  v
             TRAINED MODEL
                  |
                  v
           MODEL DEPLOYMENT
```

**8. What is the Difference Between Training and Inference?**<br>
These two terms are very important in AI.

**Training**<br>
Training means teaching the model using data.

During training, the model's parameters are updated.

This process generally requires substantial computational resources.

**Inference**<br>
Inference means using an already trained model to generate predictions or responses.

**Example:**<br>
You ask ChatGPT:
> What is RAG?

The model processes your question and generates an answer.<br>
This is inference.

**Comparison**
|Feature|Training|Inference
|-----|-----|----
|Purpose|Learn patterns|Generate predictions
|Model parameters|Updated|Normally fixed
|Data|Training datasets|User input and context
|Computation|Often very high|Depends on model and request
|Frequency|Model development or updates|Every model request
|Example|Pretraining a model|Asking an LLM a question

**Important:** RAG usually works during inference. It provides additional information to an already trained LLM without requiring the model to be retrained whenever a document changes.

**9. What Are the Important LLM Parameters?**
When working with an LLM API, you may encounter several configuration parameters.

**9.1 Temperature**
Temperature controls the randomness of token selection in many sampling-based generation methods.

**Lower temperature:**
* More predictable output.
* Often more consistent wording.

**Higher temperature:**
* More varied output.
* Potentially more creative responses.

**Example:**
Question:
> Write a sentence about a tree.<br>

Lower temperature:
> The tree provides shade and produces oxygen.<br>

Higher temperature:
> The ancient tree stretches its branches toward the golden morning sun.<br>

Temperature does not guarantee correctness.

**9.2 Top-K**<br>
Top-K limits the next-token sampling candidates to the K highest-scoring tokens.

**Example:**<br>
If K = 5, the model samples from the five highest-ranked candidate tokens.

**9.3 Top-P**<br>
Top-P sampling selects from a group of tokens whose cumulative probability reaches a specified threshold.

**Example:**<br>
If top_p = 0.9, candidate tokens are selected based on a cumulative probability of 90%.

**9.4 Maximum Output Tokens**<br>
Controls the maximum number of tokens generated in the response.

**9.5 Stop Sequences**<br>
Specific text sequences that can tell the generation system to stop generating.

**Important Note**<br>
Not every model or API supports every parameter.

Some providers also use different parameter names or generation controls.

**10. What Are the Limitations of LLMs?**<br>
LLMs are powerful, but they are not perfect.

**Limitation 1: Hallucination**<br>
An LLM may generate information that sounds correct but is actually incorrect.

**Example:**

You ask:
> What is the official policy of my company?

If the model does not have access to your company's policies, it might generate a plausible but incorrect answer.

This is called hallucination.

**Limitation 2: Knowledge Limitations**<br>
The model's pretrained knowledge is based on its training process.

It may not automatically know recent events or newly created documents.

**Limitation 3: Context Window Limitations**<br>
Models have finite context windows.

Large documents and lengthy conversations may exceed the available context.

**Limitation 4: Cost**
Using large models can be expensive.

Costs may depend on:

* Input tokens.
* Output tokens.
* Model selection.
* Request volume.
* Hosting infrastructure.

**Limitation 5: Latency**<br>
Some requests take time to process, especially when using larger models or complex workflows.

**Limitation 6: Bias**<br>
Training data can contain biases.

The model may reproduce or amplify certain biases in its responses.

**Limitation 7: Lack of Guaranteed Fact Verification**<br>
An LLM generating a confident answer does not mean the answer is correct.

Important information must be validated using reliable sources.

**11. What Are the Alternatives to LLMs?**<br>
LLMs are not the only way to build intelligent applications.

Depending on the requirement, other approaches may be more suitable.

### Approach 1: Rule-Based Systems
Use predefined rules to produce responses.

**Example:**
```python
def chatbot(question):

    if "hello" in question.lower():
        return "Hello! How can I help you?"

    elif "bye" in question.lower():
        return "Goodbye!"

    return "I don't understand."
```

**Advantages:**

* Simple.
* Predictable.
* Easy to control.
* Low computational requirements.

**Disadvantages:**

* Limited flexibility.
* Requires manual rules.
* Cannot easily handle unexpected questions.

### Approach 2: Traditional Machine Learning
Use algorithms trained for specific tasks.

Examples:

* Logistic Regression.
* Decision Trees.
* Random Forest.
* Support Vector Machines.

Useful for classification, prediction, and structured-data problems.

### Approach 3: Smaller Language Models
Use smaller models instead of large general-purpose models.

**Advantages:**

* Can be cheaper to operate.
* May have lower latency.
* Can be deployed in resource-constrained environments.

**Disadvantages:**

* May have lower capabilities on complex tasks.
* May require task-specific optimization.

### Approach 4: Traditional Search Engines
Search documents using keywords and indexing techniques.

**Advantages:**

* Fast.
* Easy to explain.
* Effective for exact keyword searches.

**Disadvantages:**

* May struggle with different wording.
* Does not inherently generate conversational answers.

### Approach 5: Fine-Tuned Specialized Models
Use models adapted for specific tasks.

**Examples:**

* Sentiment analysis.
* Named entity recognition.
* Classification.
* Domain-specific text processing.

### 12. What Are Some Popular LLMs?
There are several model families available.

Examples include:

|Model family|Organization|General description
|------------|------------|------------------
|GPT|OpenAI|General-purpose language and multimodal models
|Claude|Anthropic|General-purpose assistant models
|Gemini|Google|Multimodal AI models
|Llama|Meta|Open-weight model family
|Mistral|Mistral AI|Language model family
|Qwen|Alibaba|Language and multimodal model family
|DeepSeek|DeepSeek|Language and reasoning model family

Model capabilities, pricing, availability, and licensing vary by version.

Always check the model provider's current documentation before selecting a model.

### 13. How Do LLMs Fit into RAG Architecture?
This is one of the most important concepts in this documentation.

An LLM is responsible for generating the final response in a typical RAG architecture.

However, the LLM does not need to depend only on its pretrained knowledge.

RAG provides additional information from external knowledge sources.

**Without RAG**
```text
          USER QUESTION
                |
                v
             LLM MODEL
                |
                v
          GENERATED ANSWER
```

**Problem:**

The model may not know private, updated, or specialized information.

**With RAG**
```text
           USER QUESTION
                 |
                 v
             RETRIEVAL
                 |
                 v
         RELEVANT DOCUMENTS
                 |
                 v
          CONTEXT CONSTRUCTION
                 |
                 v
              LLM MODEL
                 |
                 v
           FINAL ANSWER
```
The LLM receives:

* User question.
* Relevant retrieved information.
* Instructions describing how to answer.

**Example<br>
User question:**

What is our company's annual leave policy?

**Retrieved information:**

Employees are eligible for 20 annual leave days per calendar year.

**Prompt sent to LLM:**
```text
You are a company knowledge assistant.

Answer the question using only the
provided company information.

Context:
Employees are eligible for 20 annual
leave days per calendar year.

Question:
What is our company's annual leave policy?

Provide a clear and simple answer.
```

**Generated response:**
> According to the provided company policy, employees are eligible for 20 annual leave days per calendar year.

This demonstrates how RAG connects external knowledge with LLM generation.

**What Does the LLM Do in RAG?**

* Understands the user question.
* Processes the retrieved context.
* Follows the prompt instructions.
* Generates a readable answer.
* Can summarize multiple retrieved documents.
* Can produce source references when the application provides and validates them.

**What Does the LLM Not Do Automatically?**

* Guarantee that retrieved documents are correct.
* Guarantee that every relevant document was retrieved.
* Automatically know every private company document.
* Guarantee that generated answers are factually correct.

RAG improves access to external information, but it does not eliminate all LLM limitations.

### 14. How Can We Implement an LLM Using Python?
Let's understand a simple implementation using the Hugging Face Transformers library.

**Prerequisites**
Install the required packages.
```bash
pip install transformers torch
```

Python Implementation
```python
from transformers import pipeline

# Load a text generation model
generator = pipeline(
    "text-generation",
    model="distilgpt2"
)

# Provide input
prompt = "Artificial Intelligence is"

# Generate output
result = generator(
    prompt,
    max_new_tokens=50,
    do_sample=True,
    temperature=0.7,
    pad_token_id=generator.tokenizer.eos_token_id
)

# Print generated response
print(result[0]["generated_text"])
```

**Explanation<br>
Step 1: Import pipeline**

```python
from transformers import pipeline
```
Imports the Hugging Face pipeline utility.

It provides a convenient interface for running pretrained models.

**Step 2: Load the model**
```python
generator = pipeline(
    "text-generation",
    model="distilgpt2"
)
```
Loads a pretrained text-generation model.

DistilGPT2 is a smaller GPT-2-derived model suitable for demonstrating basic text generation.

**Step 3: Provide input**
```python
prompt = "Artificial Intelligence is"
```
This is the text given to the model.
**Step 4: Generate text**
```python
result = generator(
    prompt,
    max_new_tokens=50,
    do_sample=True,
    temperature=0.7,
    pad_token_id=generator.tokenizer.eos_token_id
)
```
The model generates additional tokens based on the prompt.

**Step 5: Display the result**
```python
print(result[0]["generated_text"])
```
Prints the generated text.

Note: This is a basic demonstration. DistilGPT2 is not an instruction-following chatbot and may produce incomplete or unrelated text.

### 15. What Are the Best Practices When Working with LLMs?
* Select the model based on the application requirements.
* Understand the model's context window.
* Use clear and specific prompts.
* Avoid sending unnecessary information.
* Control output length.
* Evaluate model responses using representative test cases.
* Validate important factual information.
* Protect sensitive information.
* Monitor latency and token consumption.
* Implement appropriate error handling.
* Use structured output when predictable formats are needed.
* Test for bias and unsafe outputs.
* Keep track of model versions.
* Use smaller models when they satisfy the requirement.

### 16. Common Mistakes When Working with LLMs
|Mistake|Why It Is a Problem|
|-------|-------------------|
|Assuming every answer is correct|LLMs can hallucinate
|Sending unnecessarily large prompts|Increases token consumption
|Ignoring context limits|Requests may fail or lose information
|Choosing models only by popularity|Different tasks need different capabilities
|Not evaluating responses|Quality problems remain unnoticed
|Exposing sensitive information|Creates privacy and security risks
|Using high temperature for every task|Can make outputs less predictable
|Ignoring model updates|Behaviour and capabilities can change

### 17. Summary
An LLM is a Large Language Model trained using large amounts of data to process and generate human language.

**Important concepts covered**

* LLM fundamentals.
* Tokenization.
* Embeddings.
* Transformer architecture.
* Self-attention.
* Encoder-only, decoder-only, and encoder-decoder models.
* Training and inference.
* Generation parameters.
* Hallucinations and limitations.
* Popular model families.
* LLM integration with RAG.
* Python implementation.

**Remember These Important Points**

* An LLM is the language-generation component of a typical RAG application.
* Tokens are the units processed by the model.
* Embeddings represent tokens as numerical vectors.
* Transformers use attention mechanisms to process relationships between tokens.
* Training teaches the model patterns.
* Inference uses an already trained model to generate responses.
* RAG provides external information to improve the usefulness of LLM responses.
* LLM outputs must not automatically be treated as verified facts.

**18. Interview Questions<br>
Beginner-Level Questions**
**Q1. What does LLM stand for?**<br>

LLM stands for Large Language Model. It is an AI model trained on large amounts of data to understand and generate language.

**Q2. What is tokenization?**<br>

Tokenization is the process of dividing text into smaller units called tokens.

**Q3. What is an embedding?**<br>

An embedding is a numerical vector representation used by a neural network to process information.

**Q4. What is inference?**<br>

Inference is the process of using a trained model to generate predictions or responses.

**Q5. What is hallucination?**<br>

Hallucination occurs when an LLM generates incorrect or unsupported information that may sound convincing.

**Intermediate-Level Questions**<br>
**Q6. What is the Transformer architecture?**<br>

It is a neural network architecture that uses attention mechanisms to process relationships between elements in a sequence.

**Q7. What is self-attention?**<br>

Self-attention allows a model to consider relationships between different tokens in the same input sequence.

**Q8. What is the difference between encoder-only and decoder-only models?**<br>

Encoder-only models are commonly used for understanding input, whereas decoder-only models are commonly used for generating sequences.

**Q9. What is a context window?**<br>
It is the amount of token-based information a model can process in a particular request.

**Q10. What is the difference between training and inference?**<br>

Training updates model parameters using data. Inference uses the trained model to generate outputs.

**Advanced-Level Questions**<br>
**Q11. Why are Transformers preferred over traditional RNNs in many modern LLMs?**<br>

Transformers use attention mechanisms that allow more parallel processing during training and effective modeling of relationships across long sequences. Their actual performance depends on architecture and implementation.

**Q12. How does an LLM predict the next token?**<br>

The model processes the input through its neural network and calculates scores for possible next tokens. A decoding strategy selects the next token.

**Q13. What is the difference between temperature, Top-K, and Top-P?**<br>

Temperature changes the sharpness of the sampling distribution. Top-K restricts candidates to the K highest-scoring tokens. Top-P restricts candidates using cumulative probability.

**Q14. Why do we use RAG with LLMs?**<br>

RAG allows an LLM to use information retrieved from external knowledge sources, which is useful for private, specialized, and frequently updated information.

**Q15. Does RAG retrain an LLM whenever a document changes?**<br>

No. In a typical RAG implementation, the document is processed and indexed again. The existing LLM can then use the updated information during inference without retraining.

### 19. Next Topics
Continue learning using the following chapters:

* Why Do We Need RAG?
* RAG vs Fine-Tuning
* RAG Architecture Overview
* Types of RAG

[Back to Home](../README.md)
