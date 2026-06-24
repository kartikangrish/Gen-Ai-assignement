# GenAI Training - Day 1: Complete Index

Welcome to GenAI Training Day 1! This folder contains everything you need to learn about text embeddings, LLM APIs, and building AI pipelines.

## 📖 Start Here

**First time here?** → Start with [QUICK_START.md](QUICK_START.md)  
**Need detailed setup?** → See [SETUP_GUIDE.md](SETUP_GUIDE.md)  
**Want full documentation?** → Read [README.md](README.md)  

---

## 🎓 Three Core Exercises

### Exercise 1: Text Embeddings & Similarity Comparison
**File:** [exercise1_embeddings.py](exercise1_embeddings.py)  
**Duration:** 10 minutes  
**Prerequisites:** None  
**What you learn:**
- How to load Sentence Transformer models
- Convert text to embeddings (vector representations)
- Calculate semantic similarity using cosine distance
- Interpret similarity scores

**Key concepts:**
- Embeddings capture semantic meaning
- Similarity scores range from 0 (different) to 1 (same)
- First 5 dimensions show the vector structure

**Run it:**
```bash
python exercise1_embeddings.py
```

---

### Exercise 2: Calling LLM via API
**File:** [exercise2_llm_api.py](exercise2_llm_api.py)  
**Duration:** 10 minutes  
**Prerequisites:** API key (optional for learning)  
**What you learn:**
- How to structure API requests
- Send queries to LLM endpoints
- Parse JSON responses
- Handle temperature and other parameters

**Key concepts:**
- Temperature controls response creativity (0=deterministic, 1=creative)
- Proper error handling for API failures
- Response parsing from nested JSON structures

**Run it:**
```bash
export ANTHROPIC_API_KEY="your-key"
python exercise2_llm_api.py
```

---

### Exercise 3: Combined Embeddings + LLM Pipeline
**File:** [exercise3_bonus.py](exercise3_bonus.py)  
**Duration:** 10 minutes  
**Prerequisites:** None  
**What you learn:**
- Integrate embeddings with LLM workflows
- Intelligently select prompts based on similarity
- Build complete end-to-end pipelines
- Handle multi-step processes

**Key concepts:**
- Use embeddings to preprocess inputs
- Select best option before expensive LLM call
- Combine multiple AI techniques

**Run it:**
```bash
python exercise3_bonus.py
```

---

## 🛠️ Setup & Validation

### test_setup.py
Run this first to validate your environment:
```bash
python test_setup.py
```

Checks:
- ✅ Python version
- ✅ All dependencies installed
- ✅ Model can be loaded
- ✅ Similarity calculation works
- ✅ API connectivity

---

## 📚 Additional Resources

### Documentation Files

| File | Purpose | Read when... |
|------|---------|--------------|
| [QUICK_START.md](QUICK_START.md) | 5-minute setup | You're in a hurry |
| [SETUP_GUIDE.md](SETUP_GUIDE.md) | Detailed installation | You have issues |
| [README.md](README.md) | Complete guide | You want full details |
| [EXAMPLES_AND_EXTENSIONS.md](EXAMPLES_AND_EXTENSIONS.md) | Advanced examples | You want to go deeper |

### Code Files

| File | Purpose |
|------|---------|
| exercise1_embeddings.py | Text embeddings basics |
| exercise2_llm_api.py | LLM API integration |
| exercise3_bonus.py | Complete pipeline |
| test_setup.py | Environment validation |
| requirements.txt | Python dependencies |

---

## 🎯 Learning Path

### Beginner (30 minutes)
1. Read [QUICK_START.md](QUICK_START.md)
2. Run `python test_setup.py`
3. Run `python exercise1_embeddings.py`
4. Run `python exercise3_bonus.py`

### Intermediate (1 hour)
1. Complete Beginner path
2. Read [README.md](README.md) for detailed explanations
3. Configure API key for Exercise 2
4. Run `python exercise2_llm_api.py`
5. Modify sentences/prompts and re-run

### Advanced (2+ hours)
1. Complete Beginner & Intermediate paths
2. Study [EXAMPLES_AND_EXTENSIONS.md](EXAMPLES_AND_EXTENSIONS.md)
3. Implement one of the advanced projects
4. Build your own pipeline combining all techniques

---

## 🚀 Quick Commands

### Setup
```bash
cd GenAI_Training_Day1
pip install -r requirements.txt
python test_setup.py
```

### Run All Exercises
```bash
python exercise1_embeddings.py  # ~30 sec
python exercise3_bonus.py       # ~30 sec
python exercise2_llm_api.py     # requires API key, ~30 sec
```

### Validate Setup
```bash
python test_setup.py  # Full diagnostic
```

---

## 🎓 Key Concepts Summary

### Embeddings
```
Text → Embedding Model → Vector (384 dimensions)
       ↓
High-dimensional representation of semantic meaning
```

**Example:**
- "I love cats" → [0.2, -0.5, 0.1, ..., 0.3]
- "I adore cats" → [0.21, -0.51, 0.09, ..., 0.32]
- Similarity = 0.98 (very similar)

### Similarity Scoring
```
Cosine Similarity(v1, v2) = (v1 · v2) / (||v1|| × ||v2||)
Result ranges: 0 (orthogonal) to 1 (parallel)
```

### LLM API Calling
```
Request → API Endpoint → Model Processing → Response → Parse & Extract
  ↓                          ↓
Prompt                    Temperature
Temperature            Parameters
Max Tokens
```

### Combined Pipeline
```
Input Texts
    ↓
Generate Embeddings
    ↓
Calculate Similarity
    ↓
Select Best Match
    ↓
Send to LLM
    ↓
Get Response
```

---

## ⚠️ Common Pitfalls to Avoid

### ❌ Running Exercise 2 without API key
**✅ Fix:** Get key from https://console.anthropic.com

### ❌ Not installing requirements
**✅ Fix:** Run `pip install -r requirements.txt`

### ❌ Slow first run
**✅ Expected:** Models download on first run (~500MB)

### ❌ Import errors
**✅ Fix:** Ensure virtual environment is activated

### ❌ OOM (Out of Memory)
**✅ Fix:** Use smaller embedding model or reduce batch size

---

## 🔗 Integration Examples

### Basic: Find Similar Documents
```python
embeddings = model.encode(documents)
similarity = cosine_similarity([query_emb], embeddings)
best_doc = documents[similarity.argmax()]
```

### Intermediate: Semantic Search
```python
# From EXAMPLES_AND_EXTENSIONS.md
# Complete working examples included
```

### Advanced: Smart Routing
```python
# Route to different LLMs based on query similarity
if similarity > 0.8:
    use_model_A()
else:
    use_model_B()
```

---

## 📊 Performance Expectations

| Task | Time | Notes |
|------|------|-------|
| Load model | 2-5 sec | First time only |
| Encode 1000 texts | 5-10 sec | Batched |
| API call | 1-3 sec | Varies by network |
| Similarity matrix | <1 sec | Fast computation |

---

## 🆘 Getting Help

### Check
1. [SETUP_GUIDE.md](SETUP_GUIDE.md) - Troubleshooting section
2. [README.md](README.md) - FAQ section
3. Python error messages - Often self-explanatory

### Try
1. Run `python test_setup.py` for diagnostics
2. Check internet connection
3. Verify API key (if using Exercise 2)
4. Update packages: `pip install --upgrade -r requirements.txt`

### Contact
- Claude Code: `/help`
- Check GitHub issues: https://github.com/anthropics/claude-code/issues

---

## ✨ What's Next?

After completing all exercises:

1. **Experiment:** Change sentences, add more data
2. **Extend:** Implement examples from EXAMPLES_AND_EXTENSIONS.md
3. **Integrate:** Use in your own projects
4. **Deploy:** Build a web service with these components
5. **Monitor:** Track costs and performance

---

## 📈 Success Metrics

After this training, you should be able to:

- ✅ Explain what embeddings are and why they're useful
- ✅ Calculate similarity between pieces of text
- ✅ Call LLM APIs and parse responses
- ✅ Combine multiple AI techniques into pipelines
- ✅ Handle errors and edge cases
- ✅ Understand temperature and other parameters
- ✅ Optimize for performance and cost

---

## 🎉 Ready to Start?

```bash
# Option 1: Quick start (5 min)
cd GenAI_Training_Day1
python test_setup.py
python exercise1_embeddings.py

# Option 2: Full path (2 hours)
cd GenAI_Training_Day1
pip install -r requirements.txt
python test_setup.py
python exercise1_embeddings.py
python exercise3_bonus.py
# Then read documentation and advanced examples

# Option 3: Help me understand first
# Read this file, then QUICK_START.md, then run exercises
```

---

**Happy Learning! Let's explore GenAI! 🚀**

For questions: Check [README.md](README.md) → [SETUP_GUIDE.md](SETUP_GUIDE.md) → [EXAMPLES_AND_EXTENSIONS.md](EXAMPLES_AND_EXTENSIONS.md)
