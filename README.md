Readme Generateed by Claude
# LLM Non-Determinism Demo - Setup Instructions

This package contains a comprehensive report and interactive Python demo showcasing how Large Language Models exhibit non-deterministic behavior.

## Contents

1. **LLM_Non-Determinism_Report.docx** - Professional report explaining non-determinism in LLMs
2. **llm_nondeterminism_demo.py** - Interactive Python demonstration
3. **README.md** - This file

## Requirements

### For the Demo Script

You'll need:
- Python 3.8 or higher
- An Anthropic API key (sign up at https://console.anthropic.com/)
- The Anthropic Python library

## Installation

### Step 1: Install Python Dependencies

```bash
pip install anthropic
```

### Step 2: Set Up API Key

You have two options for providing your API key:

**Option A: Environment Variable (Recommended)**
```bash
export ANTHROPIC_API_KEY='your-api-key-here'
```

**Option B: Modify the Script**

Edit `llm_nondeterminism_demo.py` and add your API key:

```python
def __init__(self):
    self.client = anthropic.Anthropic(api_key="your-api-key-here")
    self.model = "claude-sonnet-4-20250514"
```

## Running the Demo

### Basic Usage

```bash
python llm_nondeterminism_demo.py
```

### What the Demo Does

The demo allows you to:

1. **Choose from preset prompts** or enter your own
2. **Compare outputs** at three temperature levels:
   - Low (0.0) - Maximum determinism
   - Medium (1.0) - Balanced outputs
   - High (2.0) - Maximum creativity
3. **Analyze diversity metrics** showing how temperature affects variation
4. **See real-time examples** of how the same prompt produces different outputs

### Demo Prompts

The demo includes several preset prompts designed to showcase different use cases:

1. **Creative Story Opening** - Shows how high temperature helps with creative tasks
2. **Math Problem** - Demonstrates that low temperature is better for factual tasks
3. **Code Generation** - Shows the need for consistency in structured output
4. **Brainstorming** - Highlights benefits of high temperature for ideation
5. **Custom Prompt** - Test your own prompts

## Understanding the Parameters

### Temperature (0.0 - 2.0)

- **0.0**: Most deterministic, always picks highest probability tokens
- **0.3-0.5**: Good for factual tasks, code, structured data
- **0.7-1.0**: Balanced, good for general use
- **1.5-2.0**: Very creative, good for brainstorming, storytelling

### Top-p (Nucleus Sampling)

While not adjustable in this demo, top-p (typically 0.9-0.95) works with temperature to control diversity by considering only the top probability mass of tokens.

## Example Output

```
Temperature: 0.0
==================================================
  Sample 1:
  ----------------------------------------------------------------
  The old mansion stood silent on the hill, its windows dark...

  Sample 2:
  ----------------------------------------------------------------
  The old mansion stood silent on the hill, its windows dark...
  (Very similar outputs)

Temperature: 2.0
==================================================
  Sample 1:
  ----------------------------------------------------------------
  Thunder crackled as Detective Morgan stepped into the abandoned...

  Sample 2:
  ----------------------------------------------------------------
  The letter arrived on Tuesday, unmarked and ominous...
  (Very different outputs)
```

## Customization

You can modify the demo to:

1. **Add more temperature values**: Edit the `temperatures` list in `run_interactive_demo()`
2. **Change the number of samples**: Modify `num_samples` parameter
3. **Adjust max tokens**: Change `max_tokens` in `generate_response()`
4. **Use different models**: Update the `model` variable

Example:
```python
temperatures = [0.0, 0.5, 1.0, 1.5, 2.0]  # More granular comparison
results = self.compare_temperatures(prompt, temperatures, num_samples=5)
```

## Troubleshooting

### "API key not found"
- Make sure you've set the `ANTHROPIC_API_KEY` environment variable
- Or hardcode it in the script (not recommended for production)

### "Rate limit exceeded"
- The demo includes a 0.5-second delay between requests
- You can increase this by modifying the `time.sleep()` value

### Import errors
- Ensure you've installed the anthropic library: `pip install anthropic`

## Advanced Usage

### Programmatic API

You can also use the demo class in your own scripts:

```python
from llm_nondeterminism_demo import LLMNonDeterminismDemo

demo = LLMNonDeterminismDemo()

# Generate single response
response = demo.generate_response("Your prompt here", temperature=0.7)

# Compare multiple temperatures
results = demo.compare_temperatures(
    prompt="Your prompt",
    temperatures=[0.0, 0.5, 1.0],
    num_samples=5
)

# Analyze diversity
metrics = demo.analyze_diversity(results[0.0])
print(metrics)
```

## Educational Use

This demo is perfect for:
- Understanding LLM behavior
- Teaching about AI/ML concepts
- Demonstrating parameter tuning
- A/B testing prompts and settings
- Research on output variability

## Resources

- Anthropic API Documentation: https://docs.anthropic.com/
- Claude Model Overview: https://www.anthropic.com/claude
- Temperature Parameter Guide: https://docs.anthropic.com/claude/docs/model-parameters

## License

This demo is provided as-is for educational purposes.

## Support

For issues with:
- The demo script: Review the code and error messages
- Anthropic API: Check https://docs.anthropic.com/
- General LLM questions: Refer to the included report

---

**Happy Experimenting!** 🚀
