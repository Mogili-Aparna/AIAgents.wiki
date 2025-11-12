# 🧩 Prompt Engineering vs Context Engineering

| Aspect | **Prompt Engineering** | **Context Engineering** |
|:--|:--|:--|
| **Definition** | Crafting and structuring the *input text* (prompt) you send to the model to get the best possible output. | Designing *what information and data* the model sees at each step — dynamically controlling its **context window**. |
| **Goal** | Get better answers through clearer instructions and examples. | Help the agent *reason and plan* effectively by feeding it only the *most relevant context* each time. |
| **Where it’s used** | In **LLM apps or chatbots** (static prompts). | In **AI agents** (dynamic, multi-step systems). |
| **Analogy** | Talking smartly to the model. | Managing what the model “remembers” and “pays attention to.” |
| **Example use** | “You are a helpful assistant. Always reply politely.” | “Before answering, retrieve the customer’s last 3 orders and current ticket.” |
| **Responsibility** | Human (you write and tune prompts). | Agent (it selects, filters, or constructs its own context). |
| **Typical tools** | Templates, few-shot examples, roles, system messages. | Memory modules, vector databases, tool outputs, retrieved documents. |
| **Core question** | “How do I phrase the question?” | “What background info should the model see right now?” |
| **Challenge** | Ambiguity in instruction wording. | Relevance filtering and context-window limits. |
| **Output** | A single response. | An adaptive plan or sequence of actions. |

---

## 💡 1. Prompt Engineering in Action
A classic prompt-engineered call looks like this:
```text
System: You are a travel agent.
User: Find me the best flight from Paris to Rome next Monday.
```
You tune tone, structure, and instructions — but the model **sees everything** you send.

---

## 🧠 2. Context Engineering in Action
An *agent* dynamically builds its context before each reasoning step.

Example:
```text
Goal: Organize team travel
Step 1: Retrieve team list → adds it to context
Step 2: Retrieve meeting dates → adds to context
Step 3: Query flights between required cities → adds latest flight data
Step 4: Summarize → produce itinerary
```

Here, the “prompt” at Step 4 isn’t fixed.  
It’s **constructed** by the orchestration layer using:
- Task goal  
- Outputs from previous tools  
- Relevant memory or retrieved documents  

That orchestration = **context engineering**.

---

## 🔁 3. Relationship Between the Two

You can think of it like this:
```
Prompt Engineering → micro level (how you talk)
Context Engineering → macro level (what you talk *with*)
```

Or:
> Prompt engineering = improving communication  
> Context engineering = improving comprehension

---

## 🚀 4. In Agent Terms

| Component | What It Does |
|------------|--------------|
| **Prompt engineering** | Defines *persona*, tone, and reasoning pattern in system prompts. |
| **Context engineering** | Feeds task-specific info (memory, retrieved docs, API results) into each agent loop step. |
| **Together** | They make reasoning both *reliable* and *relevant*. |

---

## 🧩 5. Visual Summary

```
               ┌──────────────────────┐
               │     PROMPT           │
               │ "You are a helpful   │
               │  AI travel agent..." │
               └────────┬─────────────┘
                        │
                        ▼
           ┌────────────────────────────┐
           │ CONTEXT ENGINEERING        │
           │  - Adds mission goal       │
           │  - Adds memory (previous)  │
           │  - Adds retrieved info     │
           │  - Adds tool results       │
           └────────┬───────────────────┘
                    │
                    ▼
           ┌────────────────────────────┐
           │    FINAL PROMPT TO MODEL   │
           │ (merged prompt + context)  │
           └────────────────────────────┘
```

---

## ⚙️ 6. Quick Example from White Paper (Level 2 Agent)
> “Find a good coffee shop halfway between two addresses.”

- A **prompt-engineered** approach would hardcode steps like:  
  “You are a helpful assistant. Use maps to find midpoint, then search coffee shops nearby.”

- A **context-engineered** Level 2 agent does this dynamically:  
  1. Retrieves coordinates for both addresses.  
  2. Calculates midpoint.  
  3. Adds those coordinates to its **context**.  
  4. Queries a “Places API” using that new context.  
  5. Returns only relevant cafes.

That adaptive use of intermediate results is **context engineering**.

---

### 🧠 TL;DR

| Term | Core Idea | Used By |
|------|------------|---------|
| **Prompt Engineering** | Write better instructions | Humans |
| **Context Engineering** | Manage relevant info flow | Agents |

> 🗣️ Prompt engineering makes models *speak smarter*.  
> 🧠 Context engineering makes agents *think smarter*.

---
## 🧠 Code Example — Prompt Engineering vs Context Engineering

### 🧩 1. Prompt Engineering (Static Prompt)
```python
from some_llm_library import LLM

llm = LLM(model="gemini-1.5-pro")

### 👇 Static, hand-crafted prompt
prompt = """
You are a helpful travel assistant.
Plan a 1-day itinerary for Hyderabad.
Include breakfast, sightseeing, lunch, and shopping spots.
Be concise and friendly.
"""

response = llm.generate(prompt)
print(response)
```

🧠 **What’s happening:**  
- The LLM sees *only the text you wrote*.  
- You control tone and format through wording.  
- It has no dynamic context — it “guesses” from general knowledge.  

📦 **Good for:**  
- Chatbots, summaries, static tasks.  
- When all info is known beforehand.

---

### 🧠 2. Context Engineering (Dynamic Prompt Assembly)
```python
from some_llm_library import LLM, Tool, Orchestrator

llm = LLM(model="gemini-1.5-pro")

# 🔧 Define tools
def get_weather(city):
    return "Sunny, 27°C"

def get_events(city, date):
    return ["Charminar heritage walk", "Street food tour"]

def get_transport_info(city):
    return "Best to use metro or auto-rickshaw."

# 🧩 Orchestration layer dynamically builds context
mission = "Plan a 1-day itinerary for Hyderabad tomorrow."

# Step 1: Gather contextual info
weather = get_weather("Hyderabad")
events = get_events("Hyderabad", "tomorrow")
transport = get_transport_info("Hyderabad")

# Step 2: Construct contextual prompt automatically
context = f"""
Mission: {mission}
Weather: {weather}
Local Events: {', '.join(events)}
Transport Tips: {transport}
"""

# Step 3: Merge static prompt + dynamic context
prompt = f"""
You are a local travel planner AI.
Use the following real-time information to plan.

{context}

Output:
- Morning plan
- Afternoon plan
- Evening plan
"""

# Step 4: Call LLM
response = llm.generate(prompt)
print(response)
```

🧠 **What’s happening:**
- The agent *builds* the prompt each time based on current context (weather, events, etc.).  
- You’re not re-writing the prompt manually — the orchestration layer handles it.  
- This is **context engineering**: deciding *what* info to inject, *not just how to phrase it*.

📦 **Good for:**
- Agents that react to the world.  
- Real-time, multi-step, or tool-based reasoning.  
- Anything using RAG or APIs.

---

## 🔍 Difference in Practice

| Feature | Prompt Engineering | Context Engineering |
|----------|-------------------|---------------------|
| Input | Fixed | Dynamic |
| Control | You (manual) | Agent (automatic) |
| Example | “Plan trip for Hyderabad.” | “Plan trip using today’s weather + events.” |
| Flexibility | Low | High |
| Used In | Chatbots | Agents, RAG systems |

---

💡 **Key takeaway:**
> - **Prompt Engineering** = how you *speak* to the model.  
> - **Context Engineering** = what *information* the model *sees* before it speaks.

---

## ⚙️ BONUS: ReAct-Style Agent Loop (Dynamic Context in Action)

This extends Context Engineering into a full **agent loop**:
the agent reasons, acts (calls tools), observes, and thinks again —
until it achieves its goal.

---

```python
# === Imports (conceptual) ===
from some_llm_library import LLM

llm = LLM(model="gemini-1.5-pro")

# === Define available tools ===
def get_weather(city):
    print("[TOOL] Getting weather...")
    return "Sunny, 27°C"

def get_events(city, date):
    print("[TOOL] Fetching local events...")
    return ["Charminar heritage walk", "Street food tour"]

def get_transport_info(city):
    print("[TOOL] Getting transport info...")
    return "Metro and autos are best."

# === Define mission ===
goal = "Plan a 1-day itinerary for Hyderabad tomorrow."

# === Initialize context ===
context = {
    "goal": goal,
    "weather": None,
    "events": None,
    "transport": None
}

# === REACT LOOP ===
for step in range(5):
    # Step 1: Reason (decide what to do next)
    thought = llm.generate(f"""
You are an AI travel assistant.
Current info: {context}
What should you do next to achieve the goal?
Think step by step and respond in this format:
Thought: ...
Action: <tool_name>(arguments)
""")

    print(f"\n🧠 {thought}")

    # Step 2: Parse out the chosen action
    if "get_weather" in thought:
        result = get_weather("Hyderabad")
        context["weather"] = result
        observation = f"Weather: {result}"
    elif "get_events" in thought:
        result = get_events("Hyderabad", "tomorrow")
        context["events"] = result
        observation = f"Events: {result}"
    elif "get_transport_info" in thought:
        result = get_transport_info("Hyderabad")
        context["transport"] = result
        observation = f"Transport: {result}"
    else:
        observation = "No more actions needed."

    print(f"👀 Observation: {observation}")

    # Step 3: Reflect (update context and reason again)
    llm_response = llm.generate(f"""
You are finishing your plan for a 1-day Hyderabad itinerary.
Here is the gathered information: {context}.
Now summarize and produce the final itinerary.
""")

    if "No more actions" in observation:
        break

# === Final Output ===
print("\n🎯 Final Itinerary:")
print(llm_response)
```

---

### 🧩 How It Works

1. **Thought:** The model decides what’s missing (e.g., “I need weather info”).  
2. **Action:** It calls a tool (`get_weather()`).  
3. **Observation:** The result goes back into context.  
4. **Loop:** It reasons again using the updated context.  
5. **Finish:** When no more actions are needed, it summarizes.

---

### 💡 Key Insight

| Concept | How It’s Used Here |
|----------|--------------------|
| **Prompt Engineering** | Fixed structure for reasoning format (`Thought` → `Action`) |
| **Context Engineering** | Dynamic injection of up-to-date info each loop |
| **ReAct Framework** | Combined cycle: Reason → Act → Observe → Reflect |

---

> 🧠 The magic: ReAct turns *static context engineering* into a *self-correcting reasoning process* —  
> the agent decides what info it needs, fetches it, and thinks again.

---

### 🪄 TL;DR:
**Prompt engineering** = how you talk to the model.  
**Context engineering** = what info it sees.  
**ReAct** = the agent doing both *automatically in a loop*.


