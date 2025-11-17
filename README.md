 https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph
 
an AI agent that handles customer support emails:

* Read incoming customer emails
* Classify them by urgency and topic
* Search relevant documentation to answer questions
* Draft appropriate responses
* Escalate complex issues to human agents
* Schedule follow-ups when needed

Example scenarios to handle:

* Simple product question: “How do I reset my password?”
* Bug report: “The export feature crashes when I select PDF format”
* Urgent billing issue: “I was charged twice for my subscription!”
* Feature request: “Can you add dark mode to the mobile app?”
* Complex technical issue: “Our API integration fails intermittently with 504 errors”

To implement an agent in LangGraph, you will usually follow the same five steps:

# Step 1: Map out your workflow as discrete steps

分析每一步做什么，画流程图

图略，每步解释如下：
* Read Email: Extract and parse the email content
* Classify Intent: Use an LLM to categorize urgency and topic, then route to appropriate action
* Doc Search: Query your knowledge base for relevant information
* Bug Track: Create or update issue in tracking system
* Draft Reply: Generate an appropriate response
* Human Review: Escalate to human agent for approval or handling
* Send Reply: Dispatch the email response

# Step 2: Identify what each step needs to do.
这部分挺重要
https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph#step-2:-identify-what-each-step-needs-to-do
分析每一步需要什么类型的资源，通常有：
* LLM Steps
* Data Steps
* Action Steps（调用外部API之类的）
* User input Steps

# Step 3: Design your state.
State is the shared memory accessible to all nodes in your agent. Think of it as the notebook your agent uses to keep track of everything it learns and decides as it works through the process.

# Step 4: Build your nodes
Now we implement each step as a function. A node in LangGraph is just a Python function that takes the current state and returns updates to it.

定义四类错误 和 各自的策略：
* 可重试的事务错误
* 可重试的LLM执行错误
* 可由用户参与修复的错误
* 非预期错误

# Step 5: Write it together
将节点都放进图中