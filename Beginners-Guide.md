# NAFS-4 for Beginners: A Friendly Guide

Welcome to **NAFS-4**! If you're new to AI agents or Rust programming, this guide is for you. We'll explain what NAFS-4 is, how it works, and how you can use it—no Ph.D. required.

---

## 1. What is NAFS-4?

Imagine building a robot brain. You wouldn't want it to think hard about *everything* (like how to walk) or react instantly to *everything* (like a complex math problem). You'd want it to have different "modes" of thinking.

**NAFS-4** is a framework that gives AI agents **4 specific ways to think**, just like humans:

1.  **System 1 (Instinct):** Fast, automatic reactions. (Like catching a falling pen).
2.  **System 2 (Reasoning):** Slow, careful thinking. (Like solving a puzzle).
3.  **System 3 (Memory & Self):** Remembering who it is and what it learned.
4.  **System 4 (Evolution):** Learning from mistakes and getting better over time.

---

## 2. The Four "Brains" Explained

### System 1: The Fast Brain (Instinct)
This part handles things the agent knows perfectly. It's super fast.
*   **Example:** If you say "Hello", it instantly replies "Hi there!" without needing to "think."
*   **Why use it?** It saves time and energy for simple tasks.

### System 2: The Thinking Brain (Reasoning)
This part handles hard problems. It makes a plan, checks facts, and maybe uses a big AI model (like GPT-4) to help.
*   **Example:** "Plan a 3-day trip to Paris." System 2 will break this down: "Day 1: Arrival...", "Day 2: Museum...", etc.
*   **Why use it?** For tasks that require logic and planning.

### System 3: The Memory Brain (Meta-Cognition)
This keeps track of the agent's identity ("I am a helpful assistant") and remembers past interactions.
*   **Example:** If you told it your name yesterday, System 3 remembers it today.
*   **Why use it?** So the agent feels like a continuous personality, not a blank slate every time.

### System 4: The Learning Brain (Evolution)
This is the coolest part. If the agent fails at something, System 4 analyzes *why* and updates the agent's instructions so it doesn't fail next time.
*   **Example:** The agent failed to answer a math question. System 4 updates the rules: "Next time, use a calculator tool for math."
*   **Why use it?** The agent gets smarter automatically!

---

## 3. How Do You Talk to It?

You have three easy ways to use NAFS-4:

### A. The Command Line (CLI)
Like typing commands in a terminal. Good for testing.
```bash
# Create a new agent named "MyBot"
nafs agent create MyBot

# Ask it a question
nafs agent query MyBot "What is the capital of France?"
```

### B. The Web API
Good if you want to build a website or app that talks to the agent.
*   You send a message to a URL (like `http://localhost:3000/agent/query`).
*   The agent sends back the answer.

### C. Python (For Data Science/AI)
If you know Python, you can use NAFS-4 directly in your scripts.
```python
from pynafs import Agent

# Create an agent
my_agent = Agent(name="Helper")

# Ask a question
answer = my_agent.query_sync("Help me write a poem")
print(answer)
```

---

## 4. Getting Started (Step-by-Step)

### Step 1: Install
(We assume you have Rust installed. If not, [get it here](https://rustup.rs/).)
```bash
git clone https://github.com/your-org/nafs-4.git
cd nafs-4
cargo build --release
```

### Step 2: Run the Server
This starts the "brain" of the system.
```bash
cargo run --release -p nafs-api
```

### Step 3: Create Your First Agent
Open a new terminal window and type:
```bash
# Install the CLI tool
cargo install --path nafs-cli

# Create an agent
nafs agent create my_first_agent
```

### Step 4: Chat!
```bash
nafs agent query my_first_agent "Hello! Who are you?"
```

---

## 5. Frequently Asked Questions (Beginner Edition)

**Q: Do I need to be an expert programmer?**
A: No! If you can run a few commands in a terminal, you can use the basic features.

**Q: Is it expensive to run?**
A: The framework itself is free and runs on your computer. If you connect it to paid AI models (like GPT-4), that might cost money, but NAFS-4 works to minimize those costs.

**Q: Can it remember things forever?**
A: Yes, it saves its memory to files on your computer, so it remembers even after you restart it.

**Q: What if the agent makes a mistake?**
A: That's where **System 4** comes in! It will analyze the mistake and try to fix its own instructions for next time.

---

## 6. Glossary

*   **Agent:** An individual AI character you create.
*   **Orchestrator:** The "manager" program that keeps track of all your agents.
*   **Cognitive Architecture:** The fancy term for how the 4 brains work together.
*   **Evolution:** The process of the agent updating its own code/prompts to improve.

---

**Ready to try?** Go to [Installation](#4-getting-started-step-by-step) and build your first agent!
