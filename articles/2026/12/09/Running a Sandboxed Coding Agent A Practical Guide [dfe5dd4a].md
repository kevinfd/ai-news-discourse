---
id: "dfe5dd4a2f93582b"
title: "Running a Sandboxed Coding Agent: A Practical Guide"
url: "https://kdnuggets.com/running-a-sandboxed-coding-agent-a-practical-guide"
link: "https://kdnuggets.com/running-a-sandboxed-coding-agent-a-practical-guide"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-09T15:00:54Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Vinod Chugani"]
language: "en"
summary: "How to safely execute AI-generated code using E2B’s isolated microVM environment, from setup to a working agent loop."
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "models & research", "chips & infrastructure"]
content_source: "fulltext"
word_count: 1778
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/kdn-chugani-running-sandboxed-coding-agent-practical-guide-feature.png"
discussion_url: null
score: null
comments: null
community: null
---

# Running a Sandboxed Coding Agent: A Practical Guide

KDnuggets · Vinod Chugani · 2026-12-09

Running a Sandboxed Coding Agent: A Practical Guide
How to safely execute AI-generated code using E2B’s isolated microVM environment, from setup to a working agent loop.
Coding agents are becoming a standard part of the machine learning engineer's toolkit. Give a large language model (LLM) the ability to write and execute code, and you get a system that can analyze data, debug its own output, and iterate toward a solution without you having to intervene at every step.
That capability comes with an obvious problem. AI-generated code runs in your environment, with access to your filesystem, your network, and your credentials. A hallucinated rm -rf, a runaway loop, or a confused file path can cause real damage. The fix is to limit where the agent runs code, not what code it can write.
That's what a sandboxed coding agent gives you. The agent writes and executes code inside an isolated environment, completely separate from your host machine. It can install packages, read and write files, run commands, and hit the network, all within a contained boundary. When the session ends, the sandbox disappears with it.
This guide walks through building one using E2B, a platform built specifically for running AI-generated code in secure cloud microVMs. By the end, you'll have a working agent loop that generates Python code, executes it safely, reads the output, and iterates based on the results.
Step 1: Understanding the Sandboxing Problem
Before writing any code, it's worth being precise about what you're protecting against.
When an LLM generates and executes code, three categories of risk emerge. The first is destructive actions: an agent that can write to disk can also delete files, overwrite configuration, or corrupt data. The second is resource exhaustion: poorly scoped agent loops can spin up infinite processes, consume all available memory, or max out the CPU. The third is data exposure: an agent with network access and no isolation could exfiltrate environment variables or credentials.
Naive approaches include running code in a subprocess, using Python's exec() with restricted globals, or mounting a temporary directory. Each has gaps. Subprocesses share the host process space. exec() restrictions are bypassable. Temporary directories don't constrain CPU, memory, or network.
A proper sandbox operates at the infrastructure level: a separate operating system environment with its own process tree, filesystem, and network namespace, provisioned fresh for each session and destroyed afterward.
E2B provides this through cloud microVMs. Each sandbox is a full Linux environment, isolated at the hardware level, that boots in under two seconds and accepts code execution via API. The agent never touches your machine.
Step 2: Setting Up E2B
Start by installing the E2B code interpreter package and setting your API keys. You can get a free E2B API key at e2b.dev.
pip install e2b-code-interpreter anthropic
export E2B_API_KEY=e2b_your_key_here
export ANTHROPIC_API_KEY=your_anthropic_key_here
Before wiring up the agent, verify that the sandbox boots and executes code:
from e2b_code_interpreter import Sandbox
with Sandbox.create() as sandbox:
    result = sandbox.run_code("print('Sandbox is live')")
    print("".join(result.logs.stdout))
This creates a fresh microVM, runs a print statement inside it, returns the output, and tears the sandbox down cleanly. The with block handles the lifecycle automatically. If you see Sandbox is live in your terminal, you're good to go.
One thing worth understanding before moving on: E2B's execution result has two distinct output channels. result.logs.stdout captures anything written by print() or other stdout calls. result.text captures the return value of the final bare expression, the same way a Jupyter cell displays a value. Getting this wrong is the most common source of silent failures when integrating with an agent loop, so the examples throughout this guide use each channel for the right purpose.
Also keep in mind: the sandbox is stateful within a session. Variables, imports, and installed packages persist across run_code calls within the same Sandbox instance. That matters for the agent loop you'll build next, since the agent might define a function in one step and call it in another.
Step 3: Defining the Agent's Tools
The agent needs two things: a way to generate code and a way to execute it. The execution tool is what connects the LLM to the sandbox. Using Anthropic's tool use API, you define a run_python tool that the model can call whenever it wants to run code.
tools = [
    {
        "name": "run_python",
        "description": "Execute Python code in a secure sandbox and return stdout, stderr, and any errors.",
        "input_schema": {
            "type": "object",
            "properties": {
                "code": {
                    "type": "string",
                    "description": "The Python code to execute."
                }
            },
            "required": ["code"]
        }
    }
]
This schema tells the model what the tool does and what input it expects. The model decides when to call it and what code to pass. Your job is to intercept that call, forward the code to the sandbox, and return the result.
Step 4: Building the Agent Loop
The agent loop is the core of a coding agent. The model generates a response, potentially calling a tool. You execute the tool, return the result, and the model generates the next response based on what it learned. This continues until the model produces a final answer without calling any tools.
Here's the full implementation:
import anthropic
from e2b_code_interpreter import Sandbox
client = anthropic.Anthropic()
def run_agent(user_prompt: str) -> str:
    messages = [{"role": "user", "content": user_prompt}]
    with Sandbox.create() as sandbox:
        while True:
            response = client.messages.create(
                model="claude-opus-4-5",
                max_tokens=4096,
                tools=tools,
                messages=messages
            )
            if response.stop_reason == "end_turn":
                for block in response.content:
                    if hasattr(block, "text"):
                        return block.text
            tool_uses = [b for b in response.content if b.type == "tool_use"]
            if not tool_uses:
                break
            messages.append({"role": "assistant", "content": response.content})
            tool_results = []
            for tool_use in tool_uses:
                result = sandbox.run_code(tool_use.input["code"])
                output = format_result(result)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": tool_use.id,
                    "content": output
                })
            messages.append({"role": "user", "content": tool_results})
    return "Agent loop completed."
Output formatting is handled by a dedicated helper that captures all four output channels:
def format_result(result) -> str:
    parts = []
    if result.logs.stdout:
        parts.append("".join(result.logs.stdout))
    if result.logs.stderr:
        parts.append("Stderr: " + "".join(result.logs.stderr))
    if result.text:
        parts.append(result.text)
    if result.error:
        parts.append(
            f"Error: {result.error.name}: {result.error.value}"
            f"\n{result.error.traceback}"
        )
    return "\n".join(parts) or "No output"
Each channel catches something different. If the agent writes print("accuracy: 0.95"), that goes to logs.stdout. Deprecation warnings and non-fatal messages go to logs.stderr and would otherwise be silently dropped. If the agent writes a bare expression like model.score(X_test, y_test), that goes to result.text. If the code throws, that's an ExecutionError object on result.error with .name, .value, and .traceback attributes. Sending the raw object to the model would produce an unhelpful representation, so formatting all four channels into a single string means the model always gets readable, complete feedback regardless of how the code is written.
Note that the sandbox is instantiated once at the top of the with block and reused across every iteration. If you created a new sandbox per tool call, the agent would lose all context between steps. A variable assigned in step one would be undefined in step two.
Step 5: Handling Errors and Iteration
One of the most valuable things about a sandboxed coding agent is its ability to recover from errors. When code fails inside the sandbox, the error comes back as text rather than crashing the host process. The model can read the traceback and try again.
Error recovery is where the agent earns its keep. Add a system prompt that encourages this behavior:
system_prompt = """You are a Python coding agent. When a task requires computation,
write and execute Python code using the run_python tool. If your code produces an
error, read the traceback carefully and fix it. Keep iterating until you produce
a correct result. Only give your final answer after confirming the code works."""
Then pass it to the client.messages.create() call inside run_agent:
response = client.messages.create(
    model="claude-opus-4-5",
    max_tokens=4096,
    system=system_prompt,
    tools=tools,
    messages=messages
)
With this in place, test it against something that's likely to require iteration:
result = run_agent(
    "Load the iris dataset using sklearn, fit a logistic regression model, "
    "and print the accuracy on the test set. Use an 80/20 train-test split "
    "with random_state=42."
)
print(result)
The agent will install scikit-learn if needed, write the code, execute it in the sandbox, and return the accuracy. If anything goes wrong, it reads the error and adjusts. All of this happens inside the isolated microVM.
Step 6: Scoping What the Sandbox Can Do
E2B sandboxes have internet access by default, which is useful for installing packages but worth being deliberate about in production. The timeout parameter controls the total lifetime of a sandbox before E2B automatically shuts it down. This prevents abandoned sessions from holding resources:
with Sandbox.create(timeout=120) as sandbox:
    # Sandbox is destroyed after 120 seconds of total lifetime
    result = sandbox.run_code("import time; time.sleep(200)")
For agents that shouldn't access the internet at all, E2B supports custom templates where you pre-install packages and disable outbound network access. The sandbox has everything it needs at boot, with no runtime dependencies.
You can also write files into the sandbox before the agent runs. This is useful for giving it data to work with:
with Sandbox.create() as sandbox:
    with open("local_data.csv", "rb") as file:
        sandbox.files.write("data.csv", file)
    result = sandbox.run_code(
        "import pandas as pd; df = pd.read_csv('data.csv'); print(df.shape)"
    )
    print("".join(result.logs.stdout))
This keeps your local data local. The file is copied into the sandbox rather than giving the agent a path to your actual filesystem.
Recommended Resources
- E2B Documentation — the official reference for sandbox configuration, templates, and SDK methods
- E2B Cookbook — working examples with different LLMs and frameworks
- Anthropic Tool Use Guide — complete reference for defining and handling tool calls
- DeepLearning.AI: Building Coding Agents with Tool Execution — a short course co-created with E2B covering safe execution environments in depth
Final Thoughts
A sandboxed coding agent is a practical pattern you can ship. The isolation is real: a full Linux environment that boots in under two seconds, persists state across a session, and disappears cleanly when you're done. The core loop is straightforward once the infrastructure is in place. Give the model a tool, execute the code in isolation, return the result, repeat.
The natural next step is adding more tools alongside run_python: file reading, shell commands, web search, or API calls. Each additional tool expands what the agent can accomplish while keeping everything contained inside the sandbox boundary.
 
Vinod Chugani is an AI and data science educator who bridges the gap between emerging AI technologies and practical application for working professionals. His focus areas include agentic AI, machine learning applications, and automation workflows. Through his work as a technical mentor and instructor, Vinod has supported data professionals through skill development and career transitions. He brings analytical expertise from quantitative finance to his hands-on teaching approach. His content emphasizes actionable strategies and frameworks that professionals can apply immediately.
