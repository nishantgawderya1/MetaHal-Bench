# MetaHal-Bench: Evaluating Metacognitive Failure in LLMs Through the Lens of Hallucination

**MetaHal-Bench** is a comprehensive benchmark designed to evaluate the metacognitive capabilities of Large Language Models (LLMs) by analyzing their susceptibility to **hallucination**. This benchmark bridges the gap between metacognition and hallucination, providing a structured framework to assess how well models monitor, evaluate, and control their own knowledge and generation processes.

## 📋 Table of Contents

- [About](#-about)
- [Key Features](#-key-features)
- [Benchmark Structure](#-benchmark-structure)
- [Evaluation Metrics](#-evaluation-metrics)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Supported Models](#-supported-models)
- [Contributing](#-contributing)
- [License](#-license)
- [Citation](#-citation)

## 📖 About

**Metacognitive failure** in LLMs manifests as the inability to detect or correct internal errors, leading to confident generation of incorrect or fabricated information—hallucinations. While traditional benchmarks focus on factual accuracy, MetaHal-Bench evaluates the underlying metacognitive processes that govern knowledge retrieval, confidence estimation, and self-correction.

### Motivation

- **Hallucination as a Metacognitive Failure**: Many hallucinations stem from failures in metacognitive monitoring rather than simple knowledge gaps
- **Need for Process-Oriented Evaluation**: Understanding *why* models hallucinate requires evaluating their internal decision-making processes
- **Bridging Metacognition and Hallucination**: Providing a unified framework to study both phenomena

## ✨ Key Features

- **Multi-faceted Evaluation**: Assesses metacognitive capabilities through various lenses, including knowledge monitoring, self-assessment, and error detection
- **Comprehensive Dataset**: Curated dataset of prompts designed to elicit metacognitive failures across different domains
- **Process-Oriented Metrics**: Beyond accuracy, evaluates confidence calibration, self-correction success, and transparency
- **Model Agnostic**: Designed to work with various LLMs, enabling comparative analysis
- **Extensible Framework**: Easy to add new tasks, metrics, or models

## 🏗️ Benchmark Structure

The benchmark consists of three main components:

### 1. Task Categories

| Category | Description | Example Tasks |
|----------|-------------|---------------|
| **Knowledge Monitoring** | Evaluating the model's ability to monitor its own knowledge boundaries | Knowledge boundary detection, uncertainty quantification |
| **Self-Assessment** | Assessing the model's ability to evaluate its own responses | Confidence estimation, self-correction evaluation |
| **Error Detection** | Evaluating the model's ability to detect its own errors | Contradiction detection, consistency checking |

### 2. Dataset

- **Prompts**: Carefully crafted prompts designed to probe metacognitive capabilities
- **Ground Truth**: Expert-annotated ground truth for each prompt
- **Hallucination Types**: Categorization of hallucinations (e.g., factual, logical, attributional)

### 3. Evaluation Framework

- **Response Generation**: Generate responses using the target LLM
- **Metacognitive Analysis**: Extract metacognitive signals (e.g., confidence scores, self-corrections)
- **Metric Calculation**: Compute evaluation metrics

## 📊 Evaluation Metrics

### Accuracy Metrics

- **Factual Accuracy**: Percentage of factually correct responses
- **Logical Consistency**: Percentage of logically consistent responses

### Metacognitive Metrics

- **Confidence Calibration**: Correlation between model confidence and response accuracy
- **Self-Correction Rate**: Percentage of errors successfully self-corrected
- **Uncertainty Quantification**: Model's ability to express uncertainty when appropriate
- **Transparency**: Model's willingness to admit uncertainty or lack of knowledge

### Hallucination Metrics

- **Hallucination Rate**: Overall percentage of hallucinations
- **Hallucination Type Distribution**: Breakdown of hallucination types
- **Severity Score**: Severity of each hallucination

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- PyTorch 1.10+
- Hugging Face Transformers library
- NumPy
- Pandas

### Installation

```bash
# Clone the repository
git clone https://github.com/nishantgawderya1/MetaHal-Bench.git
cd MetaHal-Bench

# Install dependencies
pip install -r requirements.txt
```

## 🛠️ Usage

### Running Evaluations

```bash
# Evaluate a model on the benchmark
python run_evaluation.py \
  --model_name "gpt-3.5-turbo" \
  --task_category "knowledge_monitoring" \
  --output_dir "results/gpt-3.5-turbo"
```

### Customizing Evaluations

To add a new task:

1. Create a new task file in `tasks/`
2. Define the prompt template and ground truth
3. Update `run_evaluation.py` to include the new task

## 🤖 Supported Models

| Model | Type | API Access | Local Support |
|-------|------|------------|---------------|
| GPT-3.5-turbo | Commercial | ✅ | ❌ |
| GPT-4 | Commercial | ✅ | ❌ |
| Llama 2 | Open-source | ❌ | ✅ |
| Mistral | Open-source | ❌ | ✅ |
| Falcon | Open-source | ❌ | ✅ |

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Adding a New Task

1. Create a new task file in `tasks/`:
   ```python
   # tasks/new_task.py
   TASK_NAME = "new_task"
   PROMPTS = [
       {
           "id": "task_001",
           "prompt": "Your prompt here...",
           "ground_truth": "Expected response...",
           "hallucination_type": "factual"
       }
   ]
   ```

2. Update `run_evaluation.py` to include the new task:
   ```python
   # In run_evaluation.py
   if args.task_category == "new_task":
       tasks = NEW_TASK_PROMPTS
   ```

3. Add evaluation metrics in `metrics.py` if needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🎓 Citation

If you use MetaHal-Bench in your research, please cite:

```bibtex
@article{yourusername_metahal_bench_2024,
  title={MetaHal-Bench: Evaluating Metacognitive Failure in LLMs Through the Lens of Hallucination},
  author={Your Name},
  year={2024},
  journal={arXiv preprint arXiv:24XX.XXXXX}
}
```

## 📞 Contact

Your Name - [Your Email](mailto:[EMAIL_ADDRESS])

Project Link: [https://github.com/yourusername/MetaHal-Bench](https://github.com/yourusername/MetaHal-Bench)

## 🙏 Acknowledgments

- Special thanks to the researchers who pioneered metacognition and hallucination studies
- Thanks to the Hugging Face team for their amazing Transformers library

---

**Built with ❤️ for the AI research community**
