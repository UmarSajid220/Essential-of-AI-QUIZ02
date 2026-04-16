# 🤖 SmartAssist: Building a Modular AI Agent from Scratch

> **Practical Project — Python Advanced & Anthropic SDK**
> **Duration:** 60–90 minutes | **Mode:** Individual or Pairs | **Submission:** GitHub Repository Link

---

## 📌 Before You Begin — Read This First

This project is designed for **everyone in the room**, regardless of where you are in your learning journey.

Throughout this document you will see two special callout blocks:

> 🟢 **[BEGINNER NOTE]** — Extra context, plain-English explanations, and simplified alternatives. Read these if you feel unsure about a concept.

> 🔵 **[ADVANCED CHALLENGE]** — Push yourself further. These are optional but highly encouraged if you're ahead.

You do **not** need to build everything in one go. The project is layered — get the core working first, then add on.

---

## 🌍 Real-World Context — Why Are We Building This?

You've probably used tools like ChatGPT, Siri, or Google Assistant. But have you ever wondered what's happening **under the hood** when you say:

> *"Hey Google, what's the weather AND remind me to buy milk AND calculate my tax refund?"*

The assistant doesn't just blindly send your message to one AI model. It:

1. **Understands** your intent
2. **Decides** which capability (tool) is needed
3. **Executes** that tool
4. **Returns** a clean, structured response

This is called an **AI Agent** — and today, you are going to build one.

Your project is called **SmartAssist**: a command-line AI agent that accepts natural language queries, uses a Large Language Model (LLM) to decide what action to take, and returns intelligent responses. Think of it as a miniature, personal version of the systems that power real AI products like Perplexity, Cursor, or Claude itself.

---

## 🏗️ What You Will Build

```
User types a query
       ↓
   SmartAssist CLI
       ↓
   Agent Brain (LLM decides which tool to use)
       ↓
  ┌────────────────────────────────────┐
  │  Calculator | Summarizer | Search  │
  └────────────────────────────────────┘
       ↓
   Structured Response printed to terminal
```

**Sample interaction:**

```
============================================================
        SmartAssist — Your Personal AI Agent
============================================================

> What can I help you with? (type 'exit' to quit)

You: summarize this paragraph: Artificial intelligence is transforming industries...

[🤖 Agent thinking... selecting tool: summarizer]
[🔧 Running: TextSummarizerTool]

Result:
─────────────────────────────────────────────────
AI is reshaping industries globally by automating tasks,
enhancing decision-making, and enabling new capabilities
that were previously impossible.
─────────────────────────────────────────────────

You: calculate 347 * 19 + 88

[🤖 Agent thinking... selecting tool: calculator]
[🔧 Running: CalculatorTool]

Result:
─────────────────────────────────────────────────
6,681 + 88 = 6,769
─────────────────────────────────────────────────
```

---

## 📐 Architecture Overview — Understand Before You Code

Good software is not written randomly. It's **designed**. Before touching your keyboard, understand the three layers of this project:

```
┌─────────────────────────────────────────────────────────────┐
│                        LAYER 1: TOOLS                       │
│   (The Workers — each knows how to do ONE specific job)     │
│                                                             │
│   BaseTool (abstract)                                       │
│      ├── CalculatorTool                                     │
│      ├── TextSummarizerTool                                 │
│      └── WebSearchTool                                      │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ uses
┌─────────────────────────────────────────────────────────────┐
│                       LAYER 2: AGENT                        │
│   (The Brain — decides which worker to call)                │
│                                                             │
│   Agent                                                     │
│      ├── decide_tool(query) → asks LLM                      │
│      └── run(query) → orchestrates everything               │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ uses
┌─────────────────────────────────────────────────────────────┐
│                      LAYER 3: LLM CLIENT                    │
│   (The API Wrapper — handles all communication with AI)     │
│                                                             │
│   LLMClient                                                 │
│      └── complete(prompt) → returns text from AI            │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ triggered by
┌─────────────────────────────────────────────────────────────┐
│                       main.py (CLI)                         │
│   (The Door — where the user enters)                        │
└─────────────────────────────────────────────────────────────┘
```

> 🟢 **[BEGINNER NOTE]** — Think of this like a restaurant:
> - `main.py` is the **front door / host** — greets the customer
> - `Agent` is the **manager** — takes the order and coordinates
> - `LLMClient` is the **head chef's phone** — calls the AI kitchen
> - Each `Tool` is a **specialized chef** — the pastry chef doesn't make sushi

---

## 📁 Project Folder Structure

Create this folder structure on your machine before writing any code:

```
smartassist/
│
├── main.py                  ← CLI entry point (you run this)
│
├── agent.py                 ← The Agent brain
│
├── tools/
│   ├── __init__.py          ← Makes 'tools' a Python package
│   ├── base_tool.py         ← Abstract base class
│   ├── calculator.py        ← CalculatorTool
│   ├── summarizer.py        ← TextSummarizerTool
│   └── search.py            ← WebSearchTool
│
├── llm/
│   ├── __init__.py          ← Makes 'llm' a Python package
│   └── client.py            ← LLMClient wrapper
│
├── .env                     ← Your API key (NEVER commit this!)
├── .gitignore               ← Tells Git to ignore .env
└── requirements.txt         ← Python dependencies
```

> 🟢 **[BEGINNER NOTE]** — What is `__init__.py`?
> When you put a file called `__init__.py` inside a folder, Python treats that folder as a **package** — meaning you can import from it like `from tools.calculator import CalculatorTool`. Without it, Python doesn't know the folder is importable. The file can be completely empty; its presence is what matters.

### Step 1 — Create the folder structure

Open your terminal and run:

```bash
mkdir smartassist
cd smartassist
mkdir tools llm
touch main.py agent.py
touch tools/__init__.py tools/base_tool.py tools/calculator.py tools/summarizer.py tools/search.py
touch llm/__init__.py llm/client.py
touch .env .gitignore requirements.txt
```

---

## 🔧 Step 2 — Set Up Dependencies

### `requirements.txt`

```txt
anthropic>=0.25.0
python-dotenv>=1.0.0
```

> 🟢 **[BEGINNER NOTE]** — We are using the **Anthropic SDK** (for Claude) instead of OpenAI. The concepts are identical — you send a prompt, you get a response. The SDK just handles the HTTP communication for us so we don't have to write raw network code.

Install dependencies:

```bash
pip install -r requirements.txt
```

### `.env` — Your API Key

```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

**⚠️ Important:** Never share this file or commit it to GitHub.

### `.gitignore`

```gitignore
.env
__pycache__/
*.pyc
.DS_Store
```

---

## 🧱 Step 3 — Build the Foundation: `BaseTool`

**File:** `tools/base_tool.py`

This is the **contract** that every tool must follow. It defines *what* a tool is without saying *how* it works.

```python
# tools/base_tool.py

class BaseTool:
    """
    Abstract base class for all SmartAssist tools.

    Every tool in this system MUST inherit from BaseTool and
    implement the execute() method. This guarantees that the
    Agent can call any tool the same way, without knowing
    what's happening inside.

    This is the foundation of POLYMORPHISM in this project.
    """

    # The 'name' class attribute identifies this tool to the Agent.
    # Every subclass should override this with its own name.
    name: str = "base_tool"

    def execute(self, input_data: str) -> str:
        """
        Execute the tool's primary function.

        Args:
            input_data (str): The raw user query or relevant
                              portion of it.

        Returns:
            str: The result of the tool's operation.

        Raises:
            NotImplementedError: If a subclass forgets to
                                 implement this method.
        """
        raise NotImplementedError(
            f"Tool '{self.name}' must implement the execute() method."
        )

    def __repr__(self) -> str:
        """Provide a readable string representation of the tool."""
        return f"<Tool: {self.name}>"
```

> 🟢 **[BEGINNER NOTE]** — Why `raise NotImplementedError`?
> This is a safety net. If someone creates a new tool class that inherits from `BaseTool` but **forgets** to write the `execute()` method, Python will immediately raise a clear error telling them exactly what's missing. Without this, the program might fail in confusing, hard-to-debug ways later.

> 🔵 **[ADVANCED CHALLENGE]** — Python has a built-in module called `abc` (Abstract Base Classes) that makes this more formal. Research `from abc import ABC, abstractmethod` and refactor `BaseTool` to use it. This is the professional standard.

---

## ⚙️ Step 4 — Build the Tools

### Tool 1: `CalculatorTool`

**File:** `tools/calculator.py`

This tool evaluates mathematical expressions from the user's query. It is the simplest tool — no AI needed here.

```python
# tools/calculator.py

import re
from tools.base_tool import BaseTool


class CalculatorTool(BaseTool):
    """
    Evaluates mathematical expressions from a user query.

    Examples of queries this handles:
      - "calculate 25 * 18"
      - "what is 100 / 4 + 37?"
      - "347 * 19 + 88"
    """

    name = "calculator"

    def execute(self, input_data: str) -> str:
        """
        Extract and evaluate a mathematical expression from the input.

        We use Python's built-in eval() carefully — only allowing
        numbers and math operators, never arbitrary code.
        """
        # Step 1: Extract only the mathematical portion of the query.
        # This regex finds sequences of digits, operators, spaces,
        # decimal points, and parentheses.
        expression = self._extract_expression(input_data)

        if not expression:
            return (
                "❌ I couldn't find a valid mathematical expression. "
                "Please include numbers and operators (e.g., '25 * 4 + 10')."
            )

        # Step 2: Safely evaluate the expression.
        try:
            # We sanitize by only allowing math-safe characters
            safe_expr = re.sub(r"[^0-9+\-*/().\s]", "", expression)
            result = eval(safe_expr)  # noqa: S307

            # Step 3: Format and return the result
            return f"🧮 Expression: {safe_expr.strip()}\n   Result: {result:,}"

        except ZeroDivisionError:
            return "❌ Error: Division by zero is not allowed."
        except Exception as e:
            return f"❌ Calculation failed: {str(e)}"

    def _extract_expression(self, text: str) -> str:
        """
        Remove instruction words and return just the math expression.

        This is a 'private' helper method (convention: leading underscore).
        It's only meant to be used inside this class.
        """
        # Remove common instruction prefixes
        prefixes = ["calculate", "compute", "what is", "evaluate", "solve"]
        cleaned = text.lower()
        for prefix in prefixes:
            cleaned = cleaned.replace(prefix, "")

        # Keep only characters that are valid in a math expression
        match = re.search(r"[\d\s\+\-\*\/\(\)\.]+", cleaned)
        return match.group(0).strip() if match else ""
```

> 🟢 **[BEGINNER NOTE]** — What is `re` (regex)?
> `re` is Python's **regular expression** module. Regular expressions are patterns used to search or extract text. `re.search(r"[\d\s\+\-\*\/\(\)\.]+", text)` means: "Find me a sequence of characters that are digits, spaces, `+`, `-`, `*`, `/`, `(`, `)`, or `.`". It's a powerful way to parse text without writing many if-statements.

> 🟢 **[BEGINNER NOTE]** — What is `eval()`?
> `eval()` is a Python built-in that **evaluates a string as Python code**. `eval("2 + 2")` returns `4`. We sanitize the string first with regex to make sure only math characters are passed in — using `eval()` on untrusted input without sanitization is a security risk.

---

### Tool 2: `TextSummarizerTool`

**File:** `tools/summarizer.py`

This tool uses the Anthropic API to summarize long passages of text.

```python
# tools/summarizer.py

from tools.base_tool import BaseTool


class TextSummarizerTool(BaseTool):
    """
    Summarizes text using the Claude LLM via the Anthropic SDK.

    This tool requires an LLM client because it needs AI to
    understand and condense the content intelligently.

    Examples of queries this handles:
      - "summarize this: [long paragraph]"
      - "give me a summary of: [article text]"
      - "tldr: [text]"
    """

    name = "summarizer"

    def __init__(self, llm_client):
        """
        Initialize with an LLM client.

        Args:
            llm_client: An instance of LLMClient. The summarizer
                        DEPENDS ON the LLM client to work.
                        This is called DEPENDENCY INJECTION.
        """
        # We store the client as an instance variable so
        # execute() can use it later.
        self.llm = llm_client

    def execute(self, input_data: str) -> str:
        """
        Extract the text to summarize and send it to the LLM.
        """
        # Step 1: Clean up the input — remove the instruction part
        text_to_summarize = self._extract_text(input_data)

        if len(text_to_summarize.split()) < 10:
            return (
                "❌ The text is too short to summarize. "
                "Please provide at least a paragraph of text."
            )

        # Step 2: Build a focused prompt for the summarization task
        prompt = f"""You are a precise text summarizer.

Summarize the following text in 2-3 concise sentences.
Preserve the key ideas. Do not add opinions or information
that is not in the original text.

Text to summarize:
\"\"\"{text_to_summarize}\"\"\"

Summary:"""

        # Step 3: Send to LLM and return the response
        try:
            summary = self.llm.complete(prompt)
            return f"📝 Summary:\n{summary}"
        except Exception as e:
            return f"❌ Summarization failed: {str(e)}"

    def _extract_text(self, input_data: str) -> str:
        """
        Strip out instruction words, return the actual text content.
        """
        instruction_words = [
            "summarize this:", "summarize:", "summary of:",
            "give me a summary of:", "tldr:", "summarize this paragraph:",
            "summarize the following:"
        ]
        cleaned = input_data.strip()
        for phrase in instruction_words:
            if cleaned.lower().startswith(phrase):
                cleaned = cleaned[len(phrase):].strip()
                break
        return cleaned
```

> 🟢 **[BEGINNER NOTE]** — What is Dependency Injection?
> Notice that `TextSummarizerTool.__init__` accepts an `llm_client` argument instead of creating one itself. This is **dependency injection** — giving an object what it needs from the outside rather than having it create its own dependencies. This makes testing and swapping components much easier. If we later want to switch from Claude to a different AI, we only change the `LLMClient`, not each tool.

---

### Tool 3: `WebSearchTool`

**File:** `tools/search.py`

This tool handles search queries. We'll implement both a **mocked version** (no internet needed, works immediately) and an **optional real version** using DuckDuckGo's free API.

```python
# tools/search.py

from tools.base_tool import BaseTool


class WebSearchTool(BaseTool):
    """
    Handles web search queries.

    This implementation uses a MOCK (simulated) search for reliability
    during the exercise. The optional real implementation at the bottom
    uses DuckDuckGo's free, no-key-required API.

    Examples of queries this handles:
      - "search: what is machine learning?"
      - "look up: Python programming language"
      - "find information about: neural networks"
    """

    name = "search"

    def execute(self, input_data: str) -> str:
        """
        Search for information based on the user query.
        """
        # Extract just the search term
        search_query = self._extract_query(input_data)

        if not search_query:
            return "❌ Please provide a search query."

        # Use the mock search (safe, always works)
        return self._mock_search(search_query)

        # OPTIONAL: Uncomment the line below and comment out
        # the line above to use real web search:
        # return self._real_search(search_query)

    def _extract_query(self, input_data: str) -> str:
        """Strip instruction words and return the core search query."""
        prefixes = [
            "search:", "search for:", "look up:", "find:",
            "find information about:", "what is", "who is"
        ]
        cleaned = input_data.strip()
        for prefix in prefixes:
            if cleaned.lower().startswith(prefix):
                cleaned = cleaned[len(prefix):].strip()
                break
        return cleaned

    def _mock_search(self, query: str) -> str:
        """
        A simulated search that returns realistic-looking results.

        This is called a MOCK — a fake implementation used when
        the real one isn't available or needed. Mocking is a
        fundamental technique in software testing and development.
        """
        # Build a database of mock responses
        mock_database = {
            "python": (
                "Python is a high-level, interpreted programming language "
                "known for its clear syntax and readability. Created by Guido "
                "van Rossum in 1991, it is widely used in web development, "
                "data science, AI/ML, automation, and scientific computing."
            ),
            "machine learning": (
                "Machine Learning is a subset of AI that enables systems to "
                "learn and improve from experience without being explicitly "
                "programmed. It focuses on developing programs that can access "
                "data and use it to learn for themselves."
            ),
            "neural network": (
                "A neural network is a series of algorithms that attempt to "
                "recognize patterns in data through a process that mimics how "
                "the human brain operates. Used extensively in image recognition, "
                "NLP, and generative AI."
            ),
            "api": (
                "An API (Application Programming Interface) is a set of rules "
                "that allow different software applications to communicate. "
                "It defines the methods and data formats that applications can "
                "use to request and exchange information."
            ),
            "anthropic": (
                "Anthropic is an AI safety company founded in 2021 by Dario "
                "Amodei, Daniela Amodei, and other former OpenAI researchers. "
                "They develop Claude, a family of AI assistants focused on "
                "being helpful, harmless, and honest."
            ),
        }

        # Check if any keyword from our database matches the query
        query_lower = query.lower()
        for keyword, result in mock_database.items():
            if keyword in query_lower:
                return (
                    f"🔍 Search results for: '{query}'\n\n"
                    f"{result}\n\n"
                    f"[Source: SmartAssist Knowledge Base — Mock Data]"
                )

        # Default response for unknown queries
        return (
            f"🔍 Search results for: '{query}'\n\n"
            f"This topic is recognized as a valid search query. "
            f"In a production environment, this would return live web results. "
            f"For now, consider '{query}' as a concept worth exploring further "
            f"through documentation or tutorials.\n\n"
            f"[Source: SmartAssist Knowledge Base — Mock Data]"
        )

    # ─────────────────────────────────────────────────────────
    # OPTIONAL: Real search using DuckDuckGo (no API key needed)
    # Uncomment and install: pip install duckduckgo-search
    # ─────────────────────────────────────────────────────────
    # def _real_search(self, query: str) -> str:
    #     try:
    #         from duckduckgo_search import DDGS
    #         with DDGS() as ddgs:
    #             results = list(ddgs.text(query, max_results=3))
    #         if not results:
    #             return f"No results found for: {query}"
    #         formatted = f"🔍 Search results for: '{query}'\n\n"
    #         for i, r in enumerate(results, 1):
    #             formatted += f"{i}. {r['title']}\n   {r['body']}\n\n"
    #         return formatted
    #     except ImportError:
    #         return "Install duckduckgo-search: pip install duckduckgo-search"
    #     except Exception as e:
    #         return f"Search failed: {str(e)}"
```

> 🔵 **[ADVANCED CHALLENGE]** — Replace the mock with the real DuckDuckGo search. Install `duckduckgo-search`, uncomment the `_real_search` method, and wire it up. This is a completely free, no-API-key search API.

---

## 🧠 Step 5 — Build the LLM Client

**File:** `llm/client.py`

This class is the **single point of contact** with the Anthropic API. Everything that needs to talk to Claude goes through here.

```python
# llm/client.py

import os
from anthropic import Anthropic
from dotenv import load_dotenv

# Load environment variables from .env file
# This must be called before os.environ.get() to work
load_dotenv()


class LLMClient:
    """
    A clean wrapper around the Anthropic SDK.

    WHY wrap the SDK instead of calling it directly?

    1. SINGLE RESPONSIBILITY: One place manages all API config.
    2. EASY TO SWAP: If we switch from Claude to another model,
       we change only this file.
    3. CENTRALIZED ERROR HANDLING: API errors are caught here,
       not scattered across the codebase.
    4. TESTABILITY: We can swap this with a mock client in tests.

    This pattern is called a SERVICE WRAPPER or FACADE.
    """

    def __init__(self, model: str = "claude-3-5-haiku-20241022"):
        """
        Initialize the Anthropic client.

        Args:
            model (str): The Claude model to use. Haiku is fast
                         and cost-efficient — perfect for agents.
        """
        api_key = os.environ.get("ANTHROPIC_API_KEY")

        if not api_key:
            raise EnvironmentError(
                "ANTHROPIC_API_KEY not found.\n"
                "Make sure your .env file exists and contains:\n"
                "ANTHROPIC_API_KEY=sk-ant-your-key-here"
            )

        self.client = Anthropic(api_key=api_key)
        self.model = model

        # Default generation parameters
        self.max_tokens = 1024
        self.temperature = 0.3   # Lower = more focused, less random

    def complete(self, prompt: str, max_tokens: int = None) -> str:
        """
        Send a prompt to the LLM and return the text response.

        Args:
            prompt (str): The full prompt to send.
            max_tokens (int): Optional override for response length.

        Returns:
            str: The text content of the LLM's response.

        Raises:
            Exception: Re-raised after logging, so callers can handle.
        """
        try:
            response = self.client.messages.create(
                model=self.model,
                max_tokens=max_tokens or self.max_tokens,
                messages=[
                    {
                        "role": "user",
                        "content": prompt
                    }
                ]
            )

            # The SDK returns a structured response object.
            # .content is a list of content blocks.
            # [0].text gets the text of the first block.
            return response.content[0].text.strip()

        except Exception as e:
            # Log the error clearly before re-raising
            print(f"\n[LLMClient Error] API call failed: {type(e).__name__}: {e}")
            raise
```

> 🟢 **[BEGINNER NOTE]** — What is `temperature` in LLMs?
> Temperature controls how **creative** or **random** the AI's responses are:
> - `temperature=0.0` → The AI gives the most predictable, deterministic answer
> - `temperature=1.0` → The AI is more creative and varied
> - For tool selection (where we want precise answers), low temperature (0.1–0.3) is best
> - For creative writing, higher temperature works better

> 🟢 **[BEGINNER NOTE]** — `response.content[0].text` — why index into a list?
> The Anthropic SDK returns `content` as a list because Claude can return multiple content blocks (text, images, tool results). We use `[0]` to get the first (and in our case, only) block, then `.text` to get its string value.

---

## 🤖 Step 6 — Build the Agent Brain

**File:** `agent.py`

This is the most important file. The Agent coordinates everything — it receives the query, asks the LLM which tool to use, runs that tool, and returns the result.

```python
# agent.py

from tools.base_tool import BaseTool
from llm.client import LLMClient


class Agent:
    """
    The orchestrating brain of SmartAssist.

    The Agent demonstrates three key OOP concepts:

    1. COMPOSITION: The Agent HAS tools and an LLM client.
       It doesn't inherit from them — it uses them.
       ("has-a" relationship, not "is-a")

    2. ENCAPSULATION: The internal logic of decide_tool()
       is hidden from the outside. Callers just use run().

    3. POLYMORPHISM: Every tool is called via execute(),
       but each one does something completely different.
    """

    def __init__(self, tools: list[BaseTool], llm_client: LLMClient):
        """
        Initialize the Agent with its tools and LLM client.

        Args:
            tools (list[BaseTool]): A list of tool instances the
                                    agent can choose from.
            llm_client (LLMClient): The client for LLM interactions.
        """
        self.llm = llm_client

        # Build a dictionary mapping tool names to tool objects.
        # This is called a REGISTRY — a lookup table for fast access.
        # { "calculator": <CalculatorTool>, "summarizer": <...>, ... }
        self.tools: dict[str, BaseTool] = {
            tool.name: tool for tool in tools
        }

        print(f"[Agent] Initialized with tools: {list(self.tools.keys())}")

    def decide_tool(self, query: str) -> str:
        """
        Use the LLM to decide which tool is best for the query.

        This is the AGENTIC BEHAVIOR — using AI for decision-making
        rather than writing manual if-else rules.

        Why not use if-else?
        - Brittle: breaks on unexpected phrasing
        - Doesn't scale: 20 tools = 20+ conditions
        - Not intelligent: can't handle ambiguous queries

        Args:
            query (str): The raw user query.

        Returns:
            str: The name of the tool to use (e.g., "calculator").
        """
        # Build the list of available tools for the prompt
        tool_names = list(self.tools.keys())
        tool_list = "\n".join(f"- {name}" for name in tool_names)

        # This prompt is carefully designed for precision.
        # Notice: we ask for ONLY the tool name, nothing else.
        # This is PROMPT ENGINEERING — crafting prompts for reliability.
        decision_prompt = f"""You are the routing system for an AI agent called SmartAssist.

Your ONLY job is to select the most appropriate tool for the user's query.

Available tools:
{tool_list}

Tool descriptions:
- calculator: Use for any mathematical calculation, arithmetic, or numerical computation
- summarizer: Use for summarizing, condensing, or explaining a piece of text
- search: Use for factual questions, looking up information, or general knowledge queries

User query: "{query}"

Instructions:
1. Analyze the user's intent carefully
2. Select exactly ONE tool from the list above
3. Respond with ONLY the tool name — nothing else, no punctuation, no explanation

Tool selection:"""

        # Get the LLM's decision
        raw_decision = self.llm.complete(decision_prompt, max_tokens=20)

        # Clean up the response — LLMs sometimes add extra whitespace or punctuation
        cleaned = raw_decision.strip().lower().rstrip(".")

        # Validate: is the chosen tool actually in our registry?
        if cleaned in self.tools:
            return cleaned

        # Fallback: try to find a partial match
        for tool_name in tool_names:
            if tool_name in cleaned:
                return tool_name

        # Last resort: default to search if we can't determine the tool
        print(f"[Agent Warning] Unrecognized tool '{cleaned}'. Defaulting to 'search'.")
        return "search"

    def run(self, query: str) -> str:
        """
        The main execution pipeline: decide → execute → return.

        This method ties everything together. It is the public
        interface that main.py calls. All complexity is hidden here.

        Args:
            query (str): The raw user query.

        Returns:
            str: The formatted result to display to the user.
        """
        if not query.strip():
            return "❌ Please enter a valid query."

        # Step 1: Decide which tool to use (via LLM)
        print(f"\n[🤖 Agent thinking... selecting tool]", flush=True)
        tool_name = self.decide_tool(query)

        # Step 2: Retrieve the tool from our registry
        tool = self.tools[tool_name]
        print(f"[🔧 Running: {tool.__class__.__name__}]", flush=True)

        # Step 3: Execute the tool with the original query
        # THIS IS POLYMORPHISM IN ACTION:
        # We call the same method (execute) on different objects,
        # and each one does something completely different.
        try:
            result = tool.execute(query)
            return result
        except Exception as e:
            return (
                f"❌ An error occurred while running the {tool_name} tool:\n"
                f"   {type(e).__name__}: {str(e)}"
            )
```

> 🟢 **[BEGINNER NOTE]** — Dictionary Comprehension `{tool.name: tool for tool in tools}`
> This is a shorthand for building a dictionary in one line. It's equivalent to:
> ```python
> tool_dict = {}
> for tool in tools:
>     tool_dict[tool.name] = tool
> ```
> The result: `{"calculator": <CalculatorTool>, "summarizer": <TextSummarizerTool>, ...}`

> 🟢 **[BEGINNER NOTE]** — Why call `flush=True` on print?
> When Python prints inside a loop, it sometimes buffers output (waits and prints multiple things at once). `flush=True` forces it to display immediately — important for showing "thinking..." messages in real time.

---

## 🖥️ Step 7 — Build the CLI: `main.py`

**File:** `main.py`

This is what the user runs. It assembles all the components together and starts the interactive loop.

```python
# main.py

"""
SmartAssist — Modular AI Agent
================================
Entry point for the CLI interface.

Run with: python main.py
"""

from llm.client import LLMClient
from tools.calculator import CalculatorTool
from tools.summarizer import TextSummarizerTool
from tools.search import WebSearchTool
from agent import Agent


def display_banner():
    """Print a styled welcome banner."""
    print("\n" + "=" * 60)
    print("         SmartAssist — Your Personal AI Agent")
    print("=" * 60)
    print("  Tools available: calculator | summarizer | search")
    print("  Type 'help' for example queries, 'exit' to quit")
    print("=" * 60)


def display_help():
    """Show example queries to the user."""
    print("\n📖 Example queries:")
    print("  • calculate 25 * 18 + 100")
    print("  • summarize this: [paste a paragraph here]")
    print("  • search: what is machine learning?")
    print("  • what is 1000 / 4?")
    print("  • look up: Python programming language")
    print()


def display_result(result: str):
    """Format and display the agent's result."""
    print("\n" + "─" * 60)
    print(result)
    print("─" * 60 + "\n")


def main():
    """
    Main function — sets up the agent and runs the CLI loop.

    This function demonstrates DEPENDENCY INJECTION:
    We create all components here and inject them where needed.
    Nothing creates its own dependencies internally.
    """

    display_banner()

    # ── Step 1: Initialize the LLM Client ──────────────────────
    # This will fail with a clear error if the API key is missing
    try:
        llm_client = LLMClient()
        print("\n[✅ LLM Client connected]")
    except EnvironmentError as e:
        print(f"\n[❌ Setup Error]\n{e}")
        return

    # ── Step 2: Initialize the Tools ───────────────────────────
    # Note: TextSummarizerTool needs the llm_client (dependency injection)
    # The others are self-contained.
    tools = [
        CalculatorTool(),
        TextSummarizerTool(llm_client=llm_client),
        WebSearchTool(),
    ]

    # ── Step 3: Initialize the Agent with tools and LLM ────────
    agent = Agent(tools=tools, llm_client=llm_client)

    print("\n[✅ SmartAssist is ready! Start typing your query.]\n")

    # ── Step 4: The Main Interaction Loop ──────────────────────
    while True:
        try:
            # Get user input
            user_input = input("You: ").strip()

            # Handle special commands
            if not user_input:
                continue

            if user_input.lower() in ("exit", "quit", "q"):
                print("\n👋 Goodbye! SmartAssist is shutting down.\n")
                break

            if user_input.lower() == "help":
                display_help()
                continue

            # Run the agent on the user's query
            result = agent.run(user_input)

            # Display the result
            display_result(result)

        except KeyboardInterrupt:
            # Graceful exit on Ctrl+C
            print("\n\n👋 Interrupted. Goodbye!\n")
            break
        except Exception as e:
            print(f"\n[Unexpected Error] {type(e).__name__}: {e}")
            print("Please try a different query.\n")


if __name__ == "__main__":
    main()
```

> 🟢 **[BEGINNER NOTE]** — What is `if __name__ == "__main__"`?
> When Python runs a file directly (e.g., `python main.py`), it sets the special variable `__name__` to `"__main__"`. When a file is imported by another file, `__name__` is set to the module's name instead. This check ensures `main()` only runs when you execute the file directly — not when it's imported as a module by someone else's code.

---

## ▶️ Step 8 — Run Your Agent

```bash
# From inside the smartassist/ directory:
python main.py
```

**Expected output:**

```
============================================================
         SmartAssist — Your Personal AI Agent
============================================================
  Tools available: calculator | summarizer | search
  Type 'help' for example queries, 'exit' to quit
============================================================
[Agent] Initialized with tools: ['calculator', 'summarizer', 'search']

[✅ LLM Client connected]
[✅ SmartAssist is ready! Start typing your query.]

You: calculate 15 * 23

[🤖 Agent thinking... selecting tool]
[🔧 Running: CalculatorTool]

────────────────────────────────────────────────────────────
🧮 Expression: 15 * 23
   Result: 345
────────────────────────────────────────────────────────────

You: exit

👋 Goodbye! SmartAssist is shutting down.
```

---

## ✅ Verification Checklist

Before submitting, make sure you can answer **yes** to every item:

### Core Functionality
- [ ] `python main.py` runs without errors
- [ ] Calculator correctly handles expressions like `15 * 23 + 7`
- [ ] Summarizer returns a meaningful summary when given a long paragraph
- [ ] Search returns results (mock or real) for a question like "what is Python?"
- [ ] The agent selects the correct tool automatically (not via if-else)
- [ ] Typing `exit` cleanly ends the program

### Code Quality
- [ ] All three tools inherit from `BaseTool`
- [ ] No tool logic lives in `agent.py` or `main.py` (separation of concerns)
- [ ] `LLMClient` is the **only** file that imports `anthropic`
- [ ] The `.env` file is in `.gitignore` and not committed to Git
- [ ] Every class and every public method has a docstring

### Understanding Check (Be ready to explain this)
- [ ] Can you explain what **polymorphism** means using your own code as an example?
- [ ] Can you explain why we use **composition** in the Agent class?
- [ ] What would happen if you removed `BaseTool` entirely?
- [ ] Why is the LLM better than `if-else` for tool selection?

---

## 🚀 Stretch Goals — For Those Moving Faster

These are **entirely optional**. Complete the core project first.

---

### Stretch Goal 1: Conversation Memory

Give the Agent a memory of previous queries so it has context across turns.

**In `agent.py`:**

```python
class Agent:
    def __init__(self, tools, llm_client):
        self.llm = llm_client
        self.tools = {tool.name: tool for tool in tools}
        self.memory: list[dict] = []  # ← Add this

    def run(self, query: str) -> str:
        # ... existing code ...

        # After getting the result, store it in memory
        self.memory.append({
            "query": query,
            "tool_used": tool_name,
            "result": result
        })

        # Keep only the last 5 interactions (rolling window)
        if len(self.memory) > 5:
            self.memory.pop(0)

        return result

    def _build_context(self) -> str:
        """Format memory into a context string for prompts."""
        if not self.memory:
            return "No previous context."
        lines = []
        for i, mem in enumerate(self.memory, 1):
            lines.append(f"{i}. Query: {mem['query'][:50]}... → Tool: {mem['tool_used']}")
        return "\n".join(lines)
```

Then include `self._build_context()` in your `decide_tool` prompt.

---

### Stretch Goal 2: Async Execution

Make your LLM calls non-blocking using Python's `asyncio`. This matters when you want to run multiple API calls in parallel.

```python
# llm/client_async.py

import asyncio
import anthropic


class AsyncLLMClient:
    """Asynchronous version of the LLM client."""

    def __init__(self):
        self.client = anthropic.AsyncAnthropic()
        self.model = "claude-3-5-haiku-20241022"

    async def complete(self, prompt: str) -> str:
        """Async version of complete() — uses await."""
        response = await self.client.messages.create(
            model=self.model,
            max_tokens=1024,
            messages=[{"role": "user", "content": prompt}]
        )
        return response.content[0].text.strip()
```

> 🟢 **[BEGINNER NOTE]** — What is `async/await`?
> Normal functions run **synchronously** — the program pauses and waits for each one to finish. `async` functions run **asynchronously** — they can be paused mid-execution, letting other code run while waiting (e.g., for an API response). `await` is how you tell Python "pause here and wait for this async operation."

---

### Stretch Goal 3: Tool Registry with Factory Pattern

Instead of instantiating tools manually in `main.py`, create a registry that builds tools on demand.

```python
# tools/registry.py

from tools.calculator import CalculatorTool
from tools.summarizer import TextSummarizerTool
from tools.search import WebSearchTool


class ToolRegistry:
    """
    A Factory that creates and manages tool instances.

    The Factory Pattern separates object CREATION from object USAGE.
    Code that needs a tool asks the registry for it — it doesn't
    create the tool itself.
    """

    def __init__(self, llm_client):
        self._llm = llm_client
        self._registry: dict = {}
        self._register_defaults()

    def _register_defaults(self):
        """Register all built-in tools."""
        self.register("calculator", CalculatorTool())
        self.register("summarizer", TextSummarizerTool(self._llm))
        self.register("search", WebSearchTool())

    def register(self, name: str, tool):
        """Add a new tool to the registry."""
        self._registry[name] = tool
        print(f"[Registry] Tool registered: '{name}'")

    def get_all(self) -> list:
        """Return all registered tools as a list."""
        return list(self._registry.values())

    def get(self, name: str):
        """Retrieve a specific tool by name."""
        return self._registry.get(name)
```

Then in `main.py`:
```python
from tools.registry import ToolRegistry

registry = ToolRegistry(llm_client=llm_client)
agent = Agent(tools=registry.get_all(), llm_client=llm_client)
```

---

### Stretch Goal 4: Structured Error Handling Layer

Create custom exception classes and a centralized error handler.

```python
# errors.py

class SmartAssistError(Exception):
    """Base exception for all SmartAssist errors."""
    pass

class ToolNotFoundError(SmartAssistError):
    """Raised when the agent selects a non-existent tool."""
    def __init__(self, tool_name: str):
        super().__init__(f"Tool '{tool_name}' is not registered.")
        self.tool_name = tool_name

class LLMConnectionError(SmartAssistError):
    """Raised when the LLM API cannot be reached."""
    pass

class ToolExecutionError(SmartAssistError):
    """Raised when a tool fails during execution."""
    def __init__(self, tool_name: str, original_error: Exception):
        super().__init__(
            f"Tool '{tool_name}' failed: {original_error}"
        )
        self.tool_name = tool_name
        self.original = original_error
```

---

## 🧠 Key Concepts Reference Card

| Concept | What It Means | Where You Used It |
|---|---|---|
| **Inheritance** | A class extends another class, getting its properties | `CalculatorTool(BaseTool)` |
| **Polymorphism** | Same method name, different behavior per class | `tool.execute()` on any tool |
| **Composition** | A class *contains* other objects to gain functionality | `Agent` has tools and `llm_client` |
| **Encapsulation** | Hiding internal details behind a clean interface | `agent.run()` hides all complexity |
| **Abstraction** | Defining *what* without specifying *how* | `BaseTool.execute()` |
| **Dependency Injection** | Passing dependencies in from outside | `TextSummarizerTool(llm_client=...)` |
| **Factory Pattern** | Centralizing object creation | `ToolRegistry` |
| **Prompt Engineering** | Crafting precise prompts for reliable LLM output | `decide_tool()` prompt |

---

## 🐛 Common Issues & Fixes

| Problem | Likely Cause | Fix |
|---|---|---|
| `ANTHROPIC_API_KEY not found` | `.env` file missing or not loaded | Check `.env` exists, has no spaces around `=`, and `load_dotenv()` is called |
| `ModuleNotFoundError: tools` | Running from wrong directory | Make sure you run `python main.py` from inside the `smartassist/` folder |
| `ModuleNotFoundError: anthropic` | Dependencies not installed | Run `pip install -r requirements.txt` |
| Agent always picks "search" | LLM not returning clean tool name | Check the `decide_tool` prompt; add print of `raw_decision` to debug |
| Calculator returns wrong result | Expression extraction regex issue | Print `expression` inside `_extract_expression` to debug |
| `__init__.py` not found | Missing package init files | Make sure both `tools/__init__.py` and `llm/__init__.py` exist (even if empty) |

---

## 📤 Submission Instructions

1. **Initialize a Git repository** in your project folder:
   ```bash
   git init
   git add .
   git commit -m "Initial SmartAssist implementation"
   ```

2. **Push to GitHub** (create a new public repository on github.com first):
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/smartassist.git
   git push -u origin main
   ```

3. **Confirm your `.env` is NOT in the repository** (check GitHub in browser)

4. **Submit the GitHub repository URL** to your instructor

---

## 💡 Final Note to Students

What you have built is not a toy. This architecture — an agent with a tool registry, LLM-powered routing, and a clean separation of concerns — is structurally very close to how real AI agent frameworks like **LangChain**, **AutoGPT**, and **Claude's tool-use feature** actually work.

The difference between those production systems and yours is mostly:
- More tools
- Better error handling
- Streaming responses
- Authentication layers
- Better memory systems

But the **core architecture**? You just built it. That's not nothing.

---

*SmartAssist Project — Python Advanced Practical | Good luck and have fun building!*