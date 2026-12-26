# Ollama-Parameter-Check
# Ollama-Parameter-Check

A web-based benchmarking tool designed to evaluate how different Ollama models respond to changes in sampling parameters, including **Temperature, Top-K, and Top-P**.

The project compares model outputs across multiple configurations to analyze response determinism, accuracy against expected results, formatting consistency, and response time.

## 🎯 Project Objectives

- Evaluate the impact of Temperature, Top-K, and Top-P on LLM outputs.
- Compare the performance of different locally running Ollama models.
- Measure output determinism across repeated runs.
- Identify incorrect or unexpected responses using predefined test cases.
- Evaluate structured output, including JSON and bullet-point formatting.
- Compare response generation times across different configurations.

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | User interface and responsive styling |
| JavaScript | Benchmark execution and result analysis |
| Ollama API | Running local language models |
| jsPDF | Exporting benchmark reports |
| jsPDF-AutoTable | Generating PDF tables |

**Models for evaluation:**
- Llama 3.2
- Qwen 2.5

Additional Ollama-compatible models can also be selected if installed locally.

## ⚙️ Parameters Under Evaluation

| Parameter | Description |
|---|---|
| Temperature | Controls randomness in generated responses. |
| Top-K | Limits token selection to the K most likely tokens. |
| Top-P | Selects tokens based on cumulative probability. |

The application allows users to configure multiple values and compare their effects on model responses.

## 📊 Evaluation Metrics

The benchmark evaluates the following metrics:

1. **Determinism:** Measures how consistently a model produces the same response across repeated runs.
2. **Reference Mismatch:** Measures differences between generated responses and predefined expected results. This is used as a proxy for incorrect answers, not a verified hallucination rate.
3. **JSON Validity:** Checks whether generated responses contain valid JSON with the expected fields and values.
4. **Formatting Accuracy:** Evaluates whether responses follow the required output format.
5. **Response Time:** Measures the time required to generate each response.

## 🧪 Test Cases

The application includes predefined test cases:

- Fact-based question: Checks whether the model identifies the correct capital of Australia.
- Unanswerable question: Evaluates whether the model acknowledges unknown information.
- JSON generation: Checks structured output and expected values.
- Formatting test: Evaluates whether the model follows a specified bullet-point format.

Users can also add their own prompts and expected results.

## 🚀 Installation & Usage

### 1. Install Ollama

Download and install Ollama:

https://ollama.com/download

### 2. Download Models

Open your terminal and run:

```bash
ollama pull llama3.2
ollama pull qwen2.5
```

### 3. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Ollama-Parameter-Check.git
```

### 4. Open the Project

Navigate to the project directory:

```bash
cd Ollama-Parameter-Check
```

### 5. Run the Application

Serve the HTML page locally rather than opening it directly as a file.

For example, using Python:

```bash
python -m http.server 8000
```

Open your browser:

```text
http://localhost:8000
```

Make sure Ollama is running and configure its CORS settings to allow the local web application's origin.

## 📈 Expected Results

The expected outcome is to identify how sampling parameters influence the behavior of different language models.

- Lower temperature values are expected to produce more consistent responses.
- Higher temperature values may increase output variation.
- Lower Top-K values may restrict response diversity.
- Changes in Top-P may affect the selection of alternative tokens.
- Repeated runs will help identify differences in determinism.
- Different models may demonstrate different levels of accuracy, formatting consistency, and response speed.

Actual results may vary depending on the model architecture, hardware, and parameter combinations.

## 📁 Project Structure

```text
Ollama-Parameter-Check/
│
├── index.html
└── README.md
```

## ⚠️ Important Notes

- Ollama must be installed and running locally.
- This project uses the Ollama local API.
- GitHub Pages can host the frontend, but cannot run Ollama models.
- When using GitHub Pages, browser access to localhost requires appropriate Ollama CORS configuration.
- Benchmark results depend on local hardware and installed models.

## 👨‍💻 Author

**Fakhar Karamat**

MS Artificial Intelligence  
University of Engineering and Technology (UET), Lahore

---

*Developed as an academic project to study the impact of sampling parameters on Large Language Model performance.*
