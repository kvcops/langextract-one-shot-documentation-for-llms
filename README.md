# LangExtract: Complete Framework Documentation for LLMs and Agents

## Framework Overview

**LangExtract** is an open-source Python library (by Google) that extracts structured information from unstructured text using Large Language Models (LLMs). It provides precise source grounding, mapping every extraction to exact character positions in the original text.

**Version:** Latest stable release (v1.0.4+)  
**License:** Apache 2.0  
**Repository:** https://github.com/google/langextract  
**PyPI:** https://pypi.org/project/langextract/  
**Python Requirements:** 3.10+

---

## Core Capabilities

### 1. Precise Source Grounding
- Maps every extracted entity to exact character offsets (char_interval) in source text
- Enables visual highlighting and traceability
- Verifiable extractions with position tracking

### 2. Reliable Structured Outputs
- Enforces consistent output schema based on few-shot examples
- Leverages Controlled Generation in Gemini models
- Reduces malformed outputs through schema constraints

### 3. Long Document Optimization
- Overcomes "needle-in-a-haystack" challenges in large documents
- Uses intelligent text chunking with delimiter preservation
- Parallel processing for speed
- Multiple extraction passes for higher recall

### 4. Interactive Visualization
- Generates self-contained HTML files
- Supports exploration of thousands of annotations
- Color-coded entity highlighting
- Clickable interface for reviewing extractions in context

### 5. Flexible LLM Support
- **Cloud Models:** Google Gemini family, OpenAI GPT models
- **Local Models:** Ollama integration (gemma2, llama3.2, mistral, etc.)
- **Enterprise:** Vertex AI with service account authentication
- Extensible provider system for custom models

### 6. Domain Adaptability
- Define extraction tasks for any domain using few-shot examples
- No model fine-tuning required
- Supports medical, legal, financial, academic, and custom domains

### 7. LLM World Knowledge Utilization
- Can extract explicit information (from text) or inferred information (from model knowledge)
- Controlled through prompt wording and example attributes
- Accuracy depends on LLM capabilities and prompt precision

---

## Installation

### Basic Installation
```bash
pip install langextract
```

### With Optional Dependencies
```bash
# For OpenAI integration
pip install langextract[openai]

# Development tools
pip install -e ".[dev]"

# Testing tools
pip install -e ".[test]"
```

### From Source
```bash
git clone https://github.com/google/langextract.git
cd langextract
pip install -e .
```

### Docker
```bash
docker build -t langextract .
docker run --rm -e LANGEXTRACT_API_KEY="your-api-key" langextract python your_script.py
```

### Virtual Environment (Recommended)
```bash
python -m venv langextract_env
source langextract_env/bin/activate  # Windows: langextract_env\Scripts\activate
pip install langextract
```

---

## API Key Configuration

### Supported API Key Sources
1. **Google Gemini:** https://aistudio.google.com/app/apikey
2. **OpenAI:** https://platform.openai.com/api-keys
3. **Vertex AI:** Service account authentication

### Configuration Methods

#### Option 1: Environment Variable
```bash
export LANGEXTRACT_API_KEY="your-api-key-here"
```

#### Option 2: .env File (Recommended)
```bash
# Create .env file
cat >> .env << 'EOF'
LANGEXTRACT_API_KEY=your-api-key-here
EOF

# Secure it
echo '.env' >> .gitignore
```

#### Option 3: Direct Parameter (Development Only)
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    api_key="your-api-key-here"  # Not recommended for production
)
```

#### Option 4: Vertex AI (Enterprise)
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    language_model_params={
        "vertexai": True,
        "project": "your-project-id",
        "location": "global"
    }
)
```

### Resolution Order
1. Direct `api_key` parameter
2. `LANGEXTRACT_API_KEY` environment variable
3. `.env` file (via python-dotenv)

**Note:** Local Ollama models do not require API keys.

---

## Core API: `lx.extract()`

### Function Signature
```python
import langextract as lx

result = lx.extract(
    text_or_documents,           # Required
    prompt_description,          # Required
    examples,                    # Required
    model_id,                    # Required
    api_key=None,               # Optional
    extraction_passes=1,        # Optional
    max_workers=1,              # Optional
    max_char_buffer=8000,       # Optional
    fence_output=False,         # Optional
    use_schema_constraints=True,# Optional
    language_model_params={}    # Optional
)
```

### Parameters

#### Required Parameters

**`text_or_documents`** (str | list[str] | URL)
- Input text to process
- Accepts:
  - Single string
  - List of strings (for batch processing)
  - URL string (e.g., Project Gutenberg)
  - File paths resolved by `io.load_documents_or_string()`
- Example: `"Patient takes Aspirin 100mg daily"`
- Example: `"https://www.gutenberg.org/files/1513/1513-0.txt"`

**`prompt_description`** (str)
- Clear instructions for extraction task
- Should specify:
  - What to extract
  - How to handle edge cases
  - Extraction order preferences
  - Attribution requirements
- Example:
```python
prompt = """Extract characters, emotions, and relationships in order of appearance.
Use exact text for extractions. Do not paraphrase or overlap entities.
Provide meaningful attributes for each entity to add context."""
```

**`examples`** (list[lx.data.ExampleData])
- Few-shot examples that guide model behavior
- Each example must contain:
  - `text`: Example input text
  - `extractions`: List of expected extractions
- Critical: Examples drive model behavior; provide high-quality examples
- Format:
```python
examples = [
    lx.data.ExampleData(
        text="Example input text here",
        extractions=[
            lx.data.Extraction(
                extraction_class="entity_type",
                extraction_text="exact text from input",
                attributes={"key": "value"}  # Optional
            )
        ]
    )
]
```

**`model_id`** (str)
- Identifier for the LLM to use
- Supported models:
  - **Gemini (Recommended):** `"gemini-2.5-flash"`, `"gemini-2.5-pro"`, `"gemini-2.0-flash-exp"`
  - **OpenAI:** `"gpt-4o"`, `"gpt-4o-mini"`
  - **Ollama:** `"gemma2:2b"`, `"llama3.2"`, `"mistral"`
- Model selection triggers automatic provider resolution

#### Optional Parameters

**`api_key`** (str | None)
- API key for cloud models
- Default: None (uses environment variable)
- Not required for local Ollama models

**`extraction_passes`** (int)
- Number of sequential extraction passes
- Higher values improve recall for complex documents
- Default: 1
- Recommended: 3 for large documents
- Example: `extraction_passes=3`

**`max_workers`** (int)
- Number of parallel workers for chunk processing
- Higher values increase speed for large documents
- Default: 1
- Recommended: 10-20 for large documents
- Example: `max_workers=20`

**`max_char_buffer`** (int)
- Maximum characters per chunk
- Smaller values improve accuracy but increase API calls
- Default: 8000
- Recommended: 1000 for high precision tasks
- Example: `max_char_buffer=1000`

**`fence_output`** (bool)
- Whether to expect fenced code blocks in output
- Required: `True` for OpenAI models
- Default: `False`
- Example: `fence_output=True`

**`use_schema_constraints`** (bool)
- Whether to use schema-enforced generation
- Supported: Gemini models only
- Required: `False` for OpenAI and Ollama
- Default: `True`
- Reduces malformed outputs when enabled
- Example: `use_schema_constraints=False`

**`language_model_params`** (dict)
- Provider-specific configuration
- For Vertex AI:
```python
language_model_params={
    "vertexai": True,
    "project": "your-project-id",
    "location": "global"
}
```
- For Vertex AI Batch API (cost optimization):
```python
language_model_params={
    "vertexai": True,
    "batch": {"enabled": True}
}
```

### Return Value

Returns an `AnnotatedDocument` object with:

**`result.extractions`** (list[Extraction])
- List of all extracted entities
- Each extraction contains:
  - `extraction_class`: Entity type/category
  - `extraction_text`: Exact text from source
  - `char_interval`: (start, end) character positions
  - `attributes`: Optional dictionary of metadata

**`result.text`** (str)
- Original input text

**`result.document_id`** (str)
- Unique identifier for the document

### Example Usage
```python
import langextract as lx
import textwrap

prompt = textwrap.dedent("""\
    Extract medication names, dosages, and routes.
    Use exact text for extractions.""")

examples = [
    lx.data.ExampleData(
        text="Patient was given 250 mg IV Cefazolin",
        extractions=[
            lx.data.Extraction(extraction_class="dosage", extraction_text="250 mg"),
            lx.data.Extraction(extraction_class="route", extraction_text="IV"),
            lx.data.Extraction(extraction_class="medication", extraction_text="Cefazolin")
        ]
    )
]

input_text = "Administered 500 mg oral Amoxicillin to patient"

result = lx.extract(
    text_or_documents=input_text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash"
)

# Access extractions
for entity in result.extractions:
    print(f"{entity.extraction_class}: {entity.extraction_text}")
    if entity.char_interval:
        start, end = entity.char_interval
        print(f"  Position: {start}-{end}")
```

---

## Data Structures

### ExampleData
Defines few-shot examples for the model.

```python
class ExampleData:
    text: str                      # Example input text
    extractions: list[Extraction]  # Expected extractions
```

**Best Practices:**
- Extraction text should be verbatim from input text (no paraphrasing)
- List extractions in order of appearance
- LangExtract raises "Prompt alignment" warnings if examples violate these patterns
- Resolve warnings for optimal results

### Extraction
Defines a single entity extraction.

```python
class Extraction:
    extraction_class: str          # Entity type/category
    extraction_text: str           # Exact text from source
    attributes: dict = {}          # Optional metadata
    char_interval: tuple = None    # (start, end) positions (set by system)
```

**Fields:**
- `extraction_class`: Category (e.g., "medication", "person", "emotion")
- `extraction_text`: Exact span from input (verbatim, no paraphrasing)
- `attributes`: Additional context (e.g., `{"dosage": "100mg", "frequency": "daily"}`)
- `char_interval`: Character positions (automatically set by LangExtract)

**Relationship Extraction via Attributes:**
Use shared attribute values to link related entities.

```python
# Example: Linking medication details
extractions=[
    lx.data.Extraction(
        extraction_class="medication",
        extraction_text="Aspirin",
        attributes={"medication_group": "Aspirin"}
    ),
    lx.data.Extraction(
        extraction_class="dosage",
        extraction_text="100mg",
        attributes={"medication_group": "Aspirin"}
    ),
    lx.data.Extraction(
        extraction_class="frequency",
        extraction_text="daily",
        attributes={"medication_group": "Aspirin"}
    )
]
```

### AnnotatedDocument
Result object returned by `lx.extract()`.

```python
class AnnotatedDocument:
    text: str                      # Original input text
    extractions: list[Extraction]  # Extracted entities
    document_id: str               # Unique identifier
    metadata: dict                 # Extraction metadata
```

**Usage:**
```python
result = lx.extract(...)

# Access extractions
for extraction in result.extractions:
    print(extraction.extraction_class, extraction.extraction_text)

# Access original text
original = result.text

# Check metadata
print(result.metadata)
```

---

## Model Providers

### Gemini Models (Recommended)

**Default Model:** `gemini-2.5-flash`

**Available Models:**
- `gemini-2.5-flash` - Fast, cost-effective, balanced quality
- `gemini-2.5-pro` - Complex reasoning, higher quality
- `gemini-2.0-flash-exp` - Experimental features

**Configuration:**
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    api_key=os.environ.get('LANGEXTRACT_API_KEY')
)
```

**Features:**
- Native schema constraint support (`use_schema_constraints=True`)
- Controlled generation for structured outputs
- Multi-modal support (text, images, PDFs)

**Tier 2 Quota:**
For production or large-scale use, Tier 2 quota recommended:
- Higher throughput
- Reduced rate limits
- See: https://ai.google.dev/gemini-api/docs/rate-limits#tier-2

**Model Lifecycle:**
Gemini models have defined retirement dates. Check official documentation:
https://cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions

### OpenAI Models

**Requires:** `pip install langextract[openai]`

**Available Models:**
- `gpt-4o`
- `gpt-4o-mini`

**Configuration:**
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gpt-4o",
    api_key=os.environ.get('OPENAI_API_KEY'),
    fence_output=True,              # Required for OpenAI
    use_schema_constraints=False    # Required for OpenAI
)
```

**Requirements:**
- Must set `fence_output=True`
- Must set `use_schema_constraints=False`
- Schema constraints not yet implemented for OpenAI

**Custom Base URL:**
For OpenAI-compatible endpoints:
```python
from langextract.inference import OpenAILanguageModel

model = OpenAILanguageModel(
    model_id="gpt-4o",
    api_key=api_key,
    base_url="https://custom-endpoint.com"
)
```

### Ollama (Local Models)

**Supported Models:**
- `gemma2:2b` (recommended for getting started)
- `llama3.2`
- `mistral`
- Any Ollama-compatible model

**Setup:**
```bash
# Install Ollama from https://ollama.com
ollama pull gemma2:2b
ollama serve
```

**Configuration:**
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemma2:2b",
    model_url="http://localhost:11434",
    fence_output=False,
    use_schema_constraints=False
)
```

**Features:**
- No API key required
- Offline operation
- Privacy-preserving (local inference)
- Lower cost (no API charges)

**Docker Setup:**
See `examples/ollama/` directory for:
- Dockerfile configuration
- Automatic model pulling
- Health checks
- Docker Compose setup

### Vertex AI (Enterprise)

**Configuration:**
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    language_model_params={
        "vertexai": True,
        "project": "your-gcp-project-id",
        "location": "global"
    }
)
```

**Batch Processing (Cost Optimization):**
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    language_model_params={
        "vertexai": True,
        "batch": {"enabled": True}
    }
)
```

**Authentication:**
- Uses service account credentials
- Requires Google Cloud SDK configuration
- See: https://cloud.google.com/vertex-ai/docs/authentication

---

## Custom Model Providers

LangExtract supports custom LLM providers via a plugin system.

### Provider System Features
- Add new model support without modifying core code
- Distribute providers as separate Python packages
- Keep custom dependencies isolated
- Priority-based provider resolution

### Creating a Provider

**Step 1: Register Provider**
```python
from langextract.providers import registry

@registry.register(
    provider_name="my_provider",
    model_patterns=["custom-.*"],
    priority=100
)
class MyCustomProvider:
    def __init__(self, model_id: str, **kwargs):
        self.model_id = model_id
    
    def infer(self, prompt: str, **kwargs):
        # Implementation
        pass
```

**Step 2: Provide Schema (Optional)**
```python
def get_schema_class(self):
    return MyCustomSchema
```

**Step 3: Publish Entry Point**
In `pyproject.toml`:
```toml
[project.entry-points."langextract.providers"]
my_provider = "my_package.provider:MyCustomProvider"
```

**Documentation:** See `langextract/providers/README.md` for detailed guide.

---

## Output Management

### Saving Results to JSONL

JSONL (JSON Lines) format: one JSON object per line, ideal for language model data.

```python
# Save single result
lx.io.save_annotated_documents(
    [result],
    output_name="extraction_results.jsonl",
    output_dir="."
)

# Save multiple results
lx.io.save_annotated_documents(
    results_list,
    output_name="batch_results.jsonl",
    output_dir="./output"
)
```

**JSONL Benefits:**
- Human-readable
- Easy to parse and share
- Portable format
- Line-by-line processing for large files
- Standard format for LLM data

### Generating Visualizations

Create interactive HTML visualizations from JSONL files.

```python
# Generate visualization
html_content = lx.visualize("extraction_results.jsonl")

# Save to file
with open("visualization.html", "w") as f:
    if hasattr(html_content, 'data'):
        f.write(html_content.data)  # Jupyter/Colab
    else:
        f.write(html_content)        # Standard Python
```

**Visualization Features:**
- Self-contained HTML (no external dependencies)
- Interactive entity highlighting
- Color-coded by extraction class
- Clickable entities to view details
- Supports thousands of annotations
- Filtering and search capabilities

### Accessing Extraction Data

```python
# Iterate through extractions
for entity in result.extractions:
    print(f"Class: {entity.extraction_class}")
    print(f"Text: {entity.extraction_text}")
    
    # Check position
    if entity.char_interval:
        start, end = entity.char_interval
        print(f"Position: {start}-{end}")
        
    # Access attributes
    if entity.attributes:
        for key, value in entity.attributes.items():
            print(f"  {key}: {value}")

# Filter by class
medications = [e for e in result.extractions if e.extraction_class == "medication"]

# Create DataFrame
import pandas as pd
data = []
for e in result.extractions:
    data.append({
        'class': e.extraction_class,
        'text': e.extraction_text,
        'start': e.char_interval[0] if e.char_interval else None,
        'end': e.char_interval[1] if e.char_interval else None,
        **e.attributes
    })
df = pd.DataFrame(data)
```

---

## Advanced Usage Patterns

### Large Document Processing

For documents over 10,000 characters, optimize with:

```python
result = lx.extract(
    text_or_documents="https://www.gutenberg.org/files/1513/1513-0.txt",
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    extraction_passes=3,      # Multiple passes for higher recall
    max_workers=20,           # Parallel processing
    max_char_buffer=1000      # Smaller chunks for accuracy
)
```

**Processing Strategy:**
1. Document chunked based on `max_char_buffer`
2. Respects text delimiters (paragraph breaks, newlines)
3. Processes chunks in parallel with `max_workers`
4. Runs `extraction_passes` sequential passes
5. Deduplicates and merges results

**Example Performance (Romeo & Juliet, 147,843 chars):**
- Processes full novel from URL
- Extracts hundreds of entities
- Maintains high accuracy
- Generates interactive visualization

### Relationship Extraction

Use attributes to create entity relationships.

```python
prompt = """Extract medications with their dosages and frequencies.
Link related information using medication_group attribute."""

examples = [
    lx.data.ExampleData(
        text="Patient takes Aspirin 100mg daily and Simvastatin 20mg at bedtime.",
        extractions=[
            # First medication group
            lx.data.Extraction(
                extraction_class="medication",
                extraction_text="Aspirin",
                attributes={"medication_group": "Aspirin"}
            ),
            lx.data.Extraction(
                extraction_class="dosage",
                extraction_text="100mg",
                attributes={"medication_group": "Aspirin"}
            ),
            lx.data.Extraction(
                extraction_class="frequency",
                extraction_text="daily",
                attributes={"medication_group": "Aspirin"}
            ),
            # Second medication group
            lx.data.Extraction(
                extraction_class="medication",
                extraction_text="Simvastatin",
                attributes={"medication_group": "Simvastatin"}
            ),
            lx.data.Extraction(
                extraction_class="dosage",
                extraction_text="20mg",
                attributes={"medication_group": "Simvastatin"}
            ),
            lx.data.Extraction(
                extraction_class="frequency",
                extraction_text="at bedtime",
                attributes={"medication_group": "Simvastatin"}
            )
        ]
    )
]
```

**Benefits:**
- Logically groups related entities
- Eliminates need for post-processing
- Preserves position tracking
- Visualizations show relationships clearly

### Batch Processing

Process multiple documents efficiently.

```python
documents = [
    "First document text...",
    "Second document text...",
    "Third document text..."
]

# Process all documents
results = []
for doc in documents:
    result = lx.extract(
        text_or_documents=doc,
        prompt_description=prompt,
        examples=examples,
        model_id="gemini-2.5-flash"
    )
    results.append(result)

# Save all results
lx.io.save_annotated_documents(
    results,
    output_name="batch_results.jsonl",
    output_dir="."
)
```

**For URL Lists:**
```python
urls = [
    "https://example.com/doc1.txt",
    "https://example.com/doc2.txt"
]

results = [lx.extract(
    text_or_documents=url,
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash"
) for url in urls]
```

### Domain-Specific Extraction

**Medical/Clinical:**
```python
prompt = """Extract clinical entities: medications, dosages, routes, frequencies.
Include medical abbreviations and standardized terminology."""

examples = [
    lx.data.ExampleData(
        text="Patient given 250 mg IV Cefazolin TID for one week.",
        extractions=[
            lx.data.Extraction(extraction_class="dosage", extraction_text="250 mg"),
            lx.data.Extraction(extraction_class="route", extraction_text="IV"),
            lx.data.Extraction(extraction_class="medication", extraction_text="Cefazolin"),
            lx.data.Extraction(extraction_class="frequency", extraction_text="TID")
        ]
    )
]
```

**Legal/Contracts:**
```python
prompt = """Extract contract terms: parties, dates, obligations, amounts.
Include specific clause references."""

examples = [
    lx.data.ExampleData(
        text="Party A agrees to pay Party B $50,000 by December 31, 2025.",
        extractions=[
            lx.data.Extraction(extraction_class="party", extraction_text="Party A"),
            lx.data.Extraction(extraction_class="party", extraction_text="Party B"),
            lx.data.Extraction(extraction_class="amount", extraction_text="$50,000"),
            lx.data.Extraction(extraction_class="date", extraction_text="December 31, 2025")
        ]
    )
]
```

**Financial:**
```python
prompt = """Extract financial entities: companies, amounts, metrics, dates.
Include percentage changes and financial indicators."""

examples = [
    lx.data.ExampleData(
        text="AAPL revenue increased 12% to $85.5B in Q4 2024.",
        extractions=[
            lx.data.Extraction(extraction_class="company", extraction_text="AAPL"),
            lx.data.Extraction(extraction_class="metric", extraction_text="revenue"),
            lx.data.Extraction(extraction_class="change", extraction_text="12%"),
            lx.data.Extraction(extraction_class="amount", extraction_text="$85.5B"),
            lx.data.Extraction(extraction_class="period", extraction_text="Q4 2024")
        ]
    )
]
```

---

## Best Practices

### Prompt Engineering

**1. Be Specific and Clear**
```python
# Good
prompt = """Extract medication names, dosages, and routes of administration.
Use exact text spans. Do not paraphrase.
List in order of appearance."""

# Poor
prompt = "Extract medical information"
```

**2. Define Edge Cases**
```python
prompt = """Extract character names from dialogue.
Include stage directions if they introduce characters.
Exclude characters only mentioned but not present."""
```

**3. Specify Extraction Order**
```python
prompt = """Extract entities in order of appearance in the text.
Maintain chronological sequence."""
```

### Example Quality

**1. Use Verbatim Text**
```python
# Correct
lx.data.Extraction(
    extraction_class="medication",
    extraction_text="Aspirin"  # Exact text from input
)

# Incorrect
lx.data.Extraction(
    extraction_class="medication",
    extraction_text="aspirin (pain reliever)"  # Paraphrased/added info
)
```

**2. Maintain Appearance Order**
```python
# Input: "John met Mary at the hospital"

# Correct order
extractions=[
    lx.data.Extraction(extraction_class="person", extraction_text="John"),
    lx.data.Extraction(extraction_class="person", extraction_text="Mary"),
    lx.data.Extraction(extraction_class="location", extraction_text="hospital")
]

# Incorrect order (alphabetical)
extractions=[
    lx.data.Extraction(extraction_class="location", extraction_text="hospital"),
    lx.data.Extraction(extraction_class="person", extraction_text="John"),
    lx.data.Extraction(extraction_class="person", extraction_text="Mary")
]
```

**3. Add Meaningful Attributes**
```python
# Good - adds context
lx.data.Extraction(
    extraction_class="medication",
    extraction_text="Aspirin",
    attributes={
        "category": "NSAID",
        "use_case": "pain relief",
        "medication_group": "Aspirin"
    }
)

# Minimal - still functional
lx.data.Extraction(
    extraction_class="medication",
    extraction_text="Aspirin"
)
```

### Performance Optimization

**1. Chunk Size Selection**
- Small chunks (1000-2000 chars): Higher accuracy, more API calls
- Large chunks (8000+ chars): Faster, potentially lower recall
- Default: 8000 characters

**2. Parallel Processing**
- Use `max_workers` for large documents
- Recommended: 10-20 workers
- Consider API rate limits

**3. Multiple Passes**
- Use `extraction_passes=3` for critical tasks
- Improves recall through redundancy
- Accounts for LLM stochastic nature

**4. Model Selection**
- `gemini-2.5-flash`: Fast, cost-effective, general use
- `gemini-2.5-pro`: Complex reasoning, high accuracy
- Local models: Privacy, cost savings, offline operation

### Error Handling

```python
try:
    result = lx.extract(
        text_or_documents=text,
        prompt_description=prompt,
        examples=examples,
        model_id="gemini-2.5-flash"
    )
except ValueError as e:
    print(f"Configuration error: {e}")
except RuntimeError as e:
    print(f"Extraction error: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

### Cost Management

**1. Use Appropriate Models**
- Development/Testing: `gemini-2.5-flash`
- Production: Balance between flash and pro based on requirements
- Large scale: Consider Vertex AI Batch API

**2. Monitor API Usage**
- Track number of API calls
- Monitor token usage
- Set up billing alerts

**3. Optimize Chunking**
- Larger chunks = fewer API calls
- Balance with accuracy requirements

---

## Use Cases and Examples

### Healthcare and Medical

**Clinical Notes Processing:**
- Extract medications, dosages, routes, frequencies
- Structure radiology reports (see RadExtract demo)
- Process research papers and clinical trials
- Analyze patient histories

**Example: Medication Extraction**
```python
prompt = """Extract medication information including name, dosage, route, and frequency.
Link related details using medication_group attribute."""

examples = [
    lx.data.ExampleData(
        text="Patient was given 250 mg IV Cefazolin TID for one week.",
        extractions=[
            lx.data.Extraction(extraction_class="dosage", extraction_text="250 mg"),
            lx.data.Extraction(extraction_class="route", extraction_text="IV"),
            lx.data.Extraction(extraction_class="medication", extraction_text="Cefazolin"),
            lx.data.Extraction(extraction_class="frequency", extraction_text="TID"),
            lx.data.Extraction(extraction_class="duration", extraction_text="for one week")
        ]
    )
]
```

**Live Demo:** RadExtract on HuggingFace Spaces  
https://huggingface.co/spaces/google/radextract

### Legal and Compliance

**Contract Analysis:**
- Extract parties, dates, obligations, amounts
- Identify contract terms and conditions
- Process regulatory documents
- Analyze case law

**Example:**
```python
prompt = """Extract legal entities: parties, dates, monetary amounts, obligations.
Include clause references and legal terminology."""
```

### Financial Services

**Document Analysis:**
- Extract financial metrics, amounts, companies
- Process earnings reports
- Analyze investment documents
- Structure transaction records

### Academic Research

**Literature Analysis:**
- Extract methodologies, findings, citations
- Process research papers
- Analyze survey responses
- Structure historical archives

### Business Intelligence

**Document Processing:**
- Transform reports into structured data
- Extract key metrics and KPIs
- Process customer feedback
- Analyze market research

---

## Known Limitations and Considerations

### 1. LLM-Dependent Accuracy
- Extraction quality depends on chosen LLM capabilities
- More complex tasks may require more capable models (e.g., gemini-2.5-pro vs flash)
- Stochastic nature of LLMs means outputs may vary

### 2. Schema Constraints Availability
- Full schema constraints: Gemini models only
- OpenAI: Requires `use_schema_constraints=False`
- Ollama: Requires `use_schema_constraints=False`

### 3. Rate Limits
- Cloud models have API rate limits
- Tier 2 quota recommended for production
- Consider Vertex AI Batch API for large-scale processing

### 4. Context Window Limitations
- Even with chunking, extremely long contexts may affect recall
- Multiple extraction passes help mitigate this

### 5. Cost Considerations
- Cloud API usage incurs costs
- Monitor usage for large-scale deployments
- Consider local models for privacy/cost constraints

### 6. World Knowledge vs. Text Evidence
- Balance between text-grounded and knowledge-inferred extractions
- Controlled through prompt design and examples
- Accuracy of inferred knowledge varies by LLM and task

### 7. Model Lifecycle
- Gemini models have retirement dates
- Monitor official documentation for model versions
- Plan for model migrations

---

## Troubleshooting

### Prompt Alignment Warnings

**Issue:** LangExtract raises warnings about example quality

**Solutions:**
- Ensure `extraction_text` is verbatim from example `text`
- List extractions in order of appearance
- Avoid paraphrasing or adding information not in source

### Low Recall on Large Documents

**Solutions:**
- Increase `extraction_passes` (try 3-5)
- Decrease `max_char_buffer` (try 1000-2000)
- Ensure examples cover edge cases
- Use more detailed examples

### API Rate Limit Errors

**Solutions:**
- Reduce `max_workers`
- Add retry logic with exponential backoff
- Upgrade to Tier 2 quota
- Consider Vertex AI Batch API

### Schema Validation Errors

**Solutions:**
- Verify `use_schema_constraints` setting for your model
- OpenAI/Ollama require `use_schema_constraints=False`
- Check example format matches specification

### Missing Extractions

**Solutions:**
- Review prompt clarity
- Add more diverse examples
- Increase `extraction_passes`
- Try more capable model (flash → pro)

---

## Testing and Development

### Running Tests

```bash
# Install test dependencies
pip install -e ".[test]"

# Run all tests
pytest tests

# Run with coverage
pytest tests --cov=langextract

# Run specific test file
pytest tests/test_extraction.py
```

### Using Tox (Full CI Matrix)

```bash
# Run full test suite
tox

# Run specific environment
tox -e py310
tox -e py311
```

### Ollama Integration Tests

```bash
# Requires Ollama running with gemma2:2b
tox -e ollama-integration
```

### Code Formatting

```bash
# Auto-format all code
./autoformat.sh

# Run formatters separately
isort langextract tests --profile google --line-length 80
pyink langextract tests --config pyproject.toml
```

### Linting

```bash
pylint --rcfile=.pylintrc langextract tests
```

### Pre-commit Hooks

```bash
# One-time setup
pre-commit install

# Manual run
pre-commit run --all-files
```

---

## Community and Resources

### Official Resources
- **Repository:** https://github.com/google/langextract
- **PyPI:** https://pypi.org/project/langextract/
- **Documentation:** https://github.com/google/langextract/tree/main/docs
- **Blog Post:** https://developers.googleblog.com/introducing-langextract-a-gemini-powered-information-extraction-library/

### Examples and Demos
- **Romeo & Juliet Example:** https://github.com/google/langextract/blob/main/docs/examples/longer_text_example.md
- **Medication Extraction:** https://github.com/google/langextract/blob/main/docs/examples/medication_examples.md
- **RadExtract Demo:** https://huggingface.co/spaces/google/radextract
- **Custom Provider Plugin:** https://github.com/google/langextract/tree/main/examples/custom_provider_plugin
- **Ollama Examples:** https://github.com/google/langextract/tree/main/examples/ollama

### Community Providers
- **Provider Registry:** https://github.com/google/langextract/blob/main/COMMUNITY_PROVIDERS.md
- **MCP Server:** https://github.com/larsenweigle/langextract-mcp

### Contributing
- **Guidelines:** https://github.com/google/langextract/blob/main/CONTRIBUTING.md
- **Contributor License Agreement:** https://cla.developers.google.com/about

### Support
- **Issues:** https://github.com/google/langextract/issues
- **Discussions:** GitHub Discussions (check repository)

---

## Legal and Disclaimers

### License
- Apache 2.0 License
- See: https://github.com/google/langextract/blob/main/LICENSE

### Health AI Terms
For health-related applications:
- Subject to Health AI Developer Foundations Terms of Use
- See: https://developers.google.com/health-ai-developer-foundations/terms

### Medical Disclaimer
- Medical examples are for illustrative purposes only
- Not intended to diagnose or treat any condition
- Not approved for medical advice or clinical use
- Always consult qualified healthcare professionals

### Official Support Status
- Not an officially supported Google product
- Community-driven development
- Use in production requires acknowledgment and citation

### Citation
If using LangExtract in publications or production:
```
@software{langextract2025,
  title={LangExtract: A Python library for extracting structured information from unstructured text using LLMs},
  author={Google},
  year={2025},
  url={https://github.com/google/langextract},
  doi={10.5281/zenodo.17015089}
}
```

---

## Version History and Updates

### Latest Release (v1.0.4)
- Improved Ollama support for all models
- Enhanced documentation consistency
- Better Docker setup with automatic model pulling
- Integration tests with lightweight models
- Secure localhost-only binding by default

### Previous Releases
- **v1.0.3:** OpenAI integration, enhanced provider system
- **v1.0.2:** Custom provider plugin support
- **v1.0.1:** Bug fixes for chunking and IPython imports

**Check releases:** https://github.com/google/langextract/releases

---

## Quick Reference: Common Patterns

### Basic Extraction
```python
import langextract as lx

result = lx.extract(
    text_or_documents="Your text here",
    prompt_description="Extract entities of interest",
    examples=[...],
    model_id="gemini-2.5-flash"
)
```

### Large Document (URL)
```python
result = lx.extract(
    text_or_documents="https://example.com/document.txt",
    prompt_description=prompt,
    examples=examples,
    model_id="gemini-2.5-flash",
    extraction_passes=3,
    max_workers=20,
    max_char_buffer=1000
)
```

### OpenAI
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gpt-4o",
    api_key=os.environ.get('OPENAI_API_KEY'),
    fence_output=True,
    use_schema_constraints=False
)
```

### Ollama (Local)
```python
result = lx.extract(
    text_or_documents=text,
    prompt_description=prompt,
    examples=examples,
    model_id="gemma2:2b",
    model_url="http://localhost:11434",
    fence_output=False,
    use_schema_constraints=False
)
```

### Save and Visualize
```python
lx.io.save_annotated_documents([result], "output.jsonl", ".")
html = lx.visualize("output.jsonl")
with open("viz.html", "w") as f:
    f.write(html if isinstance(html, str) else html.data)
```

---

## End of Documentation

This documentation is current as of February 2026 and based on official LangExtract sources. For the latest updates, always refer to the official repository at https://github.com/google/langextract.
