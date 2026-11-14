---
marp: true
paginate: true
---

# AI: Day 1

### Introduction

##### Badr Aldien Soliman

---

## 1. What Is AI?

Have you ever played a video game **against the CPU**?

- A chess bot that plans its next move
- An enemy that dodges, hides, or attacks

Who was making those decisions?

---

- ## Ghosts in Pac-Man chasing you:
  ![alt text](images/pac-man.jpg)

---

### That was AI

The **CPU** player in a game is a program that acts like a smart opponent.

Nobody types the moves in live. The software **decides on its own**.

We've been playing against AI for **decades**, we just called it "the CPU".

---

### So, what is AI?

**Artificial Intelligence (AI)** is software that does tasks we normally expect a human to do:

- Making decisions
- Reacting to a situation
- Planning ahead
- Understanding language or images

---

### How did old game AI work?

Developers wrote the rules by hand.

```javascript
if (ball.y < paddle.y) {
  paddle.moveUp(); // ball is above, go up
} else {
  paddle.moveDown(); // ball is below, go down
}
```

The computer looks smart, but it only follows the **rules we gave it**.

---

### AI is not new

- The field was named back in **1956**
- **Deep Blue** beat the world chess champion in **1997**
- **Game AI has been part of our lives ever since**

---

## 2. Machine Learning

Hand-written rules work for a paddle. But how would you write the rules for:

- Is this email **spam**?
- What's in this **photo**?
- What will this house **cost**?

There are too many cases to write by hand.

---

### The idea: let the machine find the rules

Instead of writing the rules, we give the computer **lots of examples** and let it find the **pattern** itself.

This is **Machine Learning (ML)**: AI that **learns from data**.

---

### A pattern in numbers

We show the machine houses we already know the price of:

| Size (m²) | Price     |
| :-------- | :-------- |
| 50        | $100,000  |
| 100       | $200,000  |
| 150       | $300,000  |

It finds the pattern: **price ≈ size × 2,000**.

---

### Then it predicts

A house it has **never seen**:

| Size (m²) | Price    |
| :-------- | :------- |
| 120       | **?**    |

Using the pattern it learned: 120 × 2,000 = **$240,000** ✅

Nobody told it this rule. It learned it from the examples.

---

### Traditional code vs machine learning

❌ **Traditional code**: we give **rules + data**, and get **answers**

✅ **Machine learning**: we give **data + answers**, and get the **rules** (the pattern)

---

### How a machine learns

1. **Collect** lots of examples (the **training data**)
2. **Train**: the machine looks for patterns in them
3. **Predict**: give it something new, and it uses the pattern

More (and better) data usually means better patterns.

---

### ML is already around you

- **Spam filter**: learned from millions of emails
- **Netflix**: learned what people like you watch
- **Face unlock**: learned what your face looks like

---

## 3. Deep Learning

Finding "price ≈ size × 2,000" is easy. But what about a **photo**?

A picture is millions of pixels. The pattern for "this is a cat" is far too complex to spot with a simple formula.

We need something more powerful.

---

### Neural networks

**Deep Learning** is machine learning that uses **neural networks**.

A neural network is made of many small units (**neurons**) connected together, **loosely inspired by the brain**.

The neurons are arranged in **layers**.

---

### Why "deep"?

**Deep** = **many layers**.

Each layer learns something a little more advanced than the one before.

Recognizing a cat:

1. **First layers** → edges and lines
2. **Middle layers** → shapes: eyes, ears, whiskers
3. **Last layers** → "that's a cat"

---

### Why did it take off recently?

Deep learning ideas are old. It exploded when two things arrived:

- **Lots of data** (the internet, phones, cameras)
- **Powerful hardware** (GPUs) to train huge networks

---

### Deep learning is behind

- Face recognition and photo tagging
- Voice assistants and speech-to-text
- Translation apps
- Self-driving cars

---

## 4. What Is an LLM?

Deep learning can work with photos and sound. What if we point it at **human language**?

Now think about **ChatGPT**. Could we write it with `if / else` rules? Nobody can write a rule for **every** possible question.

---

### LLM = Large Language Model

- **Large** → trained on a massive amount of text, and a huge model in size
- **Language** → it works with human language (and code)
- **Model** → a program that learned patterns from data, instead of following hand-written rules

Examples: **GPT**, **Claude**, **Gemini**, **Llama**.

---

### It's just what we've learned so far

- **Machine learning** → it learned patterns from data
- **Deep learning** → it's a huge neural network
- **The data** → an enormous amount of text (books, websites, code)

An LLM is deep learning applied to **language**.

---

### Its core job: predict the next word

Your phone keyboard suggests the next word:

> "See you..." → **tomorrow**

An LLM does the same thing, but it has learned from a big part of the internet, so it predicts far better.

---

### One word at a time

To answer a question, the LLM:

1. Reads your prompt
2. Predicts the **most likely next word**
3. Adds it, then predicts the next one
4. Repeats until the answer is complete

That's how a full paragraph appears, word after word.

---

### It generates, it doesn't look up

❌ **Search engine**: finds an existing page and shows it to you

✅ **LLM**: **creates** a new answer, word by word, based on patterns it learned

That's why we call it **Generative AI**.

---

## 5. RAG

Imagine asking ChatGPT:

> "What is **our company's** refund policy?"

It has never seen your company files. So it either says "I don't know", or worse, it **makes up** a confident answer.

It also doesn't know anything that happened after it finished training.

---

### An exam analogy

📕 **Closed-book exam**: you can only use what you memorized

📖 **Open-book exam**: you can look up the answer in your notes

A plain LLM takes a closed-book exam. **RAG** gives it an open book.

---

### RAG = Retrieval-Augmented Generation

- **Retrieval** → find the relevant information in your documents
- **Augmented** → add that information to the prompt
- **Generation** → the LLM writes the answer using it

---

### How it works

1. You **ask** a question
2. The system **searches your documents** for the relevant parts
3. It sends the **question + those parts** to the LLM
4. The LLM **answers using them**

---

### What the LLM actually receives

```text
Use the document below to answer.

Document: "Refunds are accepted within 30 days
of purchase with a valid receipt."

Question: What is our refund policy?
```

Answer: *"You can get a refund within 30 days, with a receipt."* ✅

---

### Why use RAG?

- ✅ Works with **your private data**
- ✅ Uses **up-to-date** information
- ✅ Fewer **made-up answers**
- ✅ Can **point to the source** it used

---

## 6. Prompt Engineering

A **prompt** is the text we give the model.

The model only knows what's in the prompt (plus what it learned in training). So **how we ask matters**.

**Prompt engineering** = writing prompts that get better answers.

---

### Bad prompt vs good prompt

❌ `Write about dogs`

✅ `Write 3 short bullet points about why dogs make good pets, for a 10-year-old`

The second one tells the model **what**, **how much**, and **for whom**.

---

### Zero-shot prompting

We just ask. **No examples.**

```text
Classify this review as positive or negative:
"The battery dies in an hour."
```

Answer: *Negative*

Works well for simple, common tasks.

---

### Few-shot prompting

We show the model **a few examples** first, so it copies the pattern.

```text
"I love it!"        → Positive
"Total waste of money" → Negative
"Works great"       → Positive
"The battery dies in an hour" →
```

Answer: *Negative*

Great when you want a **specific format or style**.

---

### Tips for better prompts

- **Give a role**: "You are a friendly math teacher"
- **Give context**: who it's for, and why
- **Ask for a format**: bullet points, a table, JSON
- **Be specific**: length, tone, level

---

### Prompting is a conversation

Your first prompt rarely gives the perfect answer.

1. Try a prompt
2. Look at the result
3. **Refine** it and try again

---

# The best way to understand AI is to use it, then double-check it

## **[badrsoliman.com](https://www.badrsoliman.com)**
