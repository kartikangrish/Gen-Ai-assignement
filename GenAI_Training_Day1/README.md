# GenAI Training – Day 1 - Hands-on Exercises

This folder contains complete solutions for the GenAI Training Day 1 exercises covering text embeddings, LLM API interaction, and a bonus combined pipeline.

## 📋 Contents

- **exercise1_embeddings.py** - Text embeddings & similarity comparison
- **exercise2_llm_api.py** - LLM API calling with dynamic input
- **exercise3_bonus.py** - Combined embeddings + LLM pipeline
- **requirements.txt** - All required dependencies
- **README.md** - This file

---

## 🚀 Quick Start

### 1. Install Dependencies

```bash
cd GenAI_Training_Day1
pip install -r requirements.txt
```

### 2. Run Exercises

```bash
# Exercise 1: Embeddings & Similarity
python exercise1_embeddings.py

# Exercise 2: LLM API (requires API key)
python exercise2_llm_api.py

# Bonus: Combined Pipeline
python exercise3_bonus.py
```

---

## 📝 Exercise Details

### Exercise 1: Text Embeddings & Similarity Comparison

**Objective:** Understand how to generate embeddings using Sentence Transformers and compute similarity between sentences.

**What it does:**
- Loads the `all-MiniLM-L6-v2` Sentence Transformer model
- Converts 3 sample sentences into embeddings
- Calculates cosine similarity between all pairs
- Displays first 5 dimensions of each embedding
- Prints a similarity score matrix

**Sample Output:**
```
Sentence 1: GenAI is transforming software development
  First 5 dimensions: [-0.1234  0.5678  -0.0912   0.3456  -0.2789]
  Embedding shape: (384,)

Similarity Score Matrix (Cosine Similarity)
S1: GenAI is transforming... | 1.0000 | 0.7845 | 0.1234
S2: Artificial Intelligence... | 0.7845 | 1.0000 | 0.1567
S3: I love playing cricket... | 0.1234 | 0.1567 | 1.0000
```

**Key Learning:**
- Embeddings are fixed-size vector representations of text
- Cosine similarity ranges from 0 (dissimilar) to 1 (identical)
- Semantically similar sentences have higher similarity scores

---

### Exercise 2: Calling LLM via API

**Objective:** Learn how to interact with an LLM using an API endpoint and process responses.

**What it does:**
- Creates an `LLMAPIClient` class for API communication
- Accepts dynamic user input
- Sends queries to the LLM with configurable parameters (temperature)
- Extracts and prints full JSON responses
- Handles API errors gracefully
- Compares responses with different temperature settings

**Key Features:**
- **Temperature Control:** Lower values (0.3) = more deterministic, higher values (0.7) = more creative
- **Error Handling:** Graceful exception handling for API failures
- **Response Parsing:** Extracts assistant's reply from nested JSON structure

**Setup:**
```python
# Replace with your actual API credentials
API_ENDPOINT = "https://api.anthropic.com/v1/messages"
API_KEY = "your-api-key-here"
```

**Key Learning:**
- How to structure API requests for LLM interactions
- Temperature affects response diversity and consistency
- Proper JSON response parsing and error handling

---

### Exercise 3 (Bonus): Combined Embeddings + LLM

**Objective:** Combine both exercises - generate embeddings for multiple prompts, select the most similar one, and prepare it for LLM API.

**What it does:**
- Generates embeddings for multiple candidate prompts
- Finds the most similar prompt to a reference
- Calculates similarity scores for all candidates
- Selects the best match based on highest similarity
- Prepares selected prompt for LLM API

**Workflow:**
```
Input: Reference prompt + Multiple candidate prompts
  ↓
Step 1: Generate embeddings for all prompts
  ↓
Step 2: Calculate similarity scores
  ↓
Step 3: Select best matching prompt
  ↓
Step 4: Send to LLM API
```

**Example:**
```
Reference: "How does machine learning improve software development?"

Candidates:
  [1] 0.8234 - "What is machine learning and its applications?"
  [2] 0.7912 - "Can AI enhance developer productivity?"
  [3] 0.1456 - "Tell me about natural language processing"
  [4] 0.2345 - "How do we build better recommendation systems?"

Best Match: "What is machine learning and its applications?" (0.8234)
```

**Key Learning:**
- Practical integration of embeddings with LLM APIs
- Intelligent prompt selection based on semantic similarity
- End-to-end pipeline design

---

## 🔧 Configuration

### Exercise 1: Embeddings
- **Model:** `all-MiniLM-L6-v2` (384-dimensional embeddings)
- **Similarity Metric:** Cosine similarity
- **Sentences:** Customizable in the script

### Exercise 2: LLM API
- **Model:** `claude-3-5-sonnet-20241022`
- **Temperature Range:** 0.0 - 1.0 (default: 0.7)
- **Max Tokens:** 1024
- **API Endpoint:** Configure as needed

### Exercise 3: Combined Pipeline
- **Model:** Same as Exercise 1
- **Selection Method:** Highest cosine similarity
- **Output:** JSON with detailed results

---

## 📊 Understanding the Output

### Embeddings
- **First 5 dimensions:** Shows the structure of high-dimensional vectors
- **Embedding shape:** (384,) for all-MiniLM-L6-v2
- **These vectors capture semantic meaning of text**

### Similarity Scores
- **1.0:** Identical or nearly identical text
- **0.7-0.9:** Highly related semantically
- **0.4-0.6:** Moderately related
- **0.0-0.3:** Weakly related or unrelated

### LLM Responses
- **status_code:** HTTP status (200 = success)
- **choices[0].content[0].text:** The assistant's reply
- **usage:** Token count for billing purposes

---

## ⚠️ Important Notes

1. **API Key Security:** Never commit API keys to version control. Use environment variables or `.env` files.

2. **Rate Limits:** LLM APIs have rate limits. Handle them gracefully in production.

3. **Token Costs:** Each API call consumes tokens. Monitor usage for cost management.

4. **Model Selection:** `all-MiniLM-L6-v2` is lightweight (~80MB). Larger models provide better embeddings but require more resources.

5. **Error Handling:** Exercise 2 demonstrates basic error handling. Enhance for production use.

---

## 🎯 Learning Outcomes

After completing these exercises, you'll understand:

✅ How embeddings represent text as vectors  
✅ How to compute semantic similarity between texts  
✅ How to call LLM APIs and parse responses  
✅ How to handle temperature and other LLM parameters  
✅ How to build end-to-end pipelines combining multiple techniques  
✅ Best practices for error handling and API integration  

---

## 📚 Additional Resources

- [Sentence Transformers Documentation](https://www.sbert.net/)
- [Scikit-learn Metrics](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Claude API Documentation](https://docs.anthropic.com/)
- [Understanding Embeddings](https://platform.openai.com/docs/guides/embeddings)

---

## 🔄 Customization

### Exercise 1: Add More Sentences
```python
sentences = [
    "Your sentence 1",
    "Your sentence 2",
    "Your sentence 3",
    "Your sentence 4",
]
```

### Exercise 2: Custom System Prompt
```python
response = client.send_query(
    user_input="Your query",
    system_prompt="You are a helpful AI assistant specialized in...",
    temperature=0.5
)
```

### Exercise 3: Different Reference Prompt
```python
reference_prompt = "Your custom reference prompt"
candidate_prompts = ["Option 1", "Option 2", "Option 3"]
```

---

## 💡 Tips for Success

1. **Start with Exercise 1** to understand embeddings
2. **Run Exercise 2** to see LLM API interaction
3. **Combine both** with Exercise 3 for the complete picture
4. **Experiment** with different temperatures and prompts
5. **Monitor** API usage and costs
6. **Extend** with your own sentences and queries

---

Happy Learning! 🚀
