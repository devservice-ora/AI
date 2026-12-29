# 📘 AI Learning Guide

## 📄 Description
This guide organizes the learning notes from **My AI Learning** into a structured, progressive curriculum covering the foundations, workflows, practical applications, and governance of artificial intelligence. It connects an online-first, AI-era educational philosophy with core technical concepts—from traditional machine learning lifecycles and deep learning to Large Language Models (LLMs), computer vision, and machine translation—alongside hands-on prompting labs, concrete examples, data science stages, career skill stacking, and ethical AI deployment.

---

## 🎯 Learning Outcomes
After studying and practicing with this guide, you will be able to:
* **Define Core AI Concepts:** Distinguish between Artificial Intelligence, Symbolic AI, Machine Learning, Deep Learning, Natural Language Processing, and Generative vs. Non-Generative AI.
* **Apply the Machine Learning Lifecycle:** Differentiate among supervised, unsupervised, and reinforcement learning, and trace the 6-step ML development workflow (including diagnosing overfitting).
* **Explain Modern LLM Architecture:** Describe how Large Language Models operate using next-word prediction, transformers, embeddings, RAG, fine-tuning, model compression, and AI agents.
* **Analyze Applied AI Tasks:** Evaluate how computer vision (object detection, similarity search, image segmentation, OCR) and machine translation (homonyms, idioms, context, word order) behave in real-world use.
* **Engineer Effective Prompts:** Design structured, multimodal, and iterative prompts to expand, synthesize, transform, evaluate, converse, and trigger actions with chatbots while mitigating hallucinations.
* **Connect AI to Data Science & Ethics:** Outline the 7 stages of data science, the 4 types of data analytics, skill stacking strategies, and core ethical considerations including data quality, bias mitigation, and AI regulation.

---

## 📚 Core AI Glossary
| Term | Brief Definition |
| :--- | :--- |
| **Artificial Intelligence (AI)** | The science and engineering of making machines perform tasks that require human-like intelligence, such as reasoning, learning, and decision-making. |
| **AI Agent** | An LLM wrapped in additional code that enables it to plan, reflect, use tools, and take actions independently. |
| **Deep Learning** | A subset of machine learning using multi-layered artificial neural networks to learn complex patterns from data. |
| **Diffusion Model** | A primary category of generative AI models used to create images from text prompts. |
| **Embedding** | A compact list of numbers representing data (text, images, or audio) so computers can measure similarity and meaning. |
| **Fine-Tuning** | Further training a pre-trained base model on domain-specific data to specialize its performance. |
| **Foundation Model** | A broadly trained model (such as an LLM) that can generalize to many tasks it was not explicitly trained for. |
| **Generative AI** | AI that creates new, open-ended content—such as text, images, or music—based on patterns learned from training data. |
| **GPT** | *Generative Pre-trained Transformer*—a transformer-based foundation model pre-trained on massive text datasets to generate language. |
| **Hallucination** | When an AI model outputs plausible-sounding but factually incorrect or fabricated information. |
| **Large Language Model (LLM)** | A model trained on massive amounts of text to predict the next word and handle diverse language tasks. |
| **Machine Learning (ML)** | A subfield of AI where algorithms automatically improve at a task through experience and data rather than explicit rules. |
| **Model Compression** | Techniques to shrink models for efficiency: **Quantization** (fewer bits per parameter), **Distillation** (training a smaller model from a larger one), and **Pruning** (setting less important weights to zero). |
| **Natural Language Processing (NLP)** | A field focused on the interaction between computers and human language (e.g., translation, classification, Q&A). |
| **Neural Network** | A machine learning model composed of interconnected neurons (weights) organized in layers, inspired by the human brain. |
| **Overfitting** | When a model is too complex or fine-tuned to its training data and performs poorly on new, unseen data. |
| **Parameter (Weight)** | A numeric value inside a model that is adjusted during training to improve prediction accuracy. |
| **Prompt** | A set of instructions (text or multimodal) given to a generative AI model to guide its output. |
| **RAG (Retrieval Augmented Generation)** | A technique connecting an LLM to a vector database of domain-specific documents to ground answers and reduce hallucinations. |
| **RLHF** | *Reinforcement Learning from Human Feedback*—a method that aligns models using human evaluations of outputs. |
| **Transformer** | A neural network architecture that processes sequences of words in parallel, powering modern LLMs. |

---

## 🎓 Module 1: Educational Philosophy & Course Format
* **Teaching Philosophy:** Focuses on instilling values and knowledge so learners can absorb, understand, and apply concepts, ultimately becoming productive members of society. Grounded in lifelong learning and the belief that anyone can learn nearly any subject.
* **Course Delivery (Hybrid-Online):** Primarily online for flexibility and convenience, paired with targeted in-person touchpoints:
  * **One-on-One Lab Reviews:** In-class meetings for personalized feedback and support.
  * **Proctored Assessments:** In-person midterm and final exams to maintain assessment integrity.
* **AI-Era Mission:** Blend education and training to help students navigate the evolving "new AI norm."

---

## 🧠 Module 2: Foundations of AI & Intelligence
* **Artificial Intelligence (John McCarthy):** The science and engineering of making intelligent machines—simulating learning and intelligence so machines can achieve goals, handle ambiguity, and learn from experience.
* **Dimensions of Intelligence:** Tasks vary along a spectrum from simple (few rules, less intelligence needed) to complex (many rules, ambiguity, novel situations).
* **Symbolic AI vs. Machine Learning:**
  * *Symbolic AI:* Relies on human-written, explicit rules.
    * *Example:* A tax calculator using hard-coded `IF/THEN` rules for tax brackets.
  * *Machine Learning (ML):* Learns from data and examples. Formally, a program learns from experience ($E$) on tasks ($T$) measured by performance ($P$) if its performance improves with experience.
    * *Example:* An email spam filter trained on millions of emails labeled "spam" or "not spam" that improves automatically as new spam patterns appear.
* **Models & Parameters:**
  * **Model:** A function that takes inputs, applies weights/arguments, and produces outputs (numbers, categories, or structured/unstructured data).
  * **Parameter:** An internal number updated during training to improve accuracy.
  * **Major AI Model Domains:** Computer vision (e.g., OCR), automatic speech recognition (ASR), natural language processing (NLP), and audio generation (text-to-speech).

> **💡 Self-Check:** How does Symbolic AI differ from Machine Learning when faced with an ambiguous, real-world situation?

---

## ⚙️ Module 3: Machine Learning (ML) & Deep Learning

### 🔀 3.1 Three Primary ML Approaches
| Approach | How It Learns | Typical Use Cases |
| :--- | :--- | :--- |
| **Supervised Learning** | Trained on labeled data provided by human experts. | Predictive analytics: **regression** (predicting house prices) and **classification** (detecting spam or weeds). |
| **Unsupervised Learning** | Autonomously discovers hidden patterns without labels. | **Clustering** (grouping customers by buying habits) and **Association** (market basket analysis: "people who buy bread also buy butter"). |
| **Reinforcement Learning** | Trial and error using feedback from actions and experiences. | Decision-making agents (a robot learning to walk or an AI mastering chess via rewards/penalties). |

### 🔄 3.2 The 6-Step ML Development Process
*(Case example: Data Crunchers weed identification and eradication model)*
1. **Data Preparation:** Clean data, convert to structured formats, and remove missing or noisy/corrupted observations.
2. **Dataset Creation:**
   * *2a. Learning (Training) Data:* Used to train the model.
   * *2b. Testing Data:* Used to evaluate performance *(supervised learning only)*.
3. **Learning Process Loop – Selection:** Choose an algorithm suited to the problem and perform any required algorithm-specific preprocessing.
4. **Learning Process Loop – Evaluation:** Evaluate on training data. If acceptable, proceed to test data; otherwise, iterate with a new model or algorithm.
5. **Model Evaluation:** Validate on unseen test data. Watch for **overfitting**—where excessive complexity prevents accurate performance on unseen data—which requires returning to the learning loop.
   * *Example:* A weed-detection model that memorizes the exact lighting of its training field (99% accuracy) but fails to recognize the same weeds in a cloudy field (60% accuracy).
6. **Model Implementation:** Deploy and scale the validated model to handle big data in production.

### 🕸️ 3.3 Neural Networks & Deep Learning
* **Architecture:** Neurons (holding parameter weights) are grouped into **layers**, and each layer's output feeds into the next.
* **Deep Learning:** A subset of ML using multi-layered artificial neural networks to learn complex patterns through trial and error.
* **Training vs. Inference:** During *training*, weights are adjusted; during *inference*, the trained model takes an input and produces an output.

> **💡 Self-Check:** Why is Step 2b (Testing Data) kept separate from Step 2a (Learning Data), and what problem does this help you catch in Step 5?

---

## 🗣️ Module 4: NLP, LLMs & Generative AI

### 🧩 4.1 Generative vs. Non-Generative AI
* **Non-Generative (Discriminative / Predictive) AI:** Selects outputs from a pre-defined set of categories or numbers (e.g., classifying a photo as "cat" or "dog").
* **Generative AI:** Produces new, open-ended content (text, images, music) similar to its training data (e.g., LLMs, Diffusion Models, GANs).

### 🏗️ 4.2 Inside Large Language Models (LLMs)
LLMs are trained on massive text corpora (e-books, news, web text) to perform **language modeling: predicting the next word** using previously predicted words.
* **Core Building Blocks (2017 Transformer Breakthrough):** Tokenization, embeddings, transformers (parallel sequence processing), positional encoding (word order), entropy (uncertainty), and parameter scaling.
* **Training & Optimization:** Weight decay and batch normalization (preventing overfitting), memory management, multimodality (shared embeddings across text, image, audio, video), fine-tuning, RLHF (human feedback), meta-learning/few-shot adaptability, and explainability.
* **Lifecycle & Scaling Concepts:**
  * *Pre-training:* Unlabeled training on massive text (next-word prediction).
  * *Instruction Tuning:* Teaching a foundation model to follow directions and answer questions.
  * *Fine-Tuning vs. RAG:* Fine-tuning adapts model weights to a domain; **RAG** retrieves domain-specific documents from a vector database to reduce hallucinations.
    * *Example:* A hospital chatbot uses RAG to search the latest clinic policies before answering a patient's billing question, rather than guessing from outdated training data.
  * *Model Compression:* **Quantization** (fewer bits per weight, e.g., 32-bit to 8-bit), **Distillation** (smaller model learns from a larger one), and **Pruning** (zeroing out less important weights).
  * *Hardware:* **GPUs** execute parallel matrix math much faster than CPUs for training and inference.
  * *AI Agents:* LLMs wrapped in code to plan, reflect, collaborate, and take actions independently.

> **💡 Self-Check:** When would you choose RAG over fine-tuning to help an LLM answer questions about your own documents?

---

## 🛠️ Module 5: Applied AI Capabilities & Practice Labs

### 👁️ 5.1 Computer Vision
* **Object Detection:** Combines *object localization* (bounding box) + *image classification* (text label).
  * *Lab:* Use your phone's photo app or Google Photos to see how camera angles or bounding boxes change predicted labels.
* **Similarity Search:** Converts images, text, or audio into numeric **embeddings** and returns items with the shortest vector distance.
* **Image Segmentation:** Identifies every pixel belonging to a specific object.
  * *Lab:* Segment objects in a short video using the Segment Anything Model (SAM).
* **Optical Character Recognition (OCR):** Extracts editable text from images.
  * *Lab:* Photograph a receipt or document containing a table and observe where OCR succeeds or breaks down.

### 🌐 5.2 Machine Translation Challenges
* **Homonyms & Homographs:** Words with identical spelling (e.g., *bank*, *lead*, *tear*). *Lab:* Add surrounding context to force a translation model to switch meanings.
* **Word Order & Formality:** *Lab:* Translate *"adorable llamas"* and *"cute llamas"* into Spanish to check noun-adjective order, and add context to trigger formal vs. informal *"you"* (French, Spanish, Japanese).
* **Idiomatic vs. Literal:** *Lab:* Translate idioms like *"it's a piece of cake,"* *"spill the beans,"* or *"break the ice"* and check whether equivalent idioms appear.
* **Long-Range Dependencies:** *Lab:* Insert text between a gendered noun and its pronoun to see when agreement breaks down.

---

## 💬 Module 6: Prompt Engineering & Chatbot Workflows

### 🤖 6.1 Chatbot Ecosystem
* **Proprietary Web Chatbots:** ChatGPT, Gemini, Claude, Microsoft Copilot, Mistral.
* **Open / Hosted Models:** Meta AI, Cohere Coral, Hugging Face Chat, NVIDIA Nemotron.
* **Local / Compressed Models:** LM Studio for running smaller downloaded models offline.

### ✍️ 6.2 Prompting Best Practices Checklist
* [ ] Write detailed instructions and break complex requests into sub-tasks.
* [ ] Order steps logically (e.g., *"Give your reasoning first, then your answer"*).
* [ ] Set uncertainty expectations (e.g., *"If you're not sure, say so"*) to reduce **hallucinations**.
* [ ] Specify output format (table, numbered list, bullets) and wrap inputs in delimiters (` ``` `, `###`, `"""`).
* [ ] Assign a persona/role, include few-shot examples, and ask the chatbot to review its own work.
* [ ] **Multimodal tip:** For image prompts, ask the chatbot to *describe the image first* before performing the main task.

> **Example (Weak vs. Strong Prompt):**
> * *Weak:* "Summarize this article."
> * *Strong:* "You are a technical editor. Summarize the article delimited by `###` into a 3-row markdown table with columns: Key Concept, Why It Matters, Example. If any detail is unclear, state that it is not specified. ### [article text] ###"

### 🗂️ 6.3 Six Core Chatbot Workflows
| Workflow | Practical Applications & Prompting Tips |
| :--- | :--- |
| **Expand** | Ask follow-ups, brainstorm multiple options (ask in the plural), clarify confusion, or find missing vocabulary words. |
| **Synthesize** | Summarize long text (put instructions at the start and end with delimiters); label and tally discussion forum posts into a table. |
| **Transform** | Translate across multiple languages, compare translations, clean up speech-to-text drafts into business emails, and rewrite prompts. |
| **Evaluate** | Explicitly ask to *"check factual accuracy"* (cross-check across multiple chatbots); grade work by having AI solve the problem first; score essays quantitatively using predefined criteria (clarity, persuasiveness, relevance, creativity/originality, supporting evidence, engagement). |
| **Chat** | Run two-way dialogue (*"leave open for follow-ups," "do not output internal monologue"*), one-question-at-a-time mock interviews, or **chatbot-to-chatbot collaboration** (Writer + Editor with human oversight). |
| **Take Actions** | Call tools (web search, Google Assistant/Siri/Alexa), generate reusable Python code for math and large-scale table processing, and create images via separate **diffusion models**. |

> **💡 Self-Check:** Why is it more reliable to ask an LLM to *write code* for a math or large table-processing task instead of asking it to compute the answer directly?

---

## 📊 Module 7: Data Science, Data Analytics & Career Skills
* **Data Science (7 Stages):**
  1. Identify the problem
  2. Data mining
  3. Data cleaning
  4. Data exploration
  5. Data engineering
  6. Predictive modeling
  7. Data visualization
  *(Focuses on building, training, deploying, and managing ML models using Python and open-source tools.)*
* **Data Analytics (4 Types):**
  * **Descriptive:** What happened? *(e.g., last month's sales dropped 10%)*
  * **Diagnostic:** Why did it happen? *(e.g., a checkout bug caused mobile cart abandonment)*
  * **Predictive:** What is likely to happen next? *(e.g., forecasting Q4 demand)*
  * **Prescriptive:** What should we do about it? *(e.g., offering a targeted discount to retain at-risk users)*
* **Skill Stacking:** Building a distinctive career edge by becoming strong across two or more complementary skill sets rather than focusing solely on one.
  * *Example:* Combining **teaching/education** + **Python/AI prompting** to become an AI curriculum designer.

---

## ⚖️ Module 8: AI Ethics, Governance & Deployment
* **Right-Sizing AI:** Generative AI is only one small part of the broader AI ecosystem.
* **Data Quality & Bias:** Bias arises from flawed data and algorithms, affecting fairness and predictions. Diverse teams and ethical data collection are critical to reducing bias.
  * *Example:* A hiring model trained solely on historical resumes from one demographic may unfairly penalize qualified applicants from underrepresented groups.
* **Safety & Regulation:** Autonomous decision-making introduces ethical dilemmas; global regulatory frameworks are emerging (e.g., New York enacting early AI safety legislation to protect users from harmful bot interactions).
* **Deployment:** Trained models require hosting via cloud platforms or APIs to serve internal and external users.

---

## 🔗 References
* **[TOTS Prompt & Chatbot Problem-Solving Model](https://github.com/devservice-ora/AI/blob/main/tots_prompt_chatbot_problem_solving_model.md)**
* **Cisco Networking Academy – Main Portal:** https://www.netacad.com/
* **Introduction to Modern AI:** Core concepts covering AI foundations, computer vision, machine translation, and chatbot prompting (https://www.netacad.com/courses/introduction-to-modern-ai)
* **Introduction to Data Science:** Data science lifecycle, analytics types, and AI/ML career pathways (https://www.netacad.com/courses/introduction-to-data-science)
* **Data Analytics Essentials:** Hands-on introduction to data collection, cleaning, analysis, and visualization (https://www.netacad.com/courses/data-analytics-essentials)
* **Python Essentials 1 & 2:** Programming foundations for building, testing, and managing ML and data science workflows (https://www.netacad.com/courses/python-essentials-1)
* **Course Catalog:** Browse updated AI, machine learning, and data science courses (https://www.netacad.com/catalogs/learn)
* **IBM SkillsBuild – Artificial Intelligence Courses:** Targeted modules on AI literacy, AI agents, prompt engineering, IBM Granite models, and ethical considerations including the IBM AI Risk Atlas (https://skillsbuild.org/learning-catalog/university-catalog?topic=ai)
