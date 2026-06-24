# Examples & Extensions Guide

This guide shows how to extend and customize the exercises with practical examples and advanced techniques.

---

## 🔄 Exercise 1: Advanced Embedding Examples

### Example 1.1: Semantic Search

Find the most similar document to a query:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

model = SentenceTransformer('all-MiniLM-L6-v2')

# Documents to search
documents = [
    "Python is a great programming language",
    "Machine learning models require training",
    "Dogs are loyal pets",
    "Deep learning uses neural networks",
    "Cats sleep most of the day"
]

# Query
query = "How do we train AI models?"

# Encode all
doc_embeddings = model.encode(documents)
query_embedding = model.encode(query)

# Find best match
similarities = cosine_similarity([query_embedding], doc_embeddings)[0]
best_idx = similarities.argmax()

print(f"Query: {query}")
print(f"Best match: {documents[best_idx]}")
print(f"Similarity: {similarities[best_idx]:.4f}")
```

**Use cases:** Document retrieval, FAQ matching, content recommendation

---

### Example 1.2: Clustering Similar Texts

Group similar sentences together:

```python
from sentence_transformers import SentenceTransformer
from sklearn.cluster import KMeans
import numpy as np

model = SentenceTransformer('all-MiniLM-L6-v2')

texts = [
    "Python programming tutorial",
    "Learn Java coding",
    "JavaScript basics",
    "Dog training tips",
    "Cat behavior guide",
    "Pet care advice"
]

# Generate embeddings
embeddings = model.encode(texts)

# Cluster into 2 groups
kmeans = KMeans(n_clusters=2, random_state=42)
labels = kmeans.fit_predict(embeddings)

# Display results
for text, label in zip(texts, labels):
    print(f"Cluster {label}: {text}")
```

**Output:**
```
Cluster 0: Python programming tutorial
Cluster 0: Learn Java coding
Cluster 0: JavaScript basics
Cluster 1: Dog training tips
Cluster 1: Cat behavior guide
Cluster 1: Pet care advice
```

**Use cases:** Content categorization, topic modeling, document organization

---

### Example 1.3: Duplicate Detection

Find near-duplicate texts:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

model = SentenceTransformer('all-MiniLM-L6-v2')

texts = [
    "The quick brown fox jumps over the lazy dog",
    "A quick brown fox jumps over a lazy dog",
    "The weather is nice today",
    "Today the weather is very nice"
]

embeddings = model.encode(texts)
similarity_matrix = cosine_similarity(embeddings)

THRESHOLD = 0.85
print("Potential duplicates (similarity > 0.85):")

for i in range(len(texts)):
    for j in range(i + 1, len(texts)):
        sim = similarity_matrix[i][j]
        if sim > THRESHOLD:
            print(f"  {sim:.4f}: '{texts[i]}' <-> '{texts[j]}'")
```

**Use cases:** Data deduplication, plagiarism detection, quality assurance

---

## 🔗 Exercise 2: Advanced API Examples

### Example 2.1: Streaming Responses

Handle streamed API responses:

```python
import requests
import json

def stream_response(query):
    payload = {
        "model": "claude-3-5-sonnet-20241022",
        "messages": [{"role": "user", "content": query}],
        "stream": True
    }
    
    with requests.post(
        "https://api.anthropic.com/v1/messages",
        headers={"Authorization": f"Bearer {API_KEY}"},
        json=payload,
        stream=True
    ) as response:
        for line in response.iter_lines():
            if line:
                data = json.loads(line.decode().split('data: ')[1])
                if 'delta' in data:
                    print(data['delta']['text'], end='', flush=True)

stream_response("What is machine learning?")
```

**Benefits:** Real-time responses, better UX, memory efficient for long responses

---

### Example 2.2: Batch Processing

Process multiple queries efficiently:

```python
import requests
import json
from concurrent.futures import ThreadPoolExecutor

def send_query(query, temperature=0.7):
    payload = {
        "model": "claude-3-5-sonnet-20241022",
        "messages": [{"role": "user", "content": query}],
        "temperature": temperature,
        "max_tokens": 500
    }
    
    response = requests.post(
        "https://api.anthropic.com/v1/messages",
        headers={"Authorization": f"Bearer {API_KEY}"},
        json=payload
    )
    
    return response.json()

queries = [
    "What is AI?",
    "Explain machine learning",
    "Define deep learning"
]

# Process in parallel
with ThreadPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(send_query, queries))

for query, result in zip(queries, results):
    reply = result['choices'][0]['content'][0]['text']
    print(f"Q: {query}\nA: {reply}\n")
```

**Benefits:** Process multiple queries faster, better resource utilization

---

### Example 2.3: Retry Logic with Exponential Backoff

Handle API failures gracefully:

```python
import requests
import time

def send_query_with_retry(query, max_retries=3):
    for attempt in range(max_retries):
        try:
            payload = {
                "model": "claude-3-5-sonnet-20241022",
                "messages": [{"role": "user", "content": query}],
            }
            
            response = requests.post(
                "https://api.anthropic.com/v1/messages",
                headers={"Authorization": f"Bearer {API_KEY}"},
                json=payload,
                timeout=30
            )
            
            response.raise_for_status()
            return response.json()
            
        except requests.exceptions.RequestException as e:
            wait_time = 2 ** attempt  # Exponential backoff
            print(f"Attempt {attempt + 1} failed: {str(e)}")
            
            if attempt < max_retries - 1:
                print(f"Retrying in {wait_time} seconds...")
                time.sleep(wait_time)
            else:
                print("Max retries exceeded")
                return None

result = send_query_with_retry("What is AI?")
```

**Benefits:** Automatic recovery from transient failures, reduces manual intervention

---

## 🚀 Exercise 3: Advanced Pipeline Examples

### Example 3.1: Multi-Step Refinement

Use embeddings to progressively refine queries:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

class ProgressiveRefiner:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
    
    def refine_query(self, initial_query, refinements, threshold=0.7):
        """Progressively refine query through refinements"""
        current = initial_query
        
        for round_num, refinement_options in enumerate(refinements, 1):
            print(f"\nRound {round_num}:")
            print(f"Current: {current}")
            
            # Find best refinement
            all_texts = refinement_options + [current]
            embeddings = self.model.encode(all_texts)
            
            current_emb = embeddings[-1]
            option_embs = embeddings[:-1]
            
            similarities = cosine_similarity([current_emb], option_embs)[0]
            best_idx = similarities.argmax()
            
            if similarities[best_idx] > threshold:
                current = refinement_options[best_idx]
                print(f"Refined to: {current}")
            else:
                print("No better refinement found")
        
        return current

# Usage
refiner = ProgressiveRefiner()

initial = "machine learning"
refinements = [
    ["supervised learning", "unsupervised learning", "reinforcement learning"],
    ["neural networks", "decision trees", "support vector machines"],
    ["convolutional networks", "recurrent networks", "transformers"]
]

best_query = refiner.refine_query(initial, refinements)
print(f"\nFinal optimized query: {best_query}")
```

---

### Example 3.2: Hybrid Search

Combine semantic and keyword search:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity
import re

class HybridSearch:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
    
    def semantic_score(self, query, documents):
        """Calculate semantic similarity"""
        query_emb = self.model.encode(query)
        doc_embs = self.model.encode(documents)
        scores = cosine_similarity([query_emb], doc_embs)[0]
        return scores
    
    def keyword_score(self, query, documents):
        """Calculate keyword overlap"""
        query_words = set(re.findall(r'\w+', query.lower()))
        scores = []
        
        for doc in documents:
            doc_words = set(re.findall(r'\w+', doc.lower()))
            overlap = len(query_words & doc_words) / max(len(query_words), 1)
            scores.append(overlap)
        
        return scores
    
    def hybrid_search(self, query, documents, alpha=0.6):
        """Combine semantic and keyword scores"""
        semantic = self.semantic_score(query, documents)
        keyword = self.keyword_score(query, documents)
        
        # Combined score (alpha=0.6 means 60% semantic, 40% keyword)
        combined = alpha * semantic + (1 - alpha) * keyword
        
        best_idx = combined.argmax()
        return documents[best_idx], combined[best_idx]

# Usage
search = HybridSearch()
documents = [
    "Machine learning algorithms for data analysis",
    "How to learn machine learning programming",
    "The weather today is machine learning warm"
]

query = "how to learn ML"
result, score = search.hybrid_search(query, documents)
print(f"Query: {query}")
print(f"Best match: {result}")
print(f"Score: {score:.4f}")
```

---

### Example 3.3: Context-Aware Selection

Select queries based on conversation history:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

class ContextAwareSelector:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.conversation_history = []
    
    def select_best_followup(self, followup_options):
        """Select follow-up based on conversation context"""
        
        if not self.conversation_history:
            return followup_options[0]
        
        # Combine conversation context
        context = " ".join(self.conversation_history)
        
        # Find best match
        context_emb = self.model.encode(context)
        option_embs = self.model.encode(followup_options)
        
        similarities = cosine_similarity([context_emb], option_embs)[0]
        best_idx = similarities.argmax()
        
        return followup_options[best_idx]
    
    def add_to_history(self, text):
        self.conversation_history.append(text)

# Usage
selector = ContextAwareSelector()
selector.add_to_history("We discussed machine learning")
selector.add_to_history("Specifically about neural networks")

options = [
    "Tell me about convolutional networks",
    "What's the weather like?",
    "Explain recurrent networks"
]

best = selector.select_best_followup(options)
print(f"Best follow-up: {best}")
```

---

## 🎓 Learning Projects

### Project 1: Smart FAQ Matcher

Build an FAQ system that finds best-matching questions:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

class FAQMatcher:
    def __init__(self, faqs):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.questions = [faq['question'] for faq in faqs]
        self.answers = [faq['answer'] for faq in faqs]
        self.question_embeddings = self.model.encode(self.questions)
    
    def find_answer(self, user_question, threshold=0.5):
        user_emb = self.model.encode(user_question)
        similarities = cosine_similarity([user_emb], self.question_embeddings)[0]
        
        best_idx = similarities.argmax()
        best_sim = similarities[best_idx]
        
        if best_sim > threshold:
            return {
                'question': self.questions[best_idx],
                'answer': self.answers[best_idx],
                'confidence': best_sim
            }
        else:
            return {
                'question': None,
                'answer': "I couldn't find a matching answer",
                'confidence': best_sim
            }

# Usage
faqs = [
    {'question': 'How do I reset my password?', 'answer': 'Click "Forgot Password" on login page'},
    {'question': 'How do I contact support?', 'answer': 'Email support@company.com'},
    {'question': 'What is your refund policy?', 'answer': '30-day money-back guarantee'}
]

matcher = FAQMatcher(faqs)
result = matcher.find_answer('I forgot my login password')
print(f"Best match: {result['question']}")
print(f"Answer: {result['answer']}")
```

---

### Project 2: Semantic Code Search

Find similar code snippets:

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity

class CodeSearcher:
    def __init__(self):
        self.model = SentenceTransformer('all-MiniLM-L6-v2')
        self.code_snippets = []
        self.embeddings = None
    
    def index_code(self, snippets):
        self.code_snippets = snippets
        self.embeddings = self.model.encode(snippets)
    
    def search(self, query, top_k=3):
        query_emb = self.model.encode(query)
        similarities = cosine_similarity([query_emb], self.embeddings)[0]
        
        top_indices = similarities.argsort()[-top_k:][::-1]
        
        results = []
        for idx in top_indices:
            results.append({
                'snippet': self.code_snippets[idx],
                'similarity': similarities[idx]
            })
        
        return results

# Usage
searcher = CodeSearcher()
code_snippets = [
    "def hello():\n    print('Hello World')",
    "result = sum([1, 2, 3, 4, 5])",
    "for i in range(10):\n    print(i)"
]

searcher.index_code(code_snippets)
results = searcher.search("print greeting message")

for r in results:
    print(f"Match (similarity: {r['similarity']:.3f}):")
    print(r['snippet'])
    print()
```

---

## 📊 Performance Tips

### Batch Processing
```python
# ✅ Good: Process in batches
embeddings = model.encode(texts, batch_size=32, show_progress_bar=True)

# ❌ Slow: Process one by one
embeddings = [model.encode(text) for text in texts]
```

### Caching
```python
# Cache embeddings to avoid recomputation
import pickle

# Save
embeddings = model.encode(texts)
with open('embeddings.pkl', 'wb') as f:
    pickle.dump(embeddings, f)

# Load
with open('embeddings.pkl', 'rb') as f:
    embeddings = pickle.load(f)
```

### Dimensionality
```python
# Reduce dimensions for faster similarity computation
from sklearn.decomposition import PCA

pca = PCA(n_components=96)
reduced_embeddings = pca.fit_transform(embeddings)
# Faster similarity with minimal quality loss
```

---

## 🔍 Debugging Tips

### Check embedding quality
```python
# Verify embeddings are diverse
import numpy as np

embeddings = model.encode(texts)
mean_sim = np.mean([
    cosine_similarity([e], embeddings)[0].mean()
    for e in embeddings
])
print(f"Mean self-similarity: {mean_sim:.3f}")  # Should be < 0.95
```

### Monitor API usage
```python
# Track token usage
def track_api_call(response):
    tokens = response.get('usage', {}).get('output_tokens', 0)
    print(f"Tokens used: {tokens}")
    return tokens

total_tokens = 0
for query in queries:
    response = send_query(query)
    total_tokens += track_api_call(response)

print(f"Total tokens: {total_tokens}")
```

---

## 📚 Next Steps

1. Implement one of the projects above
2. Combine multiple examples into a larger system
3. Add error handling and logging
4. Deploy as a web service
5. Monitor performance and costs

---

Happy exploring! 🚀
