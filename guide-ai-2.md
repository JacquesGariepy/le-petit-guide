# Local LLMs - The Complete Guide

> A comprehensive, production-ready guide to running large language models locally

**Version:** 2.0  
**Last Updated:** November 2025  
**Target Audience:** Developers, ML Engineers, and enthusiasts running LLMs on local hardware

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Fundamentals](#fundamentals)
3. [Architecture Deep Dive](#architecture-deep-dive)
4. [Memory & Performance Optimization](#memory--performance-optimization)
5. [Deployment & Serving](#deployment--serving)
6. [Advanced Topics](#advanced-topics)
7. [Troubleshooting](#troubleshooting)
8. [Ecosystem & Tools](#ecosystem--tools)
9. [Use Cases & Patterns](#use-cases--patterns)
10. [Reference Tables](#reference-tables)
11. [Legal & Ethical Considerations](#legal--ethical-considerations)
12. [Glossary](#glossary)

---

## Quick Start

**Get a model running in 5 minutes:**

### Option 1: Ollama (Easiest)
```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Run a 7B model
ollama run llama3.2:7b

# Or run Mistral
ollama run mistral:7b-instruct
```

### Option 2: llama.cpp (Most Flexible)
```bash
# Clone and build
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make -j

# Download a GGUF model (example: Mistral 7B Q4)
wget https://huggingface.co/TheBloke/Mistral-7B-Instruct-v0.2-GGUF/resolve/main/mistral-7b-instruct-v0.2.Q4_K_M.gguf

# Run inference
./main -m mistral-7b-instruct-v0.2.Q4_K_M.gguf -p "Explain quantum computing in simple terms:" -n 256
```

### Option 3: Transformers + PyTorch (Most Control)
```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

# Load model and tokenizer
model_name = "mistralai/Mistral-7B-Instruct-v0.2"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto",
    torch_dtype=torch.float16,
    load_in_4bit=True,  # 4-bit quantization
)

# Generate
messages = [{"role": "user", "content": "Explain quantum computing simply"}]
inputs = tokenizer.apply_chat_template(messages, return_tensors="pt").to(model.device)
outputs = model.generate(inputs, max_new_tokens=256, temperature=0.7)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

**Hardware Requirements Quick Reference:**

| Model Size | Minimum VRAM (FP16) | Recommended VRAM (4-bit) | Example GPU |
|-----------|---------------------|-------------------------|-------------|
| 7B | 14GB | 6-8GB | RTX 3060 12GB, RTX 4060 Ti 16GB |
| 13B | 26GB | 10-12GB | RTX 4070 Ti, RTX 4080 |
| 34B | 68GB | 24-28GB | RTX 4090, A5000 |
| 70B | 140GB | 40-48GB | 2x RTX 4090, A100 80GB |

---

## Fundamentals

### What is Inference?

**Inference** is the process of using a trained model's weights to make predictions. For language models:

- **Input**: Your text prompt (converted to tokens)
- **Process**: Model computes probabilities for the next token
- **Output**: Generated text, one token at a time
- **Key insight**: Each token depends on all previous tokens in the sequence

```
Input: "The cat sat on the"
Token 1: "The" â†’ Model predicts â†’ "cat" (high probability)
Token 2: "The cat" â†’ Model predicts â†’ "sat" (high probability)
Token 3: "The cat sat" â†’ Model predicts â†’ "on" (high probability)
Token 4: "The cat sat on" â†’ Model predicts â†’ "the" (high probability)
Token 5: "The cat sat on the" â†’ Model predicts â†’ "mat" (likely)
```

This is called **autoregressive generation**: each step depends on all previous steps.

### Tokens: The Currency of LLMs

**Tokens â‰  Words**. They're subword chunks that represent text.

#### Tokenization Examples
```python
# Using tiktoken (GPT tokenizer)
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")

# Simple words
enc.encode("hello")              # [15339] â†’ 1 token
enc.encode("internationalization")  # [98507, 2065, 2065] â†’ 3 tokens (example)

# Punctuation and spaces matter
enc.encode("hello world")        # [15339, 1917] â†’ 2 tokens
enc.encode("hello  world")       # [15339, 220, 1917] â†’ 3 tokens (double space)

# Code is token-expensive
enc.encode("def fibonacci(n):")  # Multiple tokens per character sometimes
```

#### Common Tokenizer Types

1. **BPE (Byte Pair Encoding)**
   - Used by: GPT-2, GPT-3, GPT-4, LLaMA
   - Merges frequent character/subword pairs iteratively
   - Good compression, handles out-of-vocabulary well

2. **SentencePiece**
   - Used by: T5, ALBERT, XLNet, many multilingual models
   - Language-agnostic (works on raw bytes)
   - Treats spaces as normal characters

3. **WordPiece**
   - Used by: BERT, DistilBERT
   - Similar to BPE, optimized for likelihood

#### Context Window

The **context window** is the maximum number of tokens a model can process at once.

```
Examples:
- GPT-3: 4,096 tokens (~3,000 words)
- GPT-4: 8,192 / 32,768 / 128,000 tokens
- Claude 3: 200,000 tokens
- Gemini 1.5 Pro: 2,000,000 tokens (2M!)
- LLaMA 2: 4,096 tokens
- Mistral: 8,192 tokens (with sliding window of 4,096)
- LLaMA 3: 8,192 tokens
- LLaMA 3.1: 128,000 tokens
```

**Longer context = More VRAM for KV cache + Slower decode speed**

### Model Weights: The Learned Knowledge

**Model parameters** are the billions of numbers (weights) that encode all the model's knowledge:
- Patterns in language
- Facts about the world
- Reasoning capabilities
- Code syntax and semantics
- Common sense

#### Parameter Scales
```
7B parameters â‰ˆ 7 billion numbers
- Each stored as FP32 (4 bytes): 28GB
- Each stored as FP16 (2 bytes): 14GB
- Each stored as INT8 (1 byte): 7GB
- Each stored as INT4 (0.5 bytes): 3.5GB
```

**Important**: Parameter count includes ALL learnable weights:
- Embedding layers (token â†’ vector)
- Attention weights (Q, K, V projections)
- MLP/FFN weights
- Layer norms
- Output projection (vocabulary head)

#### Model Size Comparison

| Model | Parameters | Release Date | Notable Features |
|-------|-----------|--------------|------------------|
| GPT-2 | 1.5B | 2019 | First large open model |
| GPT-3 | 175B | 2020 | Few-shot learning breakthrough |
| LLaMA | 7B-65B | 2023 | Efficient, open weights |
| LLaMA 2 | 7B-70B | 2023 | Commercial license, chat tuned |
| Mistral | 7B | 2023 | Sliding window, best-in-class 7B |
| Mixtral | 8x7B (47B active) | 2023 | Mixture of Experts (MoE) |
| LLaMA 3 | 8B-70B | 2024 | Improved tokenizer, performance |
| LLaMA 3.1 | 8B-405B | 2024 | 128K context, function calling |

### Anatomy of a Model

A complete model consists of:

1. **Architecture Definition**
   - Transformer skeleton (layers, attention heads, dimensions)
   - Positional encoding scheme (RoPE, Alibi, etc.)
   - Attention mechanism (MHA, MQA, GQA)
   - Activation functions (GELU, SwiGLU, etc.)

2. **Weights (Parameters)**
   - Billions of learned numbers
   - Stored in tensors of various shapes
   - Different precision levels available (FP32, FP16, INT8, INT4)

3. **Tokenizer**
   - Vocabulary (typically 32k-100k+ tokens)
   - Encoding/decoding rules
   - Special tokens (BOS, EOS, PAD, etc.)

4. **Configuration Metadata**
   - Model hyperparameters
   - Training details
   - Intended use and limitations
   - License information

5. **Chat Template (for instruct/chat models)**
   - How to format conversations
   - System/user/assistant message markers
   - Critical for proper behavior

### Generation: Predicting Token by Token

Every inference step follows this pattern:

```python
sequence = encode(prompt)  # Convert text to token IDs
for _ in range(max_tokens):
    logits = model(sequence)              # Run transformer
    probs = softmax(logits[-1])           # Get probabilities for next token
    next_token = sample(probs, strategy)  # Pick next token
    sequence.append(next_token)           # Add to sequence
    if next_token == EOS:                 # Stop if end-of-sequence
        break
return decode(sequence)                   # Convert back to text
```

**Key points:**
- Generation is **sequential**: must wait for token N before computing token N+1
- Each token requires a **full forward pass** through the model
- The model "re-reads" the entire sequence each time (via KV cache optimization)
- This is why generation is measured in **tokens/second**, not tokens/batch

#### Decoding Strategies

How to pick the next token from probability distribution:

##### 1. Greedy Decoding
```python
next_token = argmax(probs)  # Always pick highest probability
```
- **Pros**: Deterministic, fast
- **Cons**: Repetitive, boring, robotic
- **Use case**: Rarely used in practice

##### 2. Temperature Sampling
```python
# temperature = 0.7 (default good value)
adjusted_logits = logits / temperature
probs = softmax(adjusted_logits)
next_token = sample(probs)
```
- **temperature = 0.0**: greedy (always max)
- **temperature = 0.7**: balanced (default for chat)
- **temperature = 1.0**: sample from true distribution
- **temperature = 2.0**: very random, creative
- **Higher temp**: more randomness, creativity, potential nonsense
- **Lower temp**: more focused, conservative, potentially repetitive

##### 3. Top-k Sampling
```python
# k = 50 (typical value)
top_k_probs, top_k_indices = probs.topk(k)
next_token = sample(top_k_probs)
```
- Limits sampling to top k most likely tokens
- Prevents sampling from very unlikely tokens
- **k = 50**: balanced
- **k = 1**: greedy
- **k = vocab_size**: no filtering

##### 4. Top-p (Nucleus) Sampling
```python
# p = 0.9 (typical value)
sorted_probs, sorted_indices = probs.sort(descending=True)
cumsum = sorted_probs.cumsum()
nucleus = sorted_probs[cumsum <= p]
next_token = sample(nucleus)
```
- Dynamic cutoff: includes smallest set of tokens with cumulative probability â‰¥ p
- Adapts to confidence: narrow when model is confident, wider when uncertain
- **p = 0.9**: balanced (most common)
- **p = 1.0**: no filtering
- **p = 0.5**: very conservative

##### 5. Advanced Techniques

**Repetition Penalty**
```python
# penalty = 1.2 (typical)
for token in previously_generated:
    logits[token] /= penalty
```

**No-repeat N-gram**
- Blocks sequences that appeared in last N tokens
- Prevents "I like cats. I like cats. I like cats."

**Typical Sampling**
- Filters tokens based on conditional entropy
- More principled than top-p for some tasks

**Best Practices:**
```python
# Good defaults for chat/general use
temperature = 0.7
top_p = 0.9
top_k = 50
repetition_penalty = 1.1

# For creative writing
temperature = 1.0
top_p = 0.95

# For code generation or factual tasks
temperature = 0.2
top_p = 0.9
repetition_penalty = 1.0  # Less penalty

# For maximum determinism (with seed)
temperature = 0.0  # Greedy
seed = 42
```

---

## Architecture Deep Dive

### The Transformer: Engine of Modern LLMs

Almost every modern LLM uses a **Transformer architecture**, specifically the **decoder-only** variant.

#### Historical Context

- **2017**: "Attention is All You Need" paper introduces Transformer
  - Encoder-decoder architecture (for translation)
- **2018**: GPT (decoder-only) and BERT (encoder-only) variants emerge
- **2019+**: Decoder-only becomes dominant for generative tasks

#### Why Decoder-Only?

Decoder-only transformers are optimized for **autoregressive generation**:
- Each token attends to all previous tokens (causal masking)
- No need for separate encoder
- Simpler, more efficient for text generation

### Inside a Transformer Layer

Each layer in the stack applies these operations:

```
Input Tokens (embeddings)
    â†“
[Layer Norm]
    â†“
[Self-Attention]  â† Decides which previous tokens matter
    â†“
[Residual Connection] (+)
    â†“
[Layer Norm]
    â†“
[Feed-Forward Network (MLP)]  â† Processes information
    â†“
[Residual Connection] (+)
    â†“
Output (to next layer or final projection)
```

#### 1. Self-Attention Mechanism

**Goal**: Let each token "look at" previous tokens and decide which are relevant.

##### Mathematical Formulation

For a sequence of tokens with embeddings X:

```
Q = X Ã— W_Q  (Query: "what am I looking for?")
K = X Ã— W_K  (Key: "what do I contain?")
V = X Ã— W_V  (Value: "what information do I carry?")

Attention(Q, K, V) = softmax(Q Ã— K^T / âˆšd_k) Ã— V
```

##### Attention Variants

**Multi-Head Attention (MHA)** - Original
```python
# Each head learns different patterns
# Example: 32 heads, each with dimension 128
# Total: 32 Ã— 128 = 4096 dimensions

for head in heads:
    Q_h, K_h, V_h = project(X, head)
    attention_h = attention(Q_h, K_h, V_h)
output = concat(all_heads) Ã— W_O
```

**Multi-Query Attention (MQA)** - Memory Efficient
```python
# Single K, V shared across all heads
# Massive KV cache savings (32Ã— smaller for 32 heads!)
# Used by: Falcon, StarCoder

Q = X Ã— W_Q  # Multiple heads
K = X Ã— W_K  # Single shared
V = X Ã— W_V  # Single shared
```

**Grouped-Query Attention (GQA)** - Balanced
```python
# Groups of heads share K, V
# Middle ground: memory efficiency + quality
# Used by: LLaMA 2, Mistral

# Example: 32 heads, 8 groups â†’ 4 heads per group
# 8Ã— smaller KV cache vs MHA
```

**Performance Comparison:**
| Attention Type | KV Cache Size | Quality | Speed | Used By |
|---------------|---------------|---------|-------|---------|
| MHA | 1.0Ã— (baseline) | Best | Slower | GPT-3, LLaMA 1 |
| GQA | 0.125Ã— - 0.25Ã— | Very Good | Fast | LLaMA 2, Mistral |
| MQA | 0.03Ã— - 0.06Ã— | Good | Fastest | Falcon, StarCoder |

#### 2. Positional Encoding

Transformers have no inherent sense of position. Positional encoding adds order information.

##### RoPE (Rotary Position Embedding)

Most modern LLMs use RoPE:
- Encodes position by rotating Q and K vectors
- Naturally handles relative positions
- Extrapolates to longer sequences than seen in training
- Used by: LLaMA, PaLM, GPT-NeoX, Mistral

```python
# Simplified RoPE concept
def apply_rope(q, k, position):
    # Rotate query and key by position-dependent angle
    q_rotated = rotate(q, theta * position)
    k_rotated = rotate(k, theta * position)
    return q_rotated, k_rotated
```

##### ALiBi (Attention with Linear Biases)

Alternative approach:
- Adds position-dependent bias to attention scores
- Very good extrapolation to long sequences
- Used by: BLOOM, MPT

##### Other Approaches

- **Absolute**: Add position embedding to input (original Transformer, GPT-2)
- **Relative**: Explicitly model distance between positions

#### 3. Feed-Forward Network (MLP)

After attention, each token is processed independently through an MLP:

```python
# Standard FFN
hidden = GELU(Linear(x, 4 * d_model))  # Expand 4Ã—
output = Linear(hidden, d_model)        # Project back

# SwiGLU (used by LLaMA, PaLM)
gate = Sigmoid(Linear(x, intermediate))
hidden = gate * GELU(Linear(x, intermediate))
output = Linear(hidden, d_model)
```

**Key points:**
- Typically expands dimension by 4Ã— (e.g., 4096 â†’ 16384)
- Takes ~66% of model parameters and compute
- Each token processed independently (no interaction)

#### 4. Layer Normalization

Stabilizes training and inference:

```python
# LayerNorm before attention/FFN (Pre-LN, modern standard)
x = x + Attention(LayerNorm(x))
x = x + FFN(LayerNorm(x))
```

Variants:
- **LayerNorm**: Standard (LLaMA, GPT)
- **RMSNorm**: Simpler, slightly faster (LLaMA 2, Mistral)

#### 5. Residual Connections

Skip connections that add input to output:
```python
# Prevents vanishing gradients in deep networks
output = input + transformation(input)
```

Critical for training deep networks (30-100+ layers).

### Stacking Layers: Building Depth

Modern LLMs stack these layers many times:

```
Token Embeddings
    â†“
Positional Encoding (RoPE applied in attention)
    â†“
[Transformer Layer 1]
    â†“
[Transformer Layer 2]
    â†“
    ...
    â†“
[Transformer Layer N]  (N = 32, 40, 80+ layers)
    â†“
Final Layer Norm
    â†“
Output Projection (vocabulary size)
    â†“
Logits â†’ Sample â†’ Next Token
```

**Layer counts by model:**
- GPT-2 Small (125M): 12 layers
- GPT-3 (175B): 96 layers
- LLaMA 7B: 32 layers
- LLaMA 65B: 80 layers
- LLaMA 3 70B: 80 layers

**More layers** = More capacity to build hierarchical representations:
- Early layers: syntax, simple patterns
- Middle layers: semantics, relations
- Late layers: high-level reasoning, task-specific features

### Key Architecture Innovations

#### Sliding Window Attention (Mistral)

Instead of attending to ALL previous tokens:
```
Window size = 4096 tokens
Each token attends to 4096 previous tokens
Layer 1: sees 4K tokens
Layer 2: sees 8K tokens (through cascading)
Layer 32: sees ~128K tokens effectively
```

**Benefits:**
- Constant memory/compute per token
- Enables longer effective context
- Still theoretically 32K+ context

#### Mixture of Experts (MoE)

Used by Mixtral, GPT-4 (rumored):

```python
# Instead of one large FFN, have many expert FFNs
experts = [FFN_1, FFN_2, ..., FFN_8]

# Route each token to top-k experts
router_logits = Router(token)
top_k_experts = topk(router_logits, k=2)

# Combine expert outputs
output = sum(weight_i * expert_i(token) for i in top_k_experts)
```

**Mixtral 8x7B:**
- 8 experts of 7B parameters each
- Only 2 experts active per token
- Total params: 47B, but only ~13B active per token
- Performance of 70B model at cost of 13B inference

**Benefits:**
- Higher capacity without proportional compute increase
- Specialization: experts learn different skills
- Efficient scaling

**Challenges:**
- Routing overhead
- Load balancing across experts
- Larger memory footprint (all experts in VRAM)

### Architecture Families

#### LLaMA Family
```
Architecture: Decoder-only Transformer
- Pre-normalization (RMSNorm)
- SwiGLU activation
- RoPE embeddings
- GQA (LLaMA 2+)

Variants:
- LLaMA 1: 7B, 13B, 33B, 65B
- LLaMA 2: 7B, 13B, 70B (chat and base)
- LLaMA 3: 8B, 70B (405B research preview)
```

#### Mistral Family
```
Architecture: LLaMA-based with innovations
- Sliding Window Attention (4K window)
- GQA
- RoPE
- RMSNorm

Variants:
- Mistral 7B (base and instruct)
- Mixtral 8x7B (MoE)
- Mixtral 8x22B (MoE)
```

#### Falcon
```
Architecture: Unique optimizations
- Multi-Query Attention (MQA)
- Parallel attention + FFN
- ALiBi positional embeddings

Variants:
- Falcon 7B, 40B, 180B
```

#### GPT-NeoX / Pythia
```
Architecture: EleutherAI's GPT-3 reproduction
- Rotary embeddings
- Parallel attention
- Various sizes for research

Variants:
- Pythia: 70M - 12B (for research)
- GPT-NeoX-20B
```

---

## Memory & Performance Optimization

### The VRAM Equation

Running a model locally requires fitting these in GPU memory:

```
Total VRAM = Model Weights + KV Cache + Activations + Overhead
```

#### 1. Model Weights

**Base calculation:**
```
FP32: params Ã— 4 bytes
FP16/BF16: params Ã— 2 bytes
INT8: params Ã— 1 byte
INT4/NF4: params Ã— 0.5 bytes
```

**Examples (7B model):**
```
FP32:    7B Ã— 4 = 28 GB
FP16:    7B Ã— 2 = 14 GB
INT8:    7B Ã— 1 = 7 GB
INT4:    7B Ã— 0.5 = 3.5 GB
```

**Real-world overhead:** Add 10-30% for:
- PyTorch overhead
- CUDA context
- Intermediate tensors
- Runtime buffers

**Practical requirements:**
```
7B FP16:  14GB â†’ Need 16GB+ VRAM
7B INT4:  3.5GB â†’ Need 6GB+ VRAM (with KV cache)
13B INT4: 6.5GB â†’ Need 12GB+ VRAM
70B INT4: 35GB â†’ Need 48GB+ VRAM (2Ã— A6000, A100 80GB)
```

#### 2. KV Cache: The Hidden Memory Consumer

The KV cache stores attention keys and values for all previous tokens.

**Formula:**
```
KV_size = 2 Ã— n_layers Ã— n_heads Ã— head_dim Ã— seq_len Ã— precision

Simplified (for estimation):
KV_size â‰ˆ 2 Ã— n_layers Ã— d_model Ã— seq_len Ã— precision

Example (LLaMA 2 7B, 4K context):
- 32 layers
- 4096 hidden dimension
- 4096 sequence length
- FP16 (2 bytes)

KV = 2 Ã— 32 Ã— 4096 Ã— 4096 Ã— 2 bytes
   = 2,147,483,648 bytes
   = 2 GB

For 32K context: 16 GB just for KV cache!
```

**KV Cache Memory by Model:**

| Model | Layers | Hidden Dim | 4K Context | 32K Context | 128K Context |
|-------|--------|-----------|-----------|-------------|--------------|
| LLaMA 7B | 32 | 4096 | 2 GB | 16 GB | 64 GB |
| LLaMA 13B | 40 | 5120 | 3.1 GB | 25 GB | 100 GB |
| LLaMA 70B | 80 | 8192 | 10 GB | 80 GB | 320 GB |

**KV Cache Optimizations:**

1. **Quantization** (8-bit, 4-bit)
   ```
   INT8 KV cache: 50% memory reduction
   INT4 KV cache: 75% memory reduction
   Quality loss: minimal for most tasks
   ```

2. **Multi-Query / Grouped-Query Attention**
   ```
   MHA: 32 heads â†’ 32Ã— K, V tensors
   GQA (4 groups): 4Ã— K, V tensors â†’ 8Ã— less memory
   MQA: 1Ã— K, V tensors â†’ 32Ã— less memory
   ```

3. **Paged Attention** (vLLM)
   ```
   - Breaks KV cache into pages
   - Enables efficient batching
   - Reduces fragmentation
   - Massive throughput gains (2-24Ã—)
   ```

4. **FlashAttention / FlashAttention-2**
   ```
   - Fused attention kernel
   - 2-4Ã— faster than standard attention
   - Lower memory usage
   - No quality loss
   ```

#### 3. Quantization: The Memory-Speed Trade-off

Quantization reduces precision to save memory and increase speed.

##### Precision Formats

| Format | Bytes/Param | Range | Use Case |
|--------|-------------|-------|----------|
| FP32 | 4 | Â±3.4Ã—10Â³â¸ | Training baseline |
| FP16 | 2 | Â±65,504 | Standard inference |
| BF16 | 2 | Â±3.4Ã—10Â³â¸ (less precision) | Training (stable) |
| INT8 | 1 | -128 to 127 | 2Ã— compression |
| INT4 | 0.5 | -8 to 7 | 4Ã— compression |
| NF4 | 0.5 | Normal distribution optimized | Best 4-bit quality |

##### Quantization Methods

**1. Post-Training Quantization (PTQ)**

Simply convert weights after training:

```python
# Dynamic quantization (fast, decent quality)
model_int8 = torch.quantization.quantize_dynamic(
    model, {torch.nn.Linear}, dtype=torch.qint8
)
```

**2. GPTQ (Accurate, One-shot)**

- Uses Hessian information to minimize error
- One-shot: quantize without training
- Very good quality, especially 4-bit
- Format: `.safetensors` with quantization metadata

```python
from transformers import AutoModelForCausalLM

model = AutoModelForCausalLM.from_pretrained(
    "TheBloke/Llama-2-7B-GPTQ",
    device_map="auto",
    revision="gptq-4bit-32g-actorder_True"
)
```

**3. AWQ (Activation-Aware Weight Quantization)**

- Protects important weights based on activation patterns
- Better than GPTQ for some models
- Slightly better quality for same bit-width

**4. GGUF / GGML (llama.cpp format)**

Quantization formats for llama.cpp:

```
Q2_K: 2-bit (very lossy, not recommended)
Q3_K: 3-bit
Q4_0: 4-bit, older format
Q4_K_S: 4-bit, small quantization blocks (balanced)
Q4_K_M: 4-bit, medium (good default)
Q5_K: 5-bit (better quality)
Q6_K: 6-bit (minimal loss)
Q8_0: 8-bit (excellent quality)
F16: FP16 (full quality)
```

**Rule of thumb:**
- `Q4_K_M`: Best default for most users
- `Q5_K_S` / `Q5_K_M`: Better quality, slight memory increase
- `Q8_0`: Minimal quality loss, 2Ã— memory of Q4

**5. QLoRA / PEFT Quantization**

For fine-tuning:
```python
from transformers import BitsAndBytesConfig

bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,
)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map="auto",
)
```

##### Quality Impact by Task

| Task Type | Q4 Impact | Q8 Impact |
|-----------|-----------|-----------|
| Chat/General | Minimal | Nearly zero |
| Summarization | Minimal | Nearly zero |
| Creative Writing | Small | Nearly zero |
| Code Generation | Moderate | Minimal |
| Math/Logic | Moderate-High | Small |
| Exact Recall | High | Moderate |

**Best Practice:**
- Start with Q4_K_M or 4-bit NF4
- Upgrade to Q5/Q6 or INT8 if quality issues
- Use FP16 for math-heavy or professional use

### Hardware Considerations

#### CPU vs GPU

**CPU Inference:**
- **Pros**: Works everywhere, no special hardware
- **Cons**: 10-100Ã— slower than GPU
- **Use case**: Tiny models (<3B), or no alternative
- **Optimization**: Use quantized GGUF with llama.cpp

**GPU Inference:**
- **Pros**: 10-100Ã— faster, enables real-time use
- **Cons**: Requires NVIDIA/AMD GPU with sufficient VRAM
- **Use case**: Standard for 7B+ models

**Metal (Mac M1/M2/M3):**
- **Pros**: Unified memory (share RAM), efficient
- **Cons**: Slower than high-end NVIDIA GPUs
- **Use case**: Great for local development on Mac

#### GPU Recommendations by Use Case

**Casual User (7B models)**
- RTX 3060 12GB: ~$300
- RTX 4060 Ti 16GB: ~$500
- Mac M1/M2 16GB+: Use existing hardware

**Enthusiast (13B models)**
- RTX 4070 Ti 12GB: ~$750
- RTX 4080 16GB: ~$1,100
- Mac M2 Max 32GB: ~$2,000

**Professional (34B models)**
- RTX 4090 24GB: ~$1,600
- RTX A5000 24GB: ~$2,000
- Mac M2 Ultra 64GB: ~$4,000

**Enterprise (70B+ models)**
- 2Ã— RTX 4090 48GB total: ~$3,200
- A100 40GB/80GB: ~$10,000-$15,000
- H100 80GB: ~$30,000+

#### Multi-GPU Strategies

**1. Tensor Parallelism**
- Split model layers across GPUs
- All GPUs work on same batch
- Requires fast interconnect (NVLink)
- Best for latency

**2. Pipeline Parallelism**
- Different layers on different GPUs
- Sequential processing
- Works with slower interconnects
- Good for throughput

**3. Naive Model Parallelism**
```python
# PyTorch device_map (automatic)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto",  # Automatically splits across GPUs
    max_memory={0: "22GB", 1: "22GB"}  # Specify limits
)
```

### Performance Metrics

#### Tokens per Second (tokens/s)

Primary speed metric for generation.

**Typical Performance (RTX 4090, FP16):**
```
LLaMA 7B:   60-90 tokens/s
LLaMA 13B:  35-50 tokens/s
LLaMA 34B:  15-25 tokens/s
LLaMA 70B:  8-12 tokens/s (with offloading)
```

**With 4-bit quantization:**
```
LLaMA 7B:   80-120 tokens/s
LLaMA 13B:  50-70 tokens/s
LLaMA 34B:  25-35 tokens/s
```

**Factors affecting speed:**
1. **Model size**: Bigger = slower
2. **Quantization**: Lower precision = faster
3. **Context length**: Longer = slower decode
4. **Batch size**: Larger = better throughput, worse latency
5. **Hardware**: Better GPU = faster
6. **Attention implementation**: FlashAttention = 2-4Ã— faster

#### Prefill vs Decode

**Prefill (Processing Prompt):**
- Processes all input tokens at once
- Compute-bound (can parallelize)
- Fast: 1000s of tokens/second
- FLOPS-limited

**Decode (Generating Output):**
- Generates one token at a time
- Memory-bound (limited by bandwidth)
- Slow: 10-100 tokens/second
- Bandwidth-limited

**Example timings:**
```
Prompt: 1000 tokens
Prefill time: 0.5 seconds (2000 tokens/s)
Decode: 100 tokens
Decode time: 2 seconds (50 tokens/s)

Total: 2.5 seconds for 100 output tokens
Time-to-first-token (TTFT): 0.5 seconds
```

#### Batching Trade-offs

**Batch Size = 1 (Single user):**
- Lowest latency
- Poor GPU utilization
- Good for interactive chat

**Batch Size = 8-32 (Multi-user):**
- Higher throughput (tokens/s across all users)
- Higher latency per request
- Better GPU utilization
- Good for serving many users

**vLLM with Paged Attention:**
- Dynamic batching
- Near-optimal utilization
- 2-24Ã— throughput vs naive batching

---

## Deployment & Serving

### Serving Architectures

#### 1. Simple CLI Script

**Pros**: Easy, full control, quick testing
**Cons**: No API, no multi-user, manual management

```python
# simple_inference.py
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "mistralai/Mistral-7B-Instruct-v0.2"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto",
    torch_dtype="auto",
    load_in_4bit=True,
)

while True:
    prompt = input("User: ")
    inputs = tokenizer.apply_chat_template(
        [{"role": "user", "content": prompt}],
        return_tensors="pt"
    ).to(model.device)
    
    outputs = model.generate(
        inputs,
        max_new_tokens=512,
        temperature=0.7,
        top_p=0.9,
        do_sample=True,
    )
    
    response = tokenizer.decode(outputs[0], skip_special_tokens=True)
    print(f"Assistant: {response}")
```

#### 2. llama.cpp Server (OpenAI-Compatible API)

**Pros**: Fast, efficient, OpenAI-compatible, easy deployment
**Cons**: Limited to GGUF models, fewer features than Python solutions

```bash
# Build server
cd llama.cpp
make server -j

# Run server
./server \
  -m models/mistral-7b-instruct-v0.2.Q4_K_M.gguf \
  -c 4096 \
  --host 0.0.0.0 \
  --port 8080 \
  -ngl 35  # Offload 35 layers to GPU

# Use with OpenAI client
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mistral",
    "messages": [{"role": "user", "content": "Hello!"}],
    "temperature": 0.7
  }'
```

**Python client:**
```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8080/v1", api_key="not-needed")

response = client.chat.completions.create(
    model="mistral",
    messages=[{"role": "user", "content": "Explain quantum computing"}],
    temperature=0.7,
)

print(response.choices[0].message.content)
```

#### 3. vLLM (Production-Grade Serving)

**Pros**: Best throughput, efficient batching, production-ready, OpenAI-compatible
**Cons**: NVIDIA only, more complex setup

```bash
# Install
pip install vllm

# Run server
python -m vllm.entrypoints.openai.api_server \
  --model mistralai/Mistral-7B-Instruct-v0.2 \
  --dtype auto \
  --api-key token-abc123 \
  --host 0.0.0.0 \
  --port 8000

# Supports same OpenAI API as above
```

**Performance comparison:**
```
Scenario: 100 concurrent users

Naive (batch=1):  50 tokens/s total
HF Transformers:  150 tokens/s total
vLLM:            1200 tokens/s total  â† 8-24Ã— improvement!
```

**Advanced vLLM config:**
```python
from vllm import LLM, SamplingParams

llm = LLM(
    model="mistralai/Mistral-7B-Instruct-v0.2",
    tensor_parallel_size=2,  # Use 2 GPUs
    gpu_memory_utilization=0.9,
    max_model_len=8192,
    quantization="awq",  # Use AWQ quantization
)

sampling_params = SamplingParams(
    temperature=0.7,
    top_p=0.9,
    max_tokens=512,
)

outputs = llm.generate(["Explain quantum computing"], sampling_params)
```

#### 4. Text Generation WebUI (Oobabooga)

**Pros**: User-friendly GUI, many features, extensions, good for experimentation
**Cons**: Not ideal for production API, heavier resource usage

```bash
# Install
git clone https://github.com/oobabooga/text-generation-webui
cd text-generation-webui
./start_linux.sh  # or start_windows.bat, start_macos.sh

# Access at http://localhost:7860
```

**Features:**
- Web UI for chat
- Model management
- Multiple backend (transformers, llama.cpp, ExLlama)
- Extensions (RAG, TTS, etc.)
- OpenAI-compatible API mode

#### 5. Ollama (Easiest End-to-End)

**Pros**: Easiest setup, auto-downloads models, cross-platform, good performance
**Cons**: Less control, limited to supported models

```bash
# Install
curl -fsSL https://ollama.com/install.sh | sh

# Run a model (auto-downloads)
ollama run llama3.2:7b

# API server runs automatically
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2:7b",
  "prompt": "Why is the sky blue?"
}'

# Python client
pip install ollama
```

```python
import ollama

response = ollama.chat(
    model='llama3.2:7b',
    messages=[{'role': 'user', 'content': 'Why is the sky blue?'}]
)
print(response['message']['content'])
```

#### 6. FastAPI Custom Endpoint

**Pros**: Full control, async support, easy integration
**Cons**: Need to implement all features yourself

```python
# server.py
from fastapi import FastAPI
from pydantic import BaseModel
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

app = FastAPI()

# Load model at startup
model = None
tokenizer = None

@app.on_event("startup")
async def load_model():
    global model, tokenizer
    model_name = "mistralai/Mistral-7B-Instruct-v0.2"
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    model = AutoModelForCausalLM.from_pretrained(
        model_name,
        device_map="auto",
        torch_dtype=torch.float16,
        load_in_4bit=True,
    )

class ChatRequest(BaseModel):
    message: str
    temperature: float = 0.7
    max_tokens: int = 512

@app.post("/chat")
async def chat(request: ChatRequest):
    inputs = tokenizer.apply_chat_template(
        [{"role": "user", "content": request.message}],
        return_tensors="pt"
    ).to(model.device)
    
    outputs = model.generate(
        inputs,
        max_new_tokens=request.max_tokens,
        temperature=request.temperature,
        do_sample=True,
    )
    
    response = tokenizer.decode(outputs[0], skip_special_tokens=True)
    return {"response": response}

# Run: uvicorn server:app --host 0.0.0.0 --port 8000
```

### Serving Strategy Decision Tree

```
Start Here
    â”‚
    â”œâ”€ Need GUI for experimentation?
    â”‚   â””â”€â†’ Use Ollama (simplest) or Text Generation WebUI
    â”‚
    â”œâ”€ Need OpenAI-compatible API?
    â”‚   â”œâ”€ Highest performance (NVIDIA GPU)?
    â”‚   â”‚   â””â”€â†’ Use vLLM
    â”‚   â”œâ”€ GGUF models or CPU/Mac?
    â”‚   â”‚   â””â”€â†’ Use llama.cpp server
    â”‚   â””â”€ Custom control?
    â”‚       â””â”€â†’ FastAPI + Transformers
    â”‚
    â”œâ”€ Just testing/development?
    â”‚   â””â”€â†’ Simple Python script
    â”‚
    â””â”€ Production serving many users?
        â””â”€â†’ vLLM or llama.cpp server behind load balancer
```

### Production Deployment Checklist

**Infrastructure:**
- [ ] GPU instances with sufficient VRAM
- [ ] Load balancer for multiple replicas
- [ ] Auto-scaling based on queue depth
- [ ] Health checks and monitoring
- [ ] Logging (prompts, responses, errors, latency)

**Security:**
- [ ] API authentication (API keys, OAuth)
- [ ] Rate limiting per user/API key
- [ ] Input validation and sanitization
- [ ] Prompt injection protection
- [ ] Content filtering (if needed)

**Performance:**
- [ ] Model quantization (4-bit/8-bit)
- [ ] KV cache quantization
- [ ] FlashAttention enabled
- [ ] Optimal batch size tuning
- [ ] Response streaming (SSE)

**Monitoring:**
- [ ] Tokens/second throughput
- [ ] Latency (p50, p95, p99)
- [ ] Queue depth
- [ ] GPU utilization and temperature
- [ ] Error rates
- [ ] Cost per token

**Reliability:**
- [ ] Model warmup on startup
- [ ] Graceful degradation (timeout, fallback)
- [ ] Circuit breakers
- [ ] Request queuing with expiration
- [ ] Horizontal scaling

**Example monitoring (Prometheus + Grafana):**
```python
from prometheus_client import Counter, Histogram, Gauge

request_count = Counter('llm_requests_total', 'Total requests')
request_latency = Histogram('llm_request_duration_seconds', 'Request latency')
tokens_generated = Counter('llm_tokens_generated_total', 'Total tokens generated')
gpu_memory = Gauge('llm_gpu_memory_bytes', 'GPU memory usage')

@app.post("/chat")
async def chat(request: ChatRequest):
    request_count.inc()
    with request_latency.time():
        # ... generation code ...
        tokens_generated.inc(num_tokens)
    return response
```

---

## Advanced Topics

### Fine-Tuning Basics

Fine-tuning adapts a pre-trained model to your specific task or style.

#### When to Fine-Tune vs Prompt Engineering

**Use Prompting (+ RAG) if:**
- Task is general (chat, Q&A, summarization)
- You have few examples (<100)
- You need flexibility
- You want fast iteration

**Use Fine-Tuning if:**
- Specific style, format, or behavior needed
- You have many examples (100-10,000+)
- Quality improvement worth the cost
- Consistent behavior critical

#### LoRA (Low-Rank Adaptation)

Most efficient fine-tuning method for local use.

**Key idea**: Don't update all weights, just add small "adapter" matrices.

```python
# Original weights: W (4096 Ã— 4096) = 16M parameters
# LoRA: W + A Ã— B
# where A (4096 Ã— 8) and B (8 Ã— 4096)
# Only 8 Ã— (4096 + 4096) = 65k parameters to train!
# 250Ã— fewer parameters to update
```

**QLoRA**: LoRA + 4-bit quantization for even lower memory.

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
from transformers import BitsAndBytesConfig

# Quantization config
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.bfloat16,
)

# Load base model
model = AutoModelForCausalLM.from_pretrained(
    "mistralai/Mistral-7B-v0.1",
    quantization_config=bnb_config,
    device_map="auto",
)

# Prepare for training
model = prepare_model_for_kbit_training(model)

# LoRA config
lora_config = LoraConfig(
    r=8,  # Rank (higher = more capacity, more memory)
    lora_alpha=32,  # Scaling factor
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj"],  # Which layers
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

# Add LoRA adapters
model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# Output: trainable params: 8,388,608 || all params: 7,241,732,096 || trainable%: 0.12%

# Train with HuggingFace Trainer
from transformers import Trainer, TrainingArguments

training_args = TrainingArguments(
    output_dir="./mistral-lora",
    per_device_train_batch_size=4,
    gradient_accumulation_steps=4,
    learning_rate=2e-4,
    num_train_epochs=3,
    logging_steps=10,
    save_steps=100,
    fp16=True,
)

trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=train_dataset,
)

trainer.train()
```

**Merging LoRA back to base model:**
```python
from peft import PeftModel

base_model = AutoModelForCausalLM.from_pretrained("mistralai/Mistral-7B-v0.1")
lora_model = PeftModel.from_pretrained(base_model, "./mistral-lora")
merged_model = lora_model.merge_and_unload()
merged_model.save_pretrained("./mistral-merged")
```

**Memory requirements (7B model, QLoRA):**
- Base model (4-bit): ~4 GB
- Gradients + optimizer: ~4 GB
- Activations (batch=4): ~2 GB
- Total: ~10-12 GB â†’ Fits on RTX 3060!

#### Full Fine-Tuning

Updates all parameters (billions).

**When needed:**
- Maximum quality
- Fundamental task change
- You have powerful hardware (A100+)

**Memory requirements (7B model):**
- Model: 14 GB (FP16)
- Gradients: 14 GB
- Optimizer states (AdamW): 28 GB
- Activations: 4-8 GB
- Total: ~60-65 GB â†’ Need A100 80GB

**Optimizations:**
- Gradient checkpointing: Trade compute for memory
- DeepSpeed ZeRO: Distributed optimizer states
- FSDP: Fully sharded data parallelism

### Retrieval-Augmented Generation (RAG)

Add external knowledge without fine-tuning.

**Architecture:**
```
User Query
    â†“
[Embed Query] â†’ Vector (1536 dims)
    â†“
[Search Vector DB] â†’ Top-k relevant chunks
    â†“
[Construct Prompt] â† Query + Retrieved Context
    â†“
[LLM Generate] â†’ Answer
```

**Example with LangChain:**

```python
from langchain.vectorstores import Chroma
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.llms import LlamaCpp
from langchain.chains import RetrievalQA

# 1. Load and split documents
documents = load_documents("./docs")  # Your docs
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50,
)
texts = text_splitter.split_documents(documents)

# 2. Create embeddings and vector store
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)
vectorstore = Chroma.from_documents(texts, embeddings)

# 3. Load LLM
llm = LlamaCpp(
    model_path="./models/mistral-7b-instruct.Q4_K_M.gguf",
    n_ctx=4096,
    n_gpu_layers=35,
)

# 4. Create RAG chain
qa = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever(search_kwargs={"k": 3}),
)

# 5. Ask questions
answer = qa.run("What is the return policy?")
```

**Key components:**

1. **Chunking Strategy**
   - Fixed size: Simple, but may split sentences
   - Sentence-based: Better quality, variable size
   - Semantic: Group by topic (more complex)

2. **Embedding Models**
   - `all-MiniLM-L6-v2`: Fast, 384 dims, good quality
   - `all-mpnet-base-v2`: Slower, 768 dims, better quality
   - `instructor-xl`: Task-specific instructions
   - OpenAI `text-embedding-ada-002`: Best quality, API cost

3. **Vector Databases**
   - Chroma: Simple, local, good for development
   - Pinecone: Managed, scalable, production
   - Weaviate: Open source, features rich
   - FAISS: Fast, local, no frills

4. **Retrieval Strategies**
   - Similarity search (cosine, euclidean)
   - MMR (Maximum Marginal Relevance): Diversity
   - Hybrid: Dense + sparse (BM25)

**Advanced RAG:**
```python
from langchain.retrievers import ContextualCompressionRetriever
from langchain.retrievers.document_compressors import LLMChainExtractor

# Compress retrieved documents
compressor = LLMChainExtractor.from_llm(llm)
compression_retriever = ContextualCompressionRetriever(
    base_compressor=compressor,
    base_retriever=vectorstore.as_retriever()
)

# Use in chain
qa = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=compression_retriever
)
```

### Speculative Decoding

Generate multiple tokens per forward pass (2-3Ã— speedup).

**Idea**: Use small "draft" model to propose tokens, large model to verify.

```
Draft model (fast, small): Propose next 5 tokens
Target model (slow, large): Verify all at once
  âœ“ Accept correct tokens
  âœ— Reject and sample from target
```

**Implementation (simplified):**
```python
def speculative_decode(target_model, draft_model, prompt, k=5):
    sequence = prompt
    while not done:
        # Draft model proposes k tokens
        draft_tokens = draft_model.generate(sequence, max_tokens=k)
        
        # Target model evaluates all at once
        target_logits = target_model(sequence + draft_tokens)
        
        # Accept tokens that match target distribution
        accepted = []
        for i, token in enumerate(draft_tokens):
            if matches(token, target_logits[i]):
                accepted.append(token)
            else:
                # Resample from target and stop
                accepted.append(sample(target_logits[i]))
                break
        
        sequence += accepted
    return sequence
```

**Typical speedup:**
- 2-3Ã— faster with same quality
- Works best when draft model is ~10Ã— smaller
- Example: LLaMA 70B + LLaMA 7B draft

**Libraries:**
- Medusa: Multiple decoding heads
- SpecInfer: Efficient implementation

### Function Calling / Tool Use

Enable LLM to use external tools.

**Example with LLaMA 3.1:**

```python
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather for a location",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City name"},
            },
            "required": ["location"]
        }
    }
]

messages = [
    {"role": "system", "content": "You are a helpful assistant with access to tools."},
    {"role": "user", "content": "What's the weather in Paris?"}
]

# Model generates tool call
response = model.generate(messages, tools=tools)

# Parse tool call
if response.tool_calls:
    tool_call = response.tool_calls[0]
    if tool_call.name == "get_weather":
        result = get_weather(tool_call.arguments["location"])
        
        # Add tool result to conversation
        messages.append({
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": json.dumps(result)
        })
        
        # Generate final response
        final_response = model.generate(messages)
```

**Prompt engineering for tool use (if model doesn't support natively):**

```python
system_prompt = """
You are an assistant with access to the following tools:

1. get_weather(location: str) -> dict
   Returns current weather for a location.

2. calculate(expression: str) -> float
   Evaluates a mathematical expression.

When you need to use a tool, respond with:
TOOL: tool_name(arguments)

Example:
User: What's 15 * 23 + 7?
Assistant: TOOL: calculate("15 * 23 + 7")
"""

# Parse and execute tools
response = model.generate(system_prompt + user_message)
if "TOOL:" in response:
    # Parse and execute
    tool_call = parse_tool_call(response)
    result = execute_tool(tool_call)
    
    # Continue conversation with result
    final = model.generate(f"Tool result: {result}\nAnswer the user:")
```

### Multi-Turn Conversations & Session Management

**Challenge**: Maintain context across multiple turns.

```python
class ConversationManager:
    def __init__(self, model, tokenizer, max_context=4096):
        self.model = model
        self.tokenizer = tokenizer
        self.max_context = max_context
        self.messages = []
    
    def add_message(self, role, content):
        self.messages.append({"role": role, "content": content})
        self._trim_context()
    
    def _trim_context(self):
        """Keep conversation within context window"""
        while True:
            tokens = self.tokenizer.apply_chat_template(
                self.messages,
                return_tensors="pt"
            )
            if tokens.shape[1] <= self.max_context:
                break
            # Remove oldest message (after system)
            if len(self.messages) > 2:  # Keep system + at least 1 exchange
                self.messages.pop(1)  # Remove oldest user/assistant message
            else:
                break
    
    def generate_response(self, user_message):
        self.add_message("user", user_message)
        
        inputs = self.tokenizer.apply_chat_template(
            self.messages,
            return_tensors="pt"
        ).to(self.model.device)
        
        outputs = self.model.generate(
            inputs,
            max_new_tokens=512,
            temperature=0.7,
        )
        
        # Extract just the new tokens
        response = self.tokenizer.decode(
            outputs[0][inputs.shape[1]:],
            skip_special_tokens=True
        )
        
        self.add_message("assistant", response)
        return response

# Usage
manager = ConversationManager(model, tokenizer)
manager.messages = [
    {"role": "system", "content": "You are a helpful assistant."}
]

response1 = manager.generate_response("What's 2+2?")
response2 = manager.generate_response("Now multiply that by 3")
# Model has context from previous exchange
```

**Advanced: Summarization for long conversations**

```python
def summarize_history(messages, summary_model):
    """Compress old messages to save context"""
    if len(messages) < 10:
        return messages
    
    # Keep system + recent 3 exchanges
    recent = messages[-7:]  # system + 3 user/assistant pairs
    old = messages[1:-7]  # Everything in between
    
    # Summarize old messages
    old_text = "\n".join([f"{m['role']}: {m['content']}" for m in old])
    summary_prompt = f"Summarize this conversation history concisely:\n\n{old_text}"
    summary = summary_model.generate(summary_prompt)
    
    # Reconstruct with summary
    return [
        messages[0],  # System
        {"role": "system", "content": f"Previous conversation summary: {summary}"},
        *recent
    ]
```

---

## Troubleshooting

### Common Issues & Solutions

#### 1. Out of Memory (OOM)

**Symptoms:**
```
RuntimeError: CUDA out of memory. Tried to allocate X GB
torch.cuda.OutOfMemoryError
```

**Diagnosis:**
```python
# Check available VRAM
import torch
print(f"Total: {torch.cuda.get_device_properties(0).total_memory / 1e9:.2f} GB")
print(f"Allocated: {torch.cuda.memory_allocated(0) / 1e9:.2f} GB")
print(f"Cached: {torch.cuda.memory_reserved(0) / 1e9:.2f} GB")
```

**Solutions (in order of preference):**

1. **Use more aggressive quantization**
   ```python
   # 4-bit instead of 8-bit
   model = AutoModelForCausalLM.from_pretrained(
       model_name,
       load_in_4bit=True,  # Was: load_in_8bit=True
       device_map="auto"
   )
   ```

2. **Reduce context length**
   ```python
   model.generate(inputs, max_length=2048)  # Was: 4096
   ```

3. **Smaller model**
   ```
   Switch: 13B â†’ 7B
   Or: 7B â†’ 3B
   ```

4. **Offload some layers to CPU**
   ```python
   model = AutoModelForCausalLM.from_pretrained(
       model_name,
       device_map="auto",
       max_memory={0: "22GB", "cpu": "48GB"}
   )
   ```

5. **Use GGUF with llama.cpp** (better memory management)
   ```bash
   ./main -m model.gguf -ngl 30  # Only 30 layers on GPU
   ```

6. **Enable KV cache quantization**
   ```python
   # For some backends
   model.generation_config.cache_implementation = "quantized"
   ```

#### 2. Gibberish / Nonsense Output

**Symptoms:**
```
Output: "asdfjkl;asdf <|im_start|> system\nYou are..."
Or: Endless repetition
Or: Completely off-topic
```

**Common causes & fixes:**

**A. Wrong chat template / format**
```python
# âŒ WRONG: Using base model with chat format
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b")  # Base!
messages = [{"role": "user", "content": "Hi"}]
# â†’ Gibberish

# âœ“ CORRECT: Use instruct/chat version
model = AutoModelForCausalLM.from_pretrained("meta-llama/Llama-2-7b-chat-hf")
```

**B. Not using chat template**
```python
# âŒ WRONG: Manual formatting
prompt = "User: " + user_message + "\nAssistant:"

# âœ“ CORRECT: Use built-in template
inputs = tokenizer.apply_chat_template(
    messages,
    return_tensors="pt",
    add_generation_prompt=True
)
```

**C. Temperature too high**
```python
# âŒ Too random
outputs = model.generate(inputs, temperature=2.0)

# âœ“ Balanced
outputs = model.generate(inputs, temperature=0.7)
```

**D. Missing EOS token / runaway generation**
```python
# âœ“ Add stopping criteria
outputs = model.generate(
    inputs,
    max_new_tokens=512,  # Hard limit
    eos_token_id=tokenizer.eos_token_id,
    pad_token_id=tokenizer.pad_token_id,
)
```

**E. Wrong model for task**
```
Base models: Good for completion, bad for instruction-following
Chat models: Good for instruction-following, bad for raw completion
```

#### 3. Slow Inference

**Symptoms:**
- <10 tokens/s on GPU
- High latency
- GPU utilization <50%

**Diagnosis:**
```python
import time

start = time.time()
outputs = model.generate(inputs, max_new_tokens=100)
elapsed = time.time() - start
tokens_per_sec = 100 / elapsed
print(f"Speed: {tokens_per_sec:.2f} tokens/s")

# Check GPU utilization
# Watch: nvidia-smi -l 1
```

**Common causes & fixes:**

**A. CPU offloading (unintentional)**
```python
# Check device map
print(model.hf_device_map)
# If you see "cpu" â†’ Some layers on CPU (slow!)

# Fix: Ensure all on GPU
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="cuda:0",  # Force GPU
    load_in_4bit=True,
)
```

**B. No CUDA / wrong CUDA version**
```python
import torch
print(torch.cuda.is_available())  # Should be True
print(torch.version.cuda)  # Check CUDA version

# If False:
# 1. Check nvidia-smi
# 2. Reinstall PyTorch with correct CUDA version
# pip install torch --index-url https://download.pytorch.org/whl/cu118
```

**C. FlashAttention not enabled**
```python
# Install FlashAttention
pip install flash-attn --no-build-isolation

# Enable in model
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    attn_implementation="flash_attention_2",  # 2-4Ã— faster
    torch_dtype=torch.float16,
)
```

**D. Batch size = 1 (for server)**
```python
# Use vLLM for batching
# Or implement batching manually
```

**E. Large context**
```python
# Attention is O(nÂ²) with context length
# Reduce context if possible
max_length = 2048  # Instead of 8192
```

**F. Wrong backend**
```bash
# llama.cpp is much faster than Python for some use cases
# Compare:
python script.py  # 20 tokens/s
./main -m model.gguf -ngl 35  # 60 tokens/s
```

#### 4. CUDA Errors

**"CUDA error: device-side assert triggered"**
```python
# Enable better error messages
import os
os.environ['CUDA_LAUNCH_BLOCKING'] = '1'

# Usually caused by:
# - Invalid token IDs
# - Shape mismatches
# - Index out of bounds
```

**"CUDA out of memory" (during generation, not loading)**
```python
# KV cache grows with sequence length
# Solution: Reduce max_length or use KV cache quantization

# Or clear cache between runs
torch.cuda.empty_cache()
```

#### 5. Model Doesn't Follow Instructions

**Symptoms:**
- Ignores system prompt
- Doesn't follow format
- Generic responses

**Causes & fixes:**

**A. Using base model**
```python
# Base models aren't trained to follow instructions
# Use instruct/chat variant instead
```

**B. System prompt issues**
```python
# âŒ Too vague
system = "You are helpful."

# âœ“ Specific
system = """You are a Python coding assistant.
Always provide:
1. Working code
2. Explanations
3. Example usage
Format code in markdown blocks."""
```

**C. Model limitations**
```
Some models are better at instruction-following than others:
- Great: LLaMA 3 Instruct, Mistral Instruct, Command-R
- Good: LLaMA 2 Chat, Vicuna
- Okay: Alpaca, older models
```

**D. Few-shot prompting**
```python
# Add examples in system prompt
system = """You are an assistant.

Example 1:
User: What is 2+2?
Assistant: The answer is 4.

Example 2:
User: What is 3+3?
Assistant: The answer is 6.

Now answer the user's question in the same format."""
```

### Debugging Tools

#### 1. Token Analysis
```python
# See exactly what tokens the model sees
def analyze_tokens(text, tokenizer):
    tokens = tokenizer.encode(text)
    decoded = [tokenizer.decode([t]) for t in tokens]
    for i, (token_id, token_text) in enumerate(zip(tokens, decoded)):
        print(f"{i:4d}: {token_id:6d} â†’ '{token_text}'")

analyze_tokens("Hello world!", tokenizer)
```

#### 2. Logits Inspection
```python
# See model's confidence/alternatives
outputs = model.generate(
    inputs,
    max_new_tokens=1,
    return_dict_in_generate=True,
    output_scores=True
)

scores = outputs.scores[0][0]  # First generated token
probs = torch.softmax(scores, dim=-1)

# Top 10 alternatives
top_probs, top_indices = torch.topk(probs, 10)
for prob, idx in zip(top_probs, top_indices):
    token = tokenizer.decode([idx])
    print(f"{prob:.3f}: '{token}'")
```

#### 3. Generation Parameters Testing
```python
# Systematic testing
def test_generation_params(model, tokenizer, prompt):
    temps = [0.1, 0.5, 0.7, 1.0, 1.5]
    top_ps = [0.9, 0.95, 1.0]
    
    for temp in temps:
        for top_p in top_ps:
            print(f"\n=== temp={temp}, top_p={top_p} ===")
            output = model.generate(
                inputs,
                max_new_tokens=50,
                temperature=temp,
                top_p=top_p,
            )
            print(tokenizer.decode(output[0], skip_special_tokens=True))
```

#### 4. Memory Profiling
```python
from torch.profiler import profile, ProfilerActivity

with profile(
    activities=[ProfilerActivity.CPU, ProfilerActivity.CUDA],
    record_shapes=True,
    profile_memory=True,
) as prof:
    outputs = model.generate(inputs, max_new_tokens=100)

print(prof.key_averages().table(sort_by="cuda_memory_usage", row_limit=10))
```

---

## Ecosystem & Tools

### All-in-One Platforms

#### 1. **Ollama** â­ Easiest
- **What**: Docker-like experience for LLMs
- **Best for**: Beginners, Mac users, quick testing
- **Pros**: One command to run any model, auto-downloads, OpenAI-compatible API
- **Cons**: Limited model support, less control
- **Website**: https://ollama.com

#### 2. **LM Studio**
- **What**: GUI app for running LLMs
- **Best for**: Non-technical users, Windows/Mac
- **Pros**: Beautiful UI, model discovery, server mode
- **Cons**: Closed source, less flexible
- **Website**: https://lmstudio.ai

#### 3. **Jan**
- **What**: Open-source ChatGPT alternative
- **Best for**: Privacy-focused users, offline use
- **Pros**: Fully offline, cross-platform, open source
- **Cons**: Newer project, fewer features
- **Website**: https://jan.ai

#### 4. **Text Generation WebUI (Oobabooga)**
- **What**: Feature-rich web UI
- **Best for**: Enthusiasts, experimentation
- **Pros**: Extensions, multiple backends, active community
- **Cons**: Complex setup, heavy
- **Website**: https://github.com/oobabooga/text-generation-webui

### Backend Engines

#### 1. **llama.cpp** â­ Most Popular
- **What**: Pure C++ inference engine
- **Best for**: CPU/Mac, efficiency, GGUF models
- **Pros**: Fast, portable, active development, many quantization options
- **Cons**: CLI-focused, GGUF format only
- **GitHub**: https://github.com/ggerganov/llama.cpp

#### 2. **vLLM** â­ Production Serving
- **What**: High-throughput serving engine
- **Best for**: Production deployments, multiple users
- **Pros**: PagedAttention, 2-24Ã— throughput, OpenAI API
- **Cons**: NVIDIA only, more complex
- **GitHub**: https://github.com/vllm-project/vllm

#### 3. **Transformers (HuggingFace)**
- **What**: Standard PyTorch library
- **Best for**: Research, full control, fine-tuning
- **Pros**: Most flexible, huge ecosystem, best documentation
- **Cons**: Not optimized for production
- **Website**: https://huggingface.co/docs/transformers

#### 4. **ExLlamaV2**
- **What**: Optimized GPTQ inference
- **Best for**: NVIDIA GPUs, GPTQ models
- **Pros**: Very fast, good for large models
- **Cons**: NVIDIA only, less documentation
- **GitHub**: https://github.com/turboderp/exllamav2

### Development Frameworks

#### 1. **LangChain**
- **What**: Framework for LLM applications
- **Use cases**: RAG, agents, chains, tool use
- **Pros**: Comprehensive, good abstractions, huge ecosystem
- **Cons**: Complex, sometimes over-engineered
- **Website**: https://python.langchain.com

```python
from langchain.llms import LlamaCpp
from langchain.chains import LLMChain
from langchain.prompts import PromptTemplate

llm = LlamaCpp(model_path="model.gguf")
prompt = PromptTemplate.from_template("Explain {topic} simply:")
chain = LLMChain(llm=llm, prompt=prompt)
result = chain.run(topic="quantum computing")
```

#### 2. **LlamaIndex**
- **What**: Data framework for LLMs
- **Use cases**: RAG, document Q&A, knowledge bases
- **Pros**: Excellent for RAG, many integrations
- **Cons**: Overlap with LangChain
- **Website**: https://www.llamaindex.ai

```python
from llama_index import VectorStoreIndex, SimpleDirectoryReader

documents = SimpleDirectoryReader('data').load_data()
index = VectorStoreIndex.from_documents(documents)
query_engine = index.as_query_engine()
response = query_engine.query("What is the main topic?")
```

#### 3. **Guidance**
- **What**: Structured output from LLMs
- **Use cases**: Constrained generation, JSON output
- **Pros**: Guaranteed valid output, efficient
- **Cons**: Requires specific model support
- **GitHub**: https://github.com/guidance-ai/guidance

#### 4. **LiteLLM**
- **What**: Unified API for 100+ LLMs
- **Use cases**: Multi-provider abstraction, local + API
- **Pros**: Works with OpenAI, Anthropic, local models seamlessly
- **Cons**: Abstraction overhead
- **GitHub**: https://github.com/BerriAI/litellm

### Model Hubs & Discovery

#### 1. **HuggingFace Hub** â­
- **What**: GitHub for ML models
- **Use cases**: Finding models, downloading weights, model cards
- **Website**: https://huggingface.co/models

**Finding good models:**
```
Filters:
- Task: text-generation
- Sort by: Most likes / Most downloads
- Check: Model card, license, size

Popular collections:
- TheBloke: Quantized versions (GGUF, GPTQ, AWQ)
- Meta: Official LLaMA models
- Mistral AI: Official Mistral models
```

#### 2. **Ollama Library**
- **What**: Curated model library for Ollama
- **Website**: https://ollama.com/library

#### 3. **GPT4All Model Explorer**
- **What**: Tested models with benchmarks
- **Website**: https://gpt4all.io

### Quantization Tools

#### 1. **TheBloke's Quantizations** â­
- Pre-quantized models in GGUF, GPTQ, AWQ formats
- Huge time-saver
- HuggingFace: https://huggingface.co/TheBloke

#### 2. **AutoGPTQ**
- GPTQ quantization library
- GitHub: https://github.com/PanQiWei/AutoGPTQ

```python
from auto_gptq import AutoGPTQForCausalLM, BaseQuantizeConfig

quantize_config = BaseQuantizeConfig(
    bits=4,
    group_size=128,
    desc_act=False,
)

model = AutoGPTQForCausalLM.from_pretrained(model_name)
model.quantize(calibration_dataset, quantize_config=quantize_config)
model.save_quantized("./model-gptq")
```

#### 3. **AutoAWQ**
- AWQ quantization
- GitHub: https://github.com/casper-hansen/AutoAWQ

### Monitoring & Observability

#### 1. **Weights & Biases**
- Training/inference tracking
- Website: https://wandb.ai

#### 2. **TensorBoard**
- PyTorch built-in visualization
- Standard for training monitoring

#### 3. **Prometheus + Grafana**
- Production monitoring
- Track: latency, throughput, errors, GPU metrics

### Benchmarking & Evaluation

#### 1. **lm-evaluation-harness** â­
- Standard benchmark suite
- Tests: MMLU, HellaSwag, TruthfulQA, etc.
- GitHub: https://github.com/EleutherAI/lm-evaluation-harness

```bash
lm_eval --model hf \
    --model_args pretrained=mistralai/Mistral-7B-v0.1 \
    --tasks hellaswag,arc_challenge,truthfulqa_mc2 \
    --device cuda:0 \
    --batch_size 8
```

#### 2. **FastChat MT-Bench**
- Multi-turn conversation benchmark
- Human-preference based
- GitHub: https://github.com/lm-sys/FastChat

#### 3. **OpenLLM Leaderboard**
- Community-run leaderboard
- Standardized comparisons
- Website: https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard

### Hardware Utilities

#### 1. **nvidia-smi**
```bash
# Watch GPU usage
nvidia-smi -l 1

# Detailed info
nvidia-smi -q
```

#### 2. **nvitop**
- Better nvidia-smi
- Install: `pip install nvitop`
- GitHub: https://github.com/XuehaiPan/nvitop

#### 3. **gpustat**
- Compact GPU monitoring
- Install: `pip install gpustat`
- GitHub: https://github.com/wookayin/gpustat

---

## Use Cases & Patterns

### 1. Local ChatGPT Alternative

**Goal**: Private ChatGPT-like experience.

**Stack:**
- Frontend: Ollama + Open WebUI, or LM Studio
- Model: LLaMA 3 8B Instruct / Mistral 7B Instruct
- Hardware: RTX 3060 12GB minimum

**Setup:**
```bash
# Option A: Ollama + Open WebUI (Docker)
docker run -d -p 3000:8080 \
  -e OLLAMA_API_BASE_URL=http://host.docker.internal:11434/api \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main

# Option B: LM Studio (GUI)
# Download from https://lmstudio.ai
```

**Key features:**
- Multi-turn conversations
- System prompts
- Chat history
- Model switching

### 2. Code Assistant

**Goal**: Local GitHub Copilot alternative.

**Models:**
- **Best**: DeepSeek Coder 6.7B, CodeLlama 13B Instruct
- **Good**: StarCoder 15B, Mistral 7B (surprisingly good)

**Integration:**

**VS Code (Continue.dev):**
```json
{
  "models": [{
    "title": "DeepSeek Coder",
    "provider": "ollama",
    "model": "deepseek-coder:6.7b"
  }]
}
```

**Cursor (local models):**
```json
{
  "models": {
    "custom": [{
      "name": "Local Mistral",
      "apiBase": "http://localhost:11434/v1"
    }]
  }
}
```

**Prompt engineering:**
```python
system_prompt = """You are an expert programmer.
When writing code:
1. Use clear variable names
2. Add comments for complex logic
3. Handle edge cases
4. Follow best practices
5. Provide complete, working examples

Always format code in markdown blocks with language specified."""
```

### 3. Document Q&A with RAG

**Goal**: Ask questions about your documents.

**Stack:**
- Embeddings: `all-MiniLM-L6-v2` (fast) or `all-mpnet-base-v2` (quality)
- Vector DB: Chroma (simple) or Qdrant (production)
- LLM: LLaMA 3 8B / Mistral 7B
- Framework: LangChain or LlamaIndex

**Complete example:**
```python
from langchain.document_loaders import PyPDFLoader, DirectoryLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Chroma
from langchain.llms import Ollama
from langchain.chains import RetrievalQA

# 1. Load documents
loader = DirectoryLoader(
    "./documents",
    glob="**/*.pdf",
    loader_cls=PyPDFLoader
)
documents = loader.load()

# 2. Split
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)
texts = text_splitter.split_documents(documents)

# 3. Create embeddings and vector store
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2",
    model_kwargs={'device': 'cuda'}
)
vectorstore = Chroma.from_documents(
    texts,
    embeddings,
    persist_directory="./chroma_db"
)

# 4. Create LLM
llm = Ollama(model="llama3.2:8b", base_url="http://localhost:11434")

# 5. Create QA chain
qa = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",
    retriever=vectorstore.as_retriever(search_kwargs={"k": 3}),
    return_source_documents=True,
)

# 6. Ask questions
result = qa("What are the main findings in the research?")
print(result["result"])
print("\nSources:")
for doc in result["source_documents"]:
    print(f"- {doc.metadata['source']}")
```

**Optimization tips:**
- Precompute embeddings (don't re-embed each time)
- Use persistent vector store
- Cache LLM for faster startup
- Hybrid search (dense + BM25) for better recall

### 4. Local Translation

**Goal**: Private translation service.

**Models:**
- NLLB-200 (200 languages)
- MADLAD-400 (multilingual LLM)
- LLaMA 3 (surprisingly good for common languages)

**Example (NLLB):**
```python
from transformers import AutoModelForSeq2SeqLM, AutoTokenizer

model = AutoModelForSeq2SeqLM.from_pretrained(
    "facebook/nllb-200-distilled-600M",
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained("facebook/nllb-200-distilled-600M")

def translate(text, src_lang="eng_Latn", tgt_lang="fra_Latn"):
    inputs = tokenizer(text, return_tensors="pt").to(model.device)
    outputs = model.generate(
        **inputs,
        forced_bos_token_id=tokenizer.lang_code_to_id[tgt_lang]
    )
    return tokenizer.decode(outputs[0], skip_special_tokens=True)

print(translate("Hello, how are you?", src_lang="eng_Latn", tgt_lang="fra_Latn"))
# Output: "Bonjour, comment allez-vous?"
```

### 5. Email Auto-Reply Assistant

**Goal**: Generate email responses in your style.

**Approach:**
1. Fine-tune on your email history (privacy-preserving)
2. Or use few-shot prompting

**Example prompt:**
```python
system = """You are an email assistant writing as [Your Name].
Style guidelines:
- Professional but friendly
- Concise (2-3 paragraphs max)
- Use bullet points for multiple items
- Always offer next steps

Examples:
[Include 2-3 example responses in your style]
"""

def generate_reply(email_body):
    prompt = f"""
Reply to this email:

{email_body}

Draft:"""
    return llm.generate(system + prompt)
```

### 6. Meeting Notes Summarizer

**Goal**: Transcribe and summarize meetings.

**Stack:**
- Audio â†’ Text: Whisper (OpenAI, local)
- Text â†’ Summary: LLaMA 3 / Mistral

**Example:**
```python
import whisper
from transformers import pipeline

# 1. Transcribe
model = whisper.load_model("base")
result = model.transcribe("meeting.mp3")
transcript = result["text"]

# 2. Summarize
summarizer = pipeline(
    "summarization",
    model="facebook/bart-large-cnn",
    device="cuda"
)
summary = summarizer(transcript, max_length=150, min_length=50)

# 3. Extract action items (with LLM)
prompt = f"""
From this meeting transcript, extract:
1. Key decisions made
2. Action items and owners
3. Follow-up needed

Transcript:
{transcript}
"""
action_items = llm.generate(prompt)
```

### 7. SQL Query Generator

**Goal**: Natural language to SQL.

**Models:**
- CodeLlama 13B SQL
- GPT-3.5/4 fine-tuned on SQL
- Custom fine-tuned model on your schema

**Example:**
```python
system = """You are a SQL expert. Generate PostgreSQL queries.

Database schema:
- users (id, name, email, created_at)
- orders (id, user_id, total, status, created_at)
- products (id, name, price, stock)

Guidelines:
1. Use proper joins
2. Handle NULL values
3. Add appropriate indexes suggestions
4. Explain the query
"""

def nl_to_sql(question):
    prompt = f"""
Question: {question}

SQL Query:
"""
    response = llm.generate(system + prompt)
    # Parse and validate SQL
    return extract_sql(response)

# Example
query = nl_to_sql("Show me top 10 customers by total order value in 2024")
```

### 8. Personal Knowledge Base

**Goal**: Chat with your notes, docs, browser history.

**Data sources:**
- Markdown notes (Obsidian, Notion exports)
- PDFs, web pages
- Browser history
- Code repositories

**Architecture:**
```
Data Sources â†’ Chunking â†’ Embeddings â†’ Vector DB
                                          â†“
User Query â†’ Embed â†’ Search â†’ Retrieved Context â†’ LLM â†’ Answer
```

**Example with multiple sources:**
```python
from langchain.document_loaders import (
    DirectoryLoader,
    UnstructuredMarkdownLoader,
    PyPDFLoader
)

# Load from multiple sources
loaders = [
    DirectoryLoader("./notes", glob="**/*.md", loader_cls=UnstructuredMarkdownLoader),
    DirectoryLoader("./pdfs", glob="**/*.pdf", loader_cls=PyPDFLoader),
]

documents = []
for loader in loaders:
    documents.extend(loader.load())

# Rest of RAG pipeline...
```

---

## Reference Tables

### Model Size vs VRAM Requirements

| Model | FP16 | INT8 | INT4 (GGUF Q4_K_M) | Recommended GPU |
|-------|------|------|-------------------|-----------------|
| 3B | 6 GB | 3 GB | 2 GB | GTX 1660, RTX 3050 |
| 7B | 14 GB | 7 GB | 4 GB | RTX 3060 12GB, RTX 4060 Ti |
| 13B | 26 GB | 13 GB | 8 GB | RTX 4070 Ti, RTX 4080 |
| 34B | 68 GB | 34 GB | 20 GB | RTX 4090, A5000 |
| 70B | 140 GB | 70 GB | 40 GB | 2Ã— 4090, A100 80GB |
| 405B | 810 GB | 405 GB | 230 GB | 8Ã— H100 or A100 cluster |

*Add ~20-30% for KV cache with 4K context*

### Context Window Comparison

| Model | Context Length | Notes |
|-------|----------------|-------|
| LLaMA 1 | 2,048 | Original |
| LLaMA 2 | 4,096 | Standard |
| LLaMA 3 | 8,192 | Improved |
| LLaMA 3.1 | 128,000 | Long context |
| Mistral v0.1 | 8,192 (32K sliding) | Effective longer |
| Mixtral 8x7B | 32,768 | Native |
| Phi-3 | 128,000 | Small model, long context |
| GPT-3.5 | 4,096 / 16,385 | Turbo versions |
| GPT-4 | 8,192 / 32,768 / 128,000 | Various versions |
| Claude 3 | 200,000 | Very long |
| Gemini 1.5 | 2,000,000 | Extreme |

### Performance Benchmarks

**RTX 4090 (24GB VRAM):**

| Model | Precision | Tokens/sec | Context | Batch Size |
|-------|-----------|------------|---------|------------|
| LLaMA 7B | FP16 | 85 | 2K | 1 |
| LLaMA 7B | INT4 | 120 | 2K | 1 |
| LLaMA 13B | INT4 | 65 | 2K | 1 |
| LLaMA 34B | INT4 | 28 | 2K | 1 |
| LLaMA 70B | INT4 | 12 | 2K | 1 |
| Mistral 7B | INT4 | 130 | 2K | 1 |

*With FlashAttention-2*

**Mac M2 Max (32GB Unified Memory):**

| Model | Quantization | Tokens/sec | Notes |
|-------|--------------|------------|-------|
| LLaMA 7B | Q4_K_M | 35 | Metal acceleration |
| LLaMA 13B | Q4_K_M | 18 | Metal acceleration |
| Mistral 7B | Q4_K_M | 40 | Metal acceleration |

### Quantization Quality Comparison

| Method | Size (7B) | Quality Loss | Best For |
|--------|-----------|--------------|----------|
| FP16 | 14 GB | None (baseline) | Maximum quality |
| INT8 | 7 GB | Minimal (~1%) | Production w/ good hardware |
| GPTQ 4-bit | 3.5 GB | Small (~2-3%) | Balanced |
| AWQ 4-bit | 3.5 GB | Small (~2%) | Slightly better than GPTQ |
| GGUF Q5_K_M | 4.5 GB | Minimal (~1-2%) | Quality-focused |
| GGUF Q4_K_M | 3.5 GB | Small (~3-4%) | Best general choice |
| GGUF Q3_K_M | 2.8 GB | Moderate (~5-7%) | Memory-constrained |
| GGUF Q2_K | 2.2 GB | High (~10-15%) | Emergency fallback |

### Training Data Cutoff Dates

| Model | Training Cutoff | Release Date |
|-------|----------------|--------------|
| GPT-3.5 | Sep 2021 | Nov 2022 |
| GPT-4 | Sep 2021 | Mar 2023 |
| LLaMA 1 | Dec 2022 | Feb 2023 |
| LLaMA 2 | Jul 2023 | Jul 2023 |
| Mistral v0.1 | Unknown (~2023) | Sep 2023 |
| LLaMA 3 | Mar 2023 | Apr 2024 |
| LLaMA 3.1 | Dec 2023 | Jul 2024 |
| Claude 3 | Aug 2023 | Mar 2024 |

### License Comparison

| Model | License | Commercial Use? | Attribution Required? |
|-------|---------|-----------------|---------------------|
| LLaMA 1 | LLaMA License | No | Yes |
| LLaMA 2 | LLaMA 2 License | Yes* | No |
| LLaMA 3 | LLaMA 3 License | Yes* | No |
| Mistral | Apache 2.0 | Yes | No |
| Mixtral | Apache 2.0 | Yes | No |
| Falcon | Apache 2.0 | Yes | No |
| MPT | Apache 2.0 | Yes | No |
| GPT-NeoX | Apache 2.0 | Yes | No |

*LLaMA 2/3: Free for commercial use if <700M monthly active users*

---

## Legal & Ethical Considerations

### Licenses

**Open Source Licenses:**

1. **Apache 2.0** (Most Permissive)
   - Commercial use: âœ“
   - Modification: âœ“
   - Distribution: âœ“
   - Patent grant: âœ“
   - Attribution: Required
   - Examples: Mistral, Mixtral, Falcon

2. **MIT License**
   - Commercial use: âœ“
   - Modification: âœ“
   - Distribution: âœ“
   - Attribution: Required
   - Examples: Some smaller models

3. **LLaMA Licenses** (Custom)
   - **LLaMA 1**: Research only, no commercial
   - **LLaMA 2/3**: Commercial allowed if <700M MAU
   - Must request access from Meta
   - Restrictions on certain use cases

**Key Questions Before Deploying:**
- Can I use this commercially?
- Do I need to attribute the model?
- Are there usage restrictions?
- Can I modify and redistribute?
- What about fine-tuned versions?

### Data Privacy

**When Running Locally:**
- âœ“ Data stays on your hardware
- âœ“ No third-party can access prompts/outputs
- âœ“ Compliant with GDPR, HIPAA (if setup correctly)
- âš  Still need to secure your infrastructure
- âš  Logs and model outputs might contain sensitive info

**Best Practices:**
1. **Encryption at rest**: Encrypt drives containing model and data
2. **Access control**: Limit who can access the server
3. **Logging**: Be careful what you log (PII, secrets)
4. **Network isolation**: Don't expose to public internet unnecessarily
5. **Data retention**: Clear conversations/KV cache as needed

### Bias & Safety

**All models have biases** from training data:
- Gender, race, cultural stereotypes
- Political leanings
- Outdated information
- Amplification of common patterns

**Mitigation strategies:**
1. **Prompt engineering**: Add fairness guidelines to system prompt
2. **Output filtering**: Check for harmful/biased content
3. **Human-in-the-loop**: Review outputs for sensitive applications
4. **Fine-tuning**: Adjust model on representative, de-biased data
5. **Transparency**: Inform users about limitations

**Red-teaming checklist:**
- Test for toxic/harmful outputs
- Test for PII leakage (if fine-tuned on sensitive data)
- Test for jailbreaking vulnerabilities
- Test for prompt injection
- Test for adversarial inputs

### Commercial Considerations

**Cost Analysis:**

**API (e.g., OpenAI GPT-4):**
```
$0.03 per 1K input tokens
$0.06 per 1K output tokens

For 1M tokens/day:
~$45/day = $1,350/month
```

**Local (RTX 4090):**
```
Hardware: $1,600 (one-time)
Power: ~$30-50/month (running 24/7 at $0.15/kWh)
Maintenance: Minimal

Break-even: ~1 year compared to API
After 1 year: Massive savings
```

**When Local Makes Sense:**
- High volume (>100K tokens/day)
- Privacy requirements
- Low latency requirements
- Long-term usage (>1 year)
- Offline operation needed

**When API Makes Sense:**
- Low volume (<10K tokens/day)
- Variable workload
- Latest models needed
- No infrastructure capacity
- Short-term projects

### Content Filtering

**For production deployments**, consider:

```python
# Example content filter
from better_profanity import profanity

def filter_content(text):
    # 1. Check for profanity
    if profanity.contains_profanity(text):
        return None, "Content contains inappropriate language"
    
    # 2. Check for PII (simple regex, use NER for production)
    import re
    if re.search(r'\b\d{3}-\d{2}-\d{4}\b', text):  # SSN
        return None, "Content contains PII"
    
    # 3. Check for harmful instructions
    harmful_keywords = ['how to make', 'bomb', 'weapon', ...]
    if any(keyword in text.lower() for keyword in harmful_keywords):
        return None, "Content flagged as potentially harmful"
    
    return text, None

# Use before sending to model or returning to user
user_input, error = filter_content(user_message)
if error:
    return {"error": error}
```

**Commercial content filtering APIs:**
- OpenAI Moderation API (even for local models)
- Azure Content Safety
- Perspective API (Google)

---

## Glossary

**Autoregressive**: Generating output sequentially, where each token depends on all previous tokens.

**Attention**: Mechanism that allows model to focus on relevant parts of input sequence. Core innovation of Transformers.

**Base Model**: Pre-trained model without instruction fine-tuning. Good for completion, bad for following instructions.

**BPE (Byte Pair Encoding)**: Tokenization algorithm that merges frequent character/subword pairs.

**Chat Template**: Format for structuring conversations (system/user/assistant roles). Critical for instruct models.

**Context Window**: Maximum number of tokens a model can process at once (e.g., 4K, 8K, 128K).

**Decoder-Only**: Transformer architecture that only generates future tokens (vs encoder-decoder). Used by GPT, LLaMA.

**Embeddings**: Dense vector representations of tokens/text. Maps words to points in high-dimensional space.

**EOS (End-of-Sequence)**: Special token marking the end of generation.

**Fine-Tuning**: Training a pre-trained model on specific data to specialize it for a task.

**FlashAttention**: Optimized attention implementation that's 2-4Ã— faster and uses less memory.

**FLOPs**: Floating-point operations per second. Measure of computational throughput.

**FP16 (Float16)**: 16-bit floating-point format. Half precision, standard for inference.

**GELU (Gaussian Error Linear Unit)**: Activation function used in Transformers.

**GGUF**: File format for quantized models (llama.cpp). Successor to GGML.

**GPTQ**: Post-training quantization method using Hessian information. Accurate 4-bit quantization.

**GQA (Grouped-Query Attention)**: Attention variant where groups of heads share K, V. Memory-efficient compromise between MHA and MQA.

**Greedy Decoding**: Always picking the highest probability token. Deterministic but boring.

**Inference**: Using a trained model to make predictions (vs training).

**Instruct Model**: Model fine-tuned to follow instructions (vs base model or chat model).

**KV Cache**: Cached key and value tensors from previous tokens. Speeds up generation but consumes memory.

**LoRA (Low-Rank Adaptation)**: Efficient fine-tuning method that adds small adapter matrices.

**MHA (Multi-Head Attention)**: Standard attention with multiple parallel attention heads.

**MLP (Multi-Layer Perceptron)**: Feed-forward neural network. In Transformers, the layer after attention.

**MoE (Mixture of Experts)**: Architecture with multiple "expert" networks; only a subset are active per token.

**MQA (Multi-Query Attention)**: Attention variant with single shared K, V across all heads. Very memory-efficient.

**NF4 (NormalFloat4)**: 4-bit quantization format optimized for normal distributions. Used in QLoRA.

**Paged Attention**: Memory management technique (vLLM) that eliminates fragmentation. Enables much higher throughput.

**Parameters**: The billions of learned numbers (weights) in a model.

**Perplexity**: Metric for how "surprised" a model is by text. Lower is better.

**Prefill**: Initial processing of prompt (all tokens at once). Fast, compute-bound.

**Prompt Engineering**: Crafting inputs to get better outputs from LLMs.

**Quantization**: Reducing precision of weights (e.g., FP16 â†’ INT4) to save memory.

**RAG (Retrieval-Augmented Generation)**: Adding external knowledge by retrieving relevant documents.

**RMSNorm**: Simpler variant of LayerNorm. Used by LLaMA, Mistral.

**RoPE (Rotary Position Embedding)**: Position encoding method that rotates Q, K vectors. Enables extrapolation.

**Safetensors**: Safe format for storing weights (vs pickles which can execute code).

**Sampling**: Randomly picking next token from probability distribution (vs greedy).

**Sequence**: The series of tokens in context (prompt + generated output so far).

**Sliding Window Attention**: Attention limited to fixed-size window. Enables longer effective context.

**Speculative Decoding**: Using small draft model to propose tokens, verified by larger model. 2-3Ã— speedup.

**SwiGLU**: Activation function variant used in LLaMA. Gated Linear Unit with Swish.

**Temperature**: Parameter controlling randomness. Higher = more random, lower = more focused.

**Token**: Subword unit that models process. Not always a full word.

**Tokenizer**: Algorithm that splits text into tokens.

**Top-k**: Sampling from only the k most likely tokens.

**Top-p (Nucleus)**: Sampling from smallest set of tokens with cumulative probability â‰¥ p.

**Transformer**: Neural network architecture using attention. Basis of modern LLMs.

**VRAM**: Video RAM on GPU. Main bottleneck for running large models.

---

## Conclusion

Running LLMs locally is fundamentally about:

1. **Memory Management**: Fitting model + KV cache in VRAM
2. **Quantization Trade-offs**: Balancing size vs quality
3. **Proper Formatting**: Using correct chat templates
4. **Hardware Selection**: Matching model size to GPU capacity
5. **Tool Selection**: Choosing the right runtime for your use case

**Key Takeaways:**

- Start small: 7B models are surprisingly capable
- Quantization is your friend: Q4_K_M is the sweet spot
- Context is expensive: KV cache scales quadratically
- Prompting > Fine-tuning: For most use cases
- Privacy & control: Main reasons to run locally
- Community is vibrant: New optimizations constantly

**Next Steps:**

1. Choose a model from HuggingFace
2. Pick a runtime (Ollama for ease, llama.cpp for control, vLLM for production)
3. Start with 4-bit quantization
4. Experiment with prompts and parameters
5. Monitor memory usage
6. Scale up hardware as needed

**Resources:**

- r/LocalLLaMA (Reddit community)
- HuggingFace Discussions
- llama.cpp GitHub Issues
- LangChain Documentation
- "Attention is All You Need" paper

**Remember**: The field moves fast. Best models, tools, and techniques change every few months. Stay curious, experiment, and engage with the community.

---

**Happy local LLMing! ðŸ¦™**

---

*This guide is provided as-is for educational purposes. Always review model licenses and ensure compliance with applicable laws and regulations.*