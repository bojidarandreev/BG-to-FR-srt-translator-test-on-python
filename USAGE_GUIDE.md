# Bulgarian to French Subtitle Translator - Usage Guide

## Overview
This script implements a self-correcting subtitle translation system with a "Test & Fix" loop using a mapping file database to ensure 100% natural French translations.

## How the Mapping File System Works

### The Core Concept
The `translation_map.json` file acts as a **"To-Do List"** for corrections:

1. **Empty File** = All lines are natural French ✅
2. **File with entries** = These lines need fixing 🔧

### Mapping File Structure
```json
{
  "1": "[TRANSLATED] Какво правиш днес?",
  "5": "[TRANSLATED] Уча нови неща."
}
```

- **Key**: Subtitle index number
- **Value**: The problematic translated text that failed validation

### The Validation Loop Logic

```
START LOOP
├── Read mapping file
├── IF empty → SUCCESS, all lines are natural!
├── IF not empty → Process each line:
│   ├── Validate line for naturalness
│   ├── IF natural → Remove from mapping
│   └── IF unnatural → Re-translate + re-validate
└── Repeat until mapping file is empty
```

## File Structure Generated
```
📁 project_directory/
├── bulgarian_subtitles.srt       # Your input file
├── bulgarian_to_french_translator.py  # The main script
├── translation_map.json          # Mapping file (auto-created/deleted)
└── output_french.srt            # Final French output
```

## Setup Instructions

### 1. API Integration
Replace the placeholder functions in the script:

#### Update `translate_text()` function:
```python
def translate_text(self, text: str, max_retries: int = 3) -> str:
    # Replace with your actual API call
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": "Translate Bulgarian to French accurately and naturally."},
            {"role": "user", "content": f"Translate: {text}"}
        ],
        max_tokens=500,
        temperature=0.3
    )
    return response.choices[0].message.content.strip()
```

#### Update `is_natural_french()` function:
```python
def is_natural_french(self, text: str) -> Tuple[bool, str]:
    # Replace with your validation API
    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": "You are a French language expert. Respond only with YES or NO."},
            {"role": "user", "content": f"Évaluez si ce texte français sonne naturellement: {text}"}
        ],
        max_tokens=10,
        temperature=0.1
    )
    
    result = response.choices[0].message.content.strip().upper()
    is_natural = result.startswith("OUI") or result.startswith("YES")
    feedback = "Natural French" if is_natural else "Needs improvement"
    
    return is_natural, feedback
```

### 2. Usage
1. Place your Bulgarian `.srt` file in the same directory
2. Update the `INPUT_SRT_FILE` variable in the `main()` function
3. Run the script:
   ```bash
   python bulgarian_to_french_translator.py
   ```

## Script Workflow

### Step 1: File Parsing
- Reads and parses the Bulgarian `.srt` file
- Separates timecodes, indices, and text
- Validates file format and handles errors gracefully

### Step 2: Initial Translation
- Translates all Bulgarian text to French using your API
- Creates a working copy of translated subtitles
- Handles translation failures with fallback to original text

### Step 3: Self-Correction Loop (THE CORE SYSTEM)
```
ITERATION CYCLE:
1. Read current mapping file
2. IF empty → SUCCESS, all lines are natural!
3. For each line in mapping:
   a. Validate current translation
   b. IF unnatural → Re-translate that specific line
   c. Re-validate the new translation
   d. Update mapping file accordingly
4. Check for progress
5. Repeat until mapping file is empty
```

### Step 4: Save Final Results
- Writes corrected French subtitles to output file
- Cleans up temporary mapping file
- Reports completion status

## Key Features

### 1. Robust File I/O
- Safe file operations with error handling
- Automatic mapping file creation and cleanup
- Progress tracking and logging

### 2. Self-Correcting System
- Continues processing until all lines pass validation
- Prevents infinite loops with maximum iteration limits
- Tracks progress and provides detailed logging

### 3. Flexible API Integration
- Easy to swap translation services (OpenAI, Google, local models)
- Configurable validation criteria
- Retry mechanisms for failed API calls

### 4. Error Recovery
- Continues processing even if individual translations fail
- Fallback mechanisms for handling API errors
- Detailed logging for debugging

## Expected Output

### Console Output Example:
```
🇧🇬➡️🇫🇷 Bulgarian to French Subtitle Translator
==================================================
📋 FEATURES:
• Automatic SRT parsing
• Initial translation
• Self-correcting validation loop
• Natural French quality assurance
• Mapping file tracking system
==================================================

STEP 1: Parsing Bulgarian SRT file
✅ Successfully parsed 10 subtitle entries

STEP 2: Initial translation to French
🔄 Translating subtitle 1/10... ✅
🔄 Translating subtitle 2/10... ✅
...

STEP 3: Starting self-correction validation loop
===========================================================
STARTING VALIDATION & CORRECTION LOOP
===========================================================

--- ITERATION 1 ---
Found 3 lines requiring correction
Processing line 3: [TRANSLATED] Какво правиш днес?...
  Validation result: UNNATURAL - Contains translation artifacts
  Re-translating line 3...
  New translation: Que fais-tu aujourd'hui?
  New validation: NATURAL - Text appears natural
✓ Line 3 validated as natural - removed from mapping

Progress: 3 → 2 lines remaining

--- ITERATION 2 ---
Found 2 lines requiring correction
...

🎉 MAPPING FILE IS EMPTY - ALL LINES ARE NATURAL!
VALIDATION & CORRECTION LOOP COMPLETED

STEP 4: Saving final corrected subtitles
✅ Successfully saved 10 subtitle entries

🎉 TASK COMPLETED: All lines are natural French!
```

## Troubleshooting

### Common Issues:

1. **"Input file not found"**
   - Ensure your Bulgarian `.srt` file is in the same directory
   - Check the filename in `INPUT_SRT_FILE` variable

2. **API Integration Errors**
   - Verify your API keys and endpoints
   - Check network connectivity
   - Review API response formats

3. **Infinite Loop Protection**
   - Script includes maximum iteration limits
   - If no progress is made, it stops to prevent endless processing

4. **File Permissions**
   - Ensure write permissions in the working directory
   - Check that the mapping file can be created/modified

### Monitoring Progress:
- Watch the console output for iteration progress
- Check `translation_map.json` to see what lines need fixing
- Review logs for detailed processing information

## Customization Options

### Modify Translation Parameters:
```python
# In translate_text() function
response = openai.ChatCompletion.create(
    model="gpt-4",  # Different model
    temperature=0.1,  # Lower for more consistent translations
    max_tokens=1000,  # Longer translations
)
```

### Adjust Validation Criteria:
```python
# In is_natural_french() function
prompt = f"""Evaluate if this French text is natural and idiomatic.
Consider: grammar, cultural appropriateness, emotional tone, readability.
Text: "{text}"
Respond with detailed feedback, not just YES/NO."""
```

This system ensures that every line of French text is validated for naturalness before being accepted, creating a self-improving translation process that continuously refines the output until it meets your quality standards.