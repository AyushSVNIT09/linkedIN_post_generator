
# GenAI LinkedIn Post Generator

This application assists LinkedIn influencers in crafting new posts that reflect their unique writing style, using insights from their previous content.

<img src="resources/tool.jpg"/>

## Overview

Suppose an influencer, such as Mohan, wants to maintain consistency in his LinkedIn posts. By providing his earlier posts to this tool, it analyzes and identifies recurring topics, preferred language, and typical post length. Mohan can then select these parameters and generate new posts that align with his established style.

## System Architecture

<img src="resources/architecture.jpg"/>

1. **Analysis Phase:** Gather historical LinkedIn posts and extract metadata such as topic, language, and length.
2. **Generation Phase:** Use the selected topic, language, and length to create a new post. The tool leverages relevant previous posts for few-shot learning, guiding the language model to mimic the influencer's style.

## Getting Started

1. Obtain an API key from [Groq Console](https://console.groq.com/keys) and add it to the `.env` file as the value for `GROQ_API_KEY`.
2. Install required dependencies:
    ```powershell
    pip install -r requirements.txt
    ```
3. Launch the Streamlit application:
    ```powershell
    streamlit run main.py
    ```

---

**License & Usage**

This project is distributed under the MIT License. Commercial use is not permitted without prior written consent from the author. Please provide appropriate attribution in all copies or substantial portions of the software.
