---
id: "e3010305ce6fedaa"
title: "The kill switch that AI forgot: refactoring an agent that kept retrying after it should have stopped"
url: "https://thenewstack.io/ai-agent-kill-switch"
link: "https://thenewstack.io/ai-agent-kill-switch"
source: "The New Stack"
domain: "thenewstack.io"
source_type: "tech_press"
collector: "rss"
date: "2026-12-22T15:30:00Z"
published_date: "2026-12-22"
collected_at: "2026-12-23T13:03:53Z"
authors: ["Oladimeji Sowole"]
language: "en"
summary: "AI-assisted development often produces retry logic that looks resilient on the surface while quietly bypassing the limits meant to control an agent. In this article, I demonstrate how to expose this failure mode, refactor the execution loop, and test whether your kill switch actually works. \n\n An agent that retries a failed request looks reassuring in a code review. The code catches the…"
tags: ["AI Agents", "AI Engineering", "Python", "sponsor-andela", "sponsored-post-contributed"]
orgs: []
topics: ["agents & coding", "business & funding"]
content_source: "summary"
word_count: 1642
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The kill switch that AI forgot: refactoring an agent that kept retrying after it should have stopped

The New Stack · Oladimeji Sowole · 2026-12-22

AI-assisted development often produces retry logic that looks resilient on the surface while quietly bypassing the limits meant to control an agent. In this article, I demonstrate how to expose this failure mode, refactor the execution loop, and test whether your kill switch actually works. 

 An agent that retries a failed request looks reassuring in a code review. The code catches the exception, schedules the next attempt, and keeps the workflow moving. 

 What happens, however, when the failure isn’t temporary? 

 Suppose an agent attempts to call a restricted tool. The system denies the request, so the agent retries. After several attempts, it stops—only for the orchestrator to start a new invocation complete with a fresh execution budget. 

 The agent has not recovered; it found a way around its own stopping conditions. 

 “The agent has not recovered; it found a way around its own stopping conditions.” 

 This scenario illustrates the architectural debt that AI-assisted development can introduce. Each function looks reasonable in isolation: the retry handler catches exceptions, the budget class counts operations, and the orchestrator restarts interrupted work. The flaw emerges when these components interact. 

 For an agent handling consequential operations, a retry is a policy decision, not merely an exception-handling technique. 

 Step 1: Expose the bug hiding inside a reasonable retry loop 

 Consider this simplified Python implementation: 

Python
def run_agent(call_tool, max_retries=3):
 for attempt in range(max_retries):
 try:
 return call_tool()
 except Exception:
 if attempt == max_retries - 1:
 raise

 This loop is short and readable, yet it fails under several critical conditions. A network timeout might justify another attempt, whereas a permission denial or an exhausted execution budget should not. The broad except Exception clause treats all three as equivalent. 

 Now consider an orchestrator that creates a new budget each time it invokes the agent: 

Python

def invoke_agent(call_tool):
 budget = {"calls": 0, "limit": 5}
 budget["calls"] += 1
 return run_agent(call_tool)

 The retry loop does not enforce this budget, and the counter disappears once the invocation ends. Recreating the budget on each attempt lets a broader workflow exceed its intended limit. 

 These two flaws reinforce each other: indiscriminate retries drive up resource consumption, while ephemeral counters make that consumption impossible to constrain. Fixing this requires changing the execution contract, not adding another try/except block. 

 Step 2: Define failure semantics 

 Before refactoring the loop, classify the outcomes your system must distinguish: 

 Failure Required behavior Temporary service timeout Retry within remaining limits Permission denied Block immediately Execution budget exhausted Stop and escalate Unexpected application error Record failure; do not blindly retry 

 This matrix establishes what the system is permitted to do—far more valuable than a generic instruction to “improve error handling.” 

 To enforce these rules in code, define three explicit exception types: 

Python

class TransientToolError(Exception):
 pass

class AuthorizationDenied(Exception):
 pass

class BudgetExceeded(Exception):
 pass

 A production tool adapter should translate known transport errors into TransientToolError . Permission checks should raise AuthorizationDenied , while the budget controller raises BudgetExceeded . Unknown exceptions must remain distinct; otherwise, a programming defect can masquerade as a temporary infrastructure issue. 

 Step 3: Make the execution budget survive the workflow 

 The budget must belong to the overarching workflow rather than an individual invocation. Python’s dataclasses module provides a clean way to represent this state without external dependencies: 

Python

from dataclasses import dataclass

@dataclass
class ExecutionBudget:
 max_calls: int
 calls: int = 0

 def consume(self) -> None:
 if self.calls >= self.max_calls:
 raise BudgetExceeded("Tool-call budget exhausted")
 self.calls += 1

 Where you instantiate this object matters most. Create it once at the workflow boundary, then pass that exact instance into all subsequent invocations. Every attempted tool call consumes one unit; once the counter hits the limit, the budget raises an exception before another tool operation can begin. 

 While this example tracks tool calls, a production implementation may require independent ceilings for model requests, token usage, elapsed time, and monetary cost. Furthermore, for concurrent or distributed agents, you must update the counter atomically in shared storage. An in-memory Python object works only when access stays within a single execution context. 

 Step 4: Replace blind retries with bounded recovery 

 Next, refactor the execution function to enforce these boundaries: 

Python
import logging
from typing import Callable, TypeVar

T = TypeVar("T")
logger = logging.getLogger(__name__)

def execute_tool(
 tool: Callable[[], T],
 budget: ExecutionBudget,
 *,
 max_attempts: int = 3,
) -> T:
 if max_attempts < 1:
 raise ValueError("max_attempts must be positive")

 for attempt in range(1, max_attempts + 1):
 budget.consume()

 try:
 return tool()
 except AuthorizationDenied:
 logger.warning("Tool operation denied; not retrying")
 raise
 except TransientToolError:
 logger.warning("Transient failure on attempt %d", attempt)
 if attempt == max_attempts:
 raise

 raise RuntimeError("Unreachable state in execute_tool")

 Notice the structural shifts here: 

 The function checks the execution budget before every tool call. 

 Permission denials terminate execution immediately. 

 Only explicitly classified transient errors qualify for a retry. 

 Unexpected exceptions propagate upward instead of triggering blind retries. 

 The function also replaces an ambiguous retry counter with max_attempts . Three attempts mean three total calls, not an initial call followed by three retries. 

 Note: This snippet omits backoff delays to keep the failure-handling logic clear. Production retry policies should include bounded exponential backoff, jitter, and an overall deadline. Retrying state-changing operations also requires safeguards like idempotency keys. 

 Step 5: Give the orchestrator an explicit stopping decision 

 Catching exceptions inside the tool runner solves only half the problem; the orchestrator must understand why execution ended. A reliable outcome contract requires four explicit states: completed , blocked , escalated , and failed . 

[ Invoke Tool ]
 │
 ├──► Success ──────────────────────► "completed"
 │
 ├──► AuthorizationDenied ──────────► "blocked" (No retry)
 │
 ├──► BudgetExceeded ───────────────► "escalated" (Human review)
 │
 ├──► TransientToolError ──► [ Retries left & budget available? ]
 │ │
 │ ┌─────────┴─────────┐
 │ Yes No
 │ │ │
 │ ▼ ▼
 │ [ Retry Tool ] "escalated"
 │
 └──► Unexpected Exception ─────────► "failed" (Log & halt)

 Conceptual execution architecture: Only transient failures enter the retry path, and every attempt draws from the original budget. 

 The orchestration function can express these outcomes directly: 

Python
def run_workflow(
 tool: Callable[[], T],
 budget: ExecutionBudget,
) -> str:
 try:
 execute_tool(tool, budget)
 return "completed"

 except AuthorizationDenied:
 return "blocked"

 except BudgetExceeded:
 logger.error("Execution budget exhausted; human review required")
 return "escalated"

 except TransientToolError:
 logger.error("Retry limit reached; human review required")
 return "escalated"

 except Exception:
 logger.exception("Unexpected agent failure")
 return "failed"

 These distinctions matter operationally. A blocked request requires updated permissions or an alternative authorized action. An exhausted budget requires human judgment on whether to allocate more resources, and an unexpected failure demands engineering investigation. None of these scenarios should automatically restart with a fresh budget. 

 Step 6: Test the stopping conditions, not just the happy path 

 Conventional happy-path tests will miss this class of architectural defect. Effective tests deliberately force the agent to fail. 

 Python’s standard unittest.mock library supports deterministic failure injection via side_effect , letting us simulate these conditions without calling live models or external services. Assuming the preceding classes and functions live in agent_kill_switch.py , we can verify the contract like this: 

Python
import unittest
from unittest.mock import Mock

from agent_kill_switch import (
 AuthorizationDenied,
 ExecutionBudget,
 TransientToolError,
 run_workflow,
)

class KillSwitchTests(unittest.TestCase):

 def test_permission_denial_never_retries(self):
 tool = Mock(side_effect=AuthorizationDenied("Forbidden"))
 budget = ExecutionBudget(max_calls=5)

 result = run_workflow(tool, budget)

 self.assertEqual(result, "blocked")
 self.assertEqual(tool.call_count, 1)

 def test_budget_survives_invocations(self):
 tool = Mock(side_effect=TransientToolError("Timeout"))
 budget = ExecutionBudget(max_calls=4)

 self.assertEqual(run_workflow(tool, budget), "escalated")
 self.assertEqual(run_workflow(tool, budget), "escalated")

 self.assertEqual(tool.call_count, 4)
 self.assertEqual(budget.calls, 4)

 def test_transient_failure_can_recover(self):
 tool = Mock(
 side_effect=[
 TransientToolError("Timeout"),
 "OK",
 ]
 )
 budget = ExecutionBudget(max_calls=3)

 self.assertEqual(run_workflow(tool, budget), "completed")
 self.assertEqual(tool.call_count, 2)

if __name__ == "__main__":
 unittest.main()

 The second test is especially critical. The first invocation consumes three calls; the second receives the same budget instance and can execute only one more call before escalating. If the orchestrator recreated the budget, that invariant would break. 

 Step 7: Establish a measurable quality baseline 

 Judge your refactoring by observable behavior, not cleaner syntax. For this controlled example, the expected test outcomes are: 

 Test scenario Expected tool calls Final outcome Permission denied 1 Blocked Repeated timeouts (budget of 4 across two invocations) 4 total Escalated One timeout followed by success 2 Completed 

 While these represent deterministic unit test expectations rather than production benchmarks, a broader engineering audit should track cumulative token consumption, unnecessary tool invocations, time spent retrying, and the accuracy of termination reasons. 

 Keep one architectural limitation in mind: an in-memory budget cannot survive a process restart. Durable agents must persist budget state alongside the workflow, and concurrent workers require atomic state updates. Likewise, the trusted orchestration layer—not system prompts asking the language model to stop—must enforce the budget. The model can decide what action to take next, but it must never decide whether its own execution ceiling still applies. 

 Step 8: Look for bugs between the functions 

 AI-assisted coding makes it easy to generate components that look sound in isolation, but it rarely guarantees they share assumptions about authority, state, and failure. A retry handler can be right about timeouts and wrong about permissions. A budget class can count accurately and still fail if every invocation instantiates a new one. An orchestrator can recover from errors while repeatedly bypassing its own safeguards. 

 That is why the most valuable code review question isn’t simply, “Does this work?” It is: “Under what conditions must this code refuse to continue?” 

 “Until engineers can prove when an agent stops, why it stops, and that those limits survive the entire workflow, the system isn’t ready for autonomous execution.” 

 For AI agents , knowing how to stop is part of correctness. Until engineers can prove when an agent stops, why it stops, and that those limits survive the entire workflow, the system isn’t ready for autonomous execution. Your kill switch should never depend on the agent remembering to use it. 

 Running the code 

 To verify these tests locally, save the implementation as agent_kill_switch.py and the test suite as test_agent_kill_switch.py in the same directory, then run: 

Bash

python -m unittest -v test_agent_kill_switch.py

 The post The kill switch that AI forgot: refactoring an agent that kept retrying after it should have stopped appeared first on The New Stack .
