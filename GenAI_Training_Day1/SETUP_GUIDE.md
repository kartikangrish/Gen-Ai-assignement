# Setup & Execution Guide

## ✅ Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- ~2GB disk space for models
- Internet connection (to download models)

## 📦 Installation Steps

### Step 1: Navigate to the Directory
```bash
cd GenAI_Training_Day1
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate it
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

This installs:
- `sentence-transformers` - For text embeddings
- `scikit-learn` - For similarity calculations
- `numpy` - For numerical operations
- `requests` - For API calls
- `torch` - Deep learning backend

**Installation may take 5-10 minutes** (first time downloads large models)

### Step 4: Verify Installation
```bash
python -c "from sentence_transformers import SentenceTransformer; print('✓ Ready!')"
```

---

## 🏃 Running the Exercises

### Exercise 1: Text Embeddings (No Setup Required)
```bash
python exercise1_embeddings.py
```

**Expected Output:**
- Shows 3 sample sentences
- First 5 dimensions of each embedding
- 3x3 similarity matrix
- Interpretation of scores

**Runtime:** ~30-60 seconds (first time slower due to model download)

### Exercise 2: LLM API Calling

#### Option A: Using Claude API (Recommended)

1. **Get API Key:**
   - Sign up at https://console.anthropic.com
   - Create an API key

2. **Set Environment Variable:**
   ```bash
   export ANTHROPIC_API_KEY="sk-ant-..."
   ```

3. **Update the Script:**
   Edit `exercise2_llm_api.py` and update:
   ```python
   API_ENDPOINT = "https://api.anthropic.com/v1/messages"
   API_KEY = os.environ.get("ANTHROPIC_API_KEY")
   ```

4. **Run:**
   ```bash
   python exercise2_llm_api.py
   ```

#### Option B: Using Local Mock Response

If you don't have an API key, run with mock data:
```bash
python exercise2_llm_api.py --mock
```

### Exercise 3: Combined Pipeline (No Setup Required)
```bash
python exercise3_bonus.py
```

**Expected Output:**
- Embeddings for reference and candidate prompts
- Similarity scores for each candidate
- Best matching prompt highlighted
- Final JSON results

**Runtime:** ~30-60 seconds

---

## 🔧 Troubleshooting

### Issue: "ModuleNotFoundError: No module named 'sentence_transformers'"

**Solution:**
```bash
pip install --upgrade sentence-transformers
```

### Issue: "No module named 'torch'"

**Solution:**
```bash
pip install torch torchvision torchaudio
```

### Issue: SSL Certificate Error

**Solution:**
```bash
pip install --upgrade certifi
# On macOS, run:
/Applications/Python\ 3.x/Install\ Certificates.command
```

### Issue: Out of Memory

**Solution:**
Use a smaller embedding model:
```python
model = SentenceTransformer('distiluse-base-multilingual-cased-v2')
```

### Issue: API Rate Limit Exceeded

**Solution:**
- Wait a few minutes before retrying
- Add delays between requests:
```python
import time
time.sleep(2)  # Wait 2 seconds
```

### Issue: Very Slow First Run

**Solution:**
- First run downloads ~500MB models
- Subsequent runs use cached models
- Consider running on a machine with faster internet

---

## 📊 Expected Runtime

| Exercise | First Run | Subsequent Runs |
|----------|-----------|-----------------|
| Exercise 1 | 1-2 min | 10-30 sec |
| Exercise 2 | 2-3 min | 20-40 sec |
| Exercise 3 | 1-2 min | 10-30 sec |

---

## 🎯 Quick Verification Checklist

- [ ] Python 3.8+ installed
- [ ] Virtual environment created and activated
- [ ] Dependencies installed (`pip list` shows required packages)
- [ ] Exercise 1 runs without errors
- [ ] Exercise 3 runs without errors
- [ ] API key configured (for Exercise 2)
- [ ] Can import all required libraries

---

## 💻 System Requirements

### Minimum
- CPU: Dual-core processor
- RAM: 4GB
- Storage: 3GB free
- Internet: Required for model download

### Recommended
- CPU: Quad-core processor
- RAM: 8GB+
- Storage: 5GB free
- GPU: Optional (faster embedding generation)

---

## 🚀 Advanced Setup

### GPU Acceleration (Optional)

If you have an NVIDIA GPU:

```bash
# Remove default torch
pip uninstall torch

# Install GPU version
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

Then verify:
```bash
python -c "import torch; print(torch.cuda.is_available())"
```

### Using Different Embedding Models

In `exercise1_embeddings.py`, try:
```python
# Smaller model (faster, less accurate)
model = SentenceTransformer('all-MiniLM-L6-v2')

# Larger model (slower, more accurate)
model = SentenceTransformer('all-mpnet-base-v2')

# Lightweight model
model = SentenceTransformer('distiluse-base-multilingual-cased-v2')
```

### Offline Mode

After first run, models are cached. You can run offline:
```bash
# Set cache path (optional)
export SENTENCE_TRANSFORMERS_HOME=./cache

# Run exercises without internet after initial download
python exercise1_embeddings.py
```

---

## 📝 Next Steps

1. ✅ Complete all three exercises
2. 📖 Read through the code and comments
3. 🔄 Modify sentences and prompts
4. 🧪 Experiment with different parameters
5. 🔗 Combine exercises into your own pipeline

---

## ❓ FAQs

**Q: Can I use other embedding models?**
A: Yes! Any Sentence Transformer model works. Check https://www.sbert.net/docs/pretrained_models.html

**Q: Is API key free?**
A: Claude API has a free tier with monthly credits. Check https://console.anthropic.com

**Q: How do I compare with other LLM APIs?**
A: Exercise 2 is generic - update the endpoint and payload format for OpenAI, Hugging Face, etc.

**Q: Can I run on Apple Silicon?**
A: Yes! Install PyTorch for Apple Silicon: `pip install torch torchvision torchaudio`

**Q: How long are embeddings cached?**
A: Models are cached indefinitely after first download in `~/.cache/huggingface/`

---

## 🆘 Support

If you encounter issues:

1. Check this troubleshooting guide
2. Review the error message carefully
3. Search online for the specific error
4. Check requirements.txt versions match your environment

---

**Good luck with your GenAI training! 🚀**
