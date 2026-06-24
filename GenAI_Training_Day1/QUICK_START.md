# Quick Start Guide

Get started with GenAI Training Day 1 exercises in 5 minutes!

## ⚡ 30-Second Setup

```bash
cd GenAI_Training_Day1
pip install -r requirements.txt
python test_setup.py
```

## 🚀 Run Exercises

### Exercise 1: Text Embeddings (30 seconds)
```bash
python exercise1_embeddings.py
```
✅ See embeddings and similarity scores  
📊 Understand semantic relationships  

### Exercise 3: Combined Pipeline (30 seconds)
```bash
python exercise3_bonus.py
```
✅ Find best matching prompt  
🔄 Complete end-to-end pipeline  

### Exercise 2: LLM API (requires setup)
```bash
# First, get your API key at https://console.anthropic.com
export ANTHROPIC_API_KEY="sk-ant-..."
python exercise2_llm_api.py
```
✅ Call LLM with dynamic input  
🎯 Parse and handle responses  

---

## 📁 File Structure

```
GenAI_Training_Day1/
├── exercise1_embeddings.py      # Text embeddings
├── exercise2_llm_api.py         # LLM API calling  
├── exercise3_bonus.py           # Combined pipeline
├── test_setup.py                # Validate setup
├── requirements.txt             # Dependencies
├── README.md                    # Full documentation
├── SETUP_GUIDE.md               # Detailed setup
├── EXAMPLES_AND_EXTENSIONS.md   # Advanced examples
└── QUICK_START.md              # This file
```

---

## 📋 What You'll Learn

| Exercise | Topic | Time |
|----------|-------|------|
| 1 | Text Embeddings & Similarity | 10 min |
| 2 | LLM API Calling | 10 min |
| 3 | Combined Pipeline | 10 min |

---

## ✅ Checklist

- [ ] Python 3.8+ installed
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] Exercise 1 runs without errors
- [ ] Exercise 3 runs without errors
- [ ] (Optional) API key configured for Exercise 2

---

## 🆘 Common Issues

### "ModuleNotFoundError"
```bash
pip install --upgrade -r requirements.txt
```

### "Slow first run"
→ Normal! Models download on first use (~500MB)

### "No module named 'torch'"
```bash
pip install torch
```

See [SETUP_GUIDE.md](SETUP_GUIDE.md) for more troubleshooting.

---

## 📚 Next Steps

1. ✅ Run all exercises
2. 📖 Read [README.md](README.md) for details
3. 🔍 Check [EXAMPLES_AND_EXTENSIONS.md](EXAMPLES_AND_EXTENSIONS.md) for advanced use cases
4. 🔧 Customize with your own data

---

## 🎯 Key Concepts

### Embeddings
- Vector representation of text (384 dimensions)
- Capture semantic meaning
- Enable similarity comparison

### Similarity Scoring
- Cosine similarity: 0 (different) to 1 (same)
- Quantifies semantic closeness
- Used for matching, ranking, clustering

### LLM API
- Make requests with text prompts
- Receive AI-generated responses
- Control creativity with temperature

### Combined Pipeline
- Generate embeddings
- Find best match
- Send to LLM

---

## 💡 Pro Tips

- **Experiment:** Change sentences and parameters
- **Customize:** Use your own data and queries
- **Monitor:** Watch token usage and costs
- **Extend:** Build upon the basic exercises

---

## 🔗 External Resources

- [Sentence Transformers](https://www.sbert.net/)
- [Claude Documentation](https://docs.anthropic.com/)
- [Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)

---

## 🎉 Ready?

```bash
python exercise1_embeddings.py
```

Let's go! 🚀
