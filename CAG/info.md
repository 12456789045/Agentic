##  What is Cache-Augmented Generation (CAG)?
CAG is a retrieval-free approach that bypasses the usual step of querying external knowledge sources at inference time. Instead, it preloads relevant documents into the LLM's extended context window, precomputes the model’s key‑value (KV) cache, and reuses this during inference—so the model can generate responses without additional retrieval steps 

## IndexFlatL2():

Component--->	Meaning
Index	---> Data structure used to store and search vectors
Flat	----> Stores vectors without compression or clustering
L2	------> Uses Euclidean distance to calculate similarity