---
id: "0a2586816d198b23"
title: "The Key to AI-Driven Business Transformation: It’s Not Which Model You Choose, but Whether You Can Trust the Model"
url: "https://note.com/uipathjapan/n/n20b40fd89610?hl=en"
link: "https://note.com/uipathjapan/n/n20b40fd89610?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-11-30T23:23:00Z"
published_date: "2026-11-30"
collected_at: "2026-12-01T13:06:57Z"
authors: ["UiPath Japan"]
language: "en"
summary: "UiPath receives inquiries from many companies stating, \"We are moving forward with adopting AI agents, but we remain stuck at the PoC (Proof of Concept) stage and cannot bring them into actual production operations."
tags: []
orgs: ["Anthropic"]
topics: ["agents & coding", "models & research", "robotics & autonomy"]
content_source: "fulltext"
word_count: 1766
paywalled: false
image: "/th?id=ONUT.BSLAIYIQUoc61Bn0ImO7vw&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# The Key to AI-Driven Business Transformation: It’s Not Which Model You Choose, but Whether You Can Trust the Model

note · UiPath Japan · 2026-11-30

The Key to AI-Driven Business Transformation: It’s Not Which Model You Choose, but Whether You Can Trust the Model
UiPath receives inquiries from many companies stating, "We are moving forward with adopting AI agents, but we remain stuck at the PoC (Proof of Concept) stage and cannot bring them into actual production operations." To break through the boundaries of PoCs, we convey that "business context" and "trust architecture" are vital. Three key leaders across marketing and product domains discuss why business context and designing for trust are essential, as well as the value of the latest platform that supports them.
Why Business Operations Cannot Be Wholly Entrusted to AI
Michael Atalla, CMO at UiPath, points out that the fundamental reason AI struggles to be applied to production operations is that "AI models have no way of knowing how the business runs, where humans should intervene, or what policies exist." That is why he emphasizes that the most difficult challenge companies face is "not the choice of AI models, but the lack of business process context."
Business process context is scattered across various places, such as Slack threads, spreadsheets, documents on SharePoint, meeting recordings, and the minds of employees. An AI model cannot grasp the human judgment and rationales that have accumulated over many years and remain scattered in disparate locations.
Ken Natsume, Head of Marketing, cites the issue of "trust" as another factor preventing the production deployment of AI agents.
"An AI agent being 'able to execute' tasks is not the same as being 'safe to entrust' with those tasks. Even if task execution is verified during a PoC, as long as anxieties remain such as 'Will it run without errors in production?' or 'What do we do if an issue arises?', you cannot move forward into production operations. This 'anxiety' is a 'uniquely human emotion' held by those who carry responsibility for the work."
Natsume explains that a state where AI is "safe to entrust" does not emerge automatically in proportion to improvements in AI model performance; rather, it is built through architectural design. Specifically, this includes "access controls," "incorporating human checks and judgments," "visualization to fulfill transparency and accountability," and "mechanisms to ensure business continuity even if an issue occurs." He points out that market interest among companies is also shifting from the development of individual AI agents to how to manage and govern a large number of agents enterprise-wide, making an AI agent platform strategically indispensable for that purpose.
The Role of the "Cartographer": Consolidating and Visualizing Business Knowledge Scattered Across the Enterprise
To support production deployment of AI, UiPath has introduced a new approach called the "Map of Work" to help AI "understand" business operations. Regarding this map, Michael explains, "It gathers, defines, and structures the unstructured information scattered across organizations and inside people's heads. Because all people, AI, and robots can work based on the same map, it enables everyone to share a common understanding of how business processes operate."
This map is a "living artifact" that continuously evolves alongside changes in the business, and its specific contents primarily consist of three components: (1) "Structured Knowledge," (2) "Experienced Operator Knowledge," and (3) the "Decision Ledger."
Component (1) consists of three elements: "Case Plans," which define the flow of work from start to finish; "Business Policies and Rules," which specify approval requirements, thresholds, and the like; and the "Business Ontology," which describes business objects such as customers, purchase orders, and invoices along with their relationships. Component (2) corresponds to unwritten business practices, conventions, and examples that exist inside the minds of seasoned experts. And Component (3) records the rationales behind all the judgments humans have made to date.
As personnel to draw and maintain this map, UiPath proposes that organizations establish a new role called the "Cartographer." As a tool to support them, the company has also released "UiPath Cartographer." Michael states that the ideal profile for a Cartographer is "a business analyst who thoroughly understands their company's business and can bridge the gap between business units and technical teams." UiPath Cartographer automatically transforms tacit knowledge into explicit knowledge—ranging from general operational knowledge to exception handling and specific customer responses—through documents, interviews, and human interactions, acting as "a copilot-like presence that elevates the Cartographer's role" (Michael).
Using UiPath Cartographer, "UiPath for Coding Agents" integrates with coding agent products such as "Claude Code" and "Codex" to rapidly develop automation mechanisms including AI agents and robots. The developed AI agents and robots run on the orchestration tool "UiPath Maestro" to automatically execute business operations.
The outcomes of human work, such as exception handling and decision-making, are recorded in the "Decision Ledger." Specialized agents suggest improvements to business rules and prompts based on those records, and the Cartographer reviews and applies them to the map. Running this cycle establishes a workflow for continuous business improvement.
Maps and the "Foundation" Bring Business Orchestration to Life
Michael strongly underscores the importance of Maestro in bridging gaps, noting, "Anyone can quickly spin up an AI agent or a robot. What is difficult is bridging the gaps between tasks. That is because it is within those gaps that wait times, rework, and exception handling occur." Without a dedicated platform like Maestro, those gaps inevitably have to be bridged manually.
By adopting an orchestration foundation, organizations can see at a glance who is progressing which task and how far along it is, what tasks have been completed, and what tasks remain unfinished; if processing halts midway, it can be detected based on SLAs (Service Level Agreements) or exception rules. Furthermore, it enables control so that the process determines what needs to be done next according to predefined policies, rather than AI agents making decisions arbitrarily.
Natsume also explains the importance of business orchestration, which leverages an orchestration foundation to combine humans, AI, and automation according to their respective strengths, dividing labor across processes.
"Rule-based automation handles routine work, AI agents propose the next actions based on reasoning, and humans take on tasks with heavy accountability for outcomes. Rather than leaving everything to AI, allocating tasks to the areas each excels at delivers benefits in time and cost savings as well as reliability."
Maestro is currently evolving into two product lines: 'Maestro Orchestrate,' which controls complex, dynamic processes over long periods, and 'Maestro Automate,' which builds task automation using AI agents and API integrations. The former includes the following three capabilities:
● Capabilities using BPMN (Business Process Model and Notation): Design and execute structured processes with predefined steps
● 'Maestro Flow': Allows even those unfamiliar with BPMN to intuitively build business workflows combining developer-oriented orchestration, agents, APIs, and automation using a code-first approach. It also integrates seamlessly with coding agents
● 'Maestro Case': Handles exception-heavy processes where steps change based on the judgment of personnel. It determines the next steps through rules or AI agent evaluations, executing reliably toward the ultimate goal
Designing a State of 'Readiness to Delegate' and Progressively Advancing Autonomy
However, maps and foundations alone cannot bring operations to a state where it is safe to delegate work to AI agents. How, then, do we reach a point where we can confidently delegate to AI? According to Natsume, because AI agents operate on reasoning, they carry the risk of unexpected behaviors even during regular operations when not under attack, making 'guardrails' to control their actions essential.
However, controls based on AI model training or system prompts remain merely non-enforceable 'probabilistic guardrails,' making it critical to establish mechanisms 'outside' the agent. UiPath's 'Tool Guardrails' feature can block processing or escalate tasks to request approval from a responsible person when tool execution inputs or outputs exceed defined thresholds.
On top of that, it is important to design operations based on the 'human-in-the-loop' philosophy, embedding human reviews and approvals directly into workflows. When deciding whether a specific task should be allocated to a human or AI, Natsume recommends evaluating it from the perspectives of 'risk' and 'reversibility' (whether the action can be undone).
"Tasks with minimal impact on overall operations, such as scheduling or data lookups, can be delegated entirely to AI. For tasks that have a high impact but are reversible—such as contract or pricing modifications—humans approve them prior to execution, and AI carries them out. On the other hand, tasks with high impact and irreversibility, such as financial transactions, should be handled by humans. That is one way to draw the line," says Natsume.
However, Natsume advises, "Since it is not realistic for humans to review everything executed by AI, we recommend an approach that gradually raises the level of automation and autonomy. For example, humans can check all cases initially, transition to checking only exceptions as the AI's accuracy improves, and eventually conduct post-execution reviews via audit logs once the AI matures."
The Push Toward Automation and Autonomy Reaches the Testing Domain
The approach of progressively advancing autonomy while building trust in AI is also being put into practice in the software testing domain. Gerd Weishaar, Senior Vice President of Test Solutions, points out, "While AI is dramatically accelerating development speed, testing has been unable to keep pace, leading to a decline in software quality."
UiPath provides solutions for software testing such as 46 ready-to-use agents (Autopilot), 'Agent Builder' for creating custom agents, and 'Test Orchestration' for combining agents. Utilizing these to autonomously run connected 'loops' between agents is the test automation framework known as the 'Dark Test Factory.'
Regarding the Dark Test Factory, Gerd advises, "The name originates from Japanese factories in the 1980s and 1990s that operated unmanned with the lights turned off. However, there is no need to jump straight into a black box. Start by keeping the lights on to learn, automate loops one by one while building trust, and ultimately aim for governed autonomy."
In the Dark Test Factory, comprehensive control is made possible via a 'Control Tower' where humans maintain oversight—routing regulatory changes to human approval, setting levels of autonomy, managing budgets, and establishing policies. Currently, around 50 companies plan to adopt this system, with implementation already underway at seven companies.
For UiPath, which has long delivered enterprise-grade platforms and quality assurance capabilities while leading the agentic testing space, Gerd remarks, "Adding advanced automation mechanisms through the Dark Test Factory is a natural progression. Moving forward, software testing is bound to shift from 'something run by humans' to 'something that runs itself.' Using the time saved to focus on work that only humans can do and boost productivity is the ideal corporate posture we at UiPath envision."
"FUSION Tokyo On-Demand"
Session videos from FUSION Tokyo can be viewed here (advance registration required)
