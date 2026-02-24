# Prompt-Patterns

This project is part of the **Prompt Piscine** series. It focuses on creating reusable, structured prompt templates (summarization, extraction, and transformation) to ensure consistent and high-quality AI outputs across different use cases.

## 📁 Project Structure

```text
prompt-patterns/  
├── exercise_0/
│   └── hello.py       # Environment verification
├── exercise_1/  
│   └── summarization.md      # Reusable summarization patterns
├── exercise_2/  
│   └── extraction.md         # Data extraction JSON templates
├── exercise_3/  
│   └── transformation.md     # Instructional vs. Comparative patterns
├── .gitignore                # Files to ignore (venv, __pycache__, etc.)
└── README.md                 # Project documentation
```

## ⚙️ Installation
1. Ensure Python 3.9+ is installed.

2. Clone the repository and navigate into the directory:
```bash
cd debug-control
```

3. Create and activate a virtual environment:
```bash
python -m venv venv
# macOS/Linux:
source venv/bin/activate
# Windows:
.\venv\Scripts\activate
```

4. Verify the environment:
```bash
python exercise_0/hello.py
```

## 🛠️ Exercises Overview
### Exercise 1: Summarization Pattern  
In this exercise, I moved away from vague "Summarize this" prompts. I developed a reusable 3-bullet point pattern that focuses on core arguments while filtering out fluff, tested across both news and technical content.

### Exercise 2: Data Extraction Template  
I created a structured JSON parser prompt. By defining specific keys (Name, Age, Location, Occupation) and a strict output format, I demonstrated how to turn unstructured biographies into machine-readable data.

### Exercise 3: Prompt Transformation  
This section focuses on the Instructional and Comparative patterns. I transformed a broad topic (Climate Change) into specific tasks—one for a high-school audience and another comparing regional impacts—significantly improving clarity and utility.

## 📝 Key Insights
- **Templates drive consistency:** Reusable patterns reduce the "trial and error" phase of prompting.

- **Structure is king:** Defining the format (JSON, bullets) up-front makes AI outputs much easier to integrate into real-world projects.

- **Specificity removes noise:** Patterns like "Instructional" help the model adopt the right persona and tone immediately.

