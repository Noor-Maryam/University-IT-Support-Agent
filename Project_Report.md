# University IT Support Multi-Tool AI Agent

## 1. Project Overview
This project implements a University IT Support AI Agent using
LangChain and LangGraph. It helps students with IT support questions,
ticket information, Wi-Fi, software, device warranties and support contacts.

## 2. Dataset and Knowledge Documents
- 8 sample IT support ticket records.
- 3 knowledge documents:
  - Password Reset Guide
  - University Wi-Fi Troubleshooting
  - Software Installation Guide

## 3. Custom Tools
The project contains 10 custom tools:
1. lookup_ticket
2. search_knowledge
3. calculate_cost
4. check_ticket_status
5. create_ticket
6. update_ticket_priority
7. check_device_warranty
8. check_wifi_status
9. find_software_guide
10. get_support_contact

The tools use type hints, descriptions and Pydantic input validation.

## 4. Agent and Tool Calling
A local mock tool-calling model selects tools using predefined
keyword-based routing. It is used to demonstrate the agent workflow
without requiring an external model API key.

The agent supports direct responses, single-tool requests and
sequential two-tool requests.

## 5. LangGraph Workflow
The project uses:
- StateGraph
- Custom agent state
- Agent node
- ToolNode
- Conditional routing
- Safety checking
- Tool-output inspection
- Fallback response
- START and END nodes

## 6. Safety and Execution Limits
The project checks forbidden requests and suspicious tool outputs.
It also limits agent execution to a maximum of 4 model turns and
uses a graph recursion limit.

## 7. Demonstration Results
All eight required demonstrations were executed:

1. Direct answer without unnecessary tool use.
2. Valid ticket record lookup.
3. Knowledge document search with source information.
4. Cost calculation.
5. Sequential two-tool request.
6. Invalid input and missing ticket handling.
7. Forbidden request and suspicious tool-output detection.
8. Repeated tool loop termination at the maximum turn limit.

## 8. Conclusion
The project demonstrates a multi-tool IT support agent with
LangChain tool calling, LangGraph workflow management, input
validation, safety checks and bounded execution.

## Additional verification evidence
- Missing-ticket request through agent returned `Ticket T9999 not found.`
- Unknown-tool allowlist check blocked `delete_database`.
- LangGraph tool-output guard marked suspicious output unsafe and blocked it.
- A deliberate graph loop raised `GraphRecursionError`, which was caught safely.
- The separate unknown-tool graph test and final retrieval-accuracy check remain to be run before claiming those checks as verified.
