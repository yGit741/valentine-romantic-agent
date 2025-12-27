---
name: "Implementation Plan: Valentin Romantic Agent MVP"
overview: ""
todos:
  - id: setup-repo
    content: Create repo skeleton with mcp_server, agent, frontend, infra folders and base Python/Streamlit dependencies.
    status: pending
  - id: design-persona
    content: Write persona and system prompt for Valentin in agent/persona_prompt.md and integrate via prompting helpers.
    status: pending
    dependencies:
      - setup-repo
  - id: build-mcp-server-core
    content: Implement fastmcp server skeleton in mcp_server/main.py and config handling in mcp_server/config.py.
    status: pending
    dependencies:
      - setup-repo
  - id: implement-calendar-and-todo-tools
    content: Add Outlook/Google calendar and Microsoft To Do MCP tools under mcp_server/tools/.
    status: pending
    dependencies:
      - build-mcp-server-core
  - id: implement-movie-and-yelp-tools
    content: Add movie showtime and Yelp restaurant MCP tools under mcp_server/tools/.
    status: pending
    dependencies:
      - build-mcp-server-core
  - id: setup-bedrock-agentcore
    content: Configure Bedrock AgentCore agent, load Valentin persona prompt, and enable session memory.
    status: pending
    dependencies:
      - design-persona
  - id: implement-mcp-bridge
    content: Implement agent/mcp_bridge.py and configure AgentCore Action Group to call MCP tools via this bridge.
    status: pending
    dependencies:
      - build-mcp-server-core
      - setup-bedrock-agentcore
  - id: build-streamlit-ui
    content: Implement frontend/app.py chat UI and wire it to Bedrock AgentCore.
    status: pending
    dependencies:
      - setup-bedrock-agentcore
  - id: containerize-and-deploy
    content: Create Dockerfiles and deploy MCP server, Agent bridge, and Streamlit app to chosen cloud targets.
    status: pending
    dependencies:
      - implement-mcp-bridge
      - build-streamlit-ui
---

# Implementation Plan: Valentin Romantic Agent MVP

## Overview

Valentin will be a Bedrock-powered romantic assistant with MCP-backed tools, orchestrated via AgentCore, and exposed through a simple Streamlit chat UI. This plan walks from persona and prompts, through MCP server and tools, to AgentCore wiring, Streamlit, and deployment.

```mermaid
flowchart LR
  user[User] --> streamlit[StreamlitApp]
  streamlit --> bedrockAgent[BedrockAgentCore]
  bedrockAgent --> mcpBridge[AgentAction_Lambda]
  mcpBridge --> mcpServer[MCPServer_fastmcp]
  mcpServer --> calendars[Calendar_Tools]
  mcpServer --> tasks[Todo_Tools]
  mcpServer --> movies[Movie_API_Tool]
  mcpServer --> restaurants[Yelp_Tool]
```

---

## Phase 0: Prerequisites & Repo Skeleton

- **Create repo structure**
- Top-level layout:
    - [`mcp_server/`](mcp_server/) – fastmcp server and tools.
    - [`agent/`](agent/) – Bedrock AgentCore integration, Lambda-style bridge code.
    - [`frontend/`](frontend/) – Streamlit app.
    - [`infra/`](infra/) – Dockerfiles, deployment manifests, IaC if needed.
- Add base config files:
    - [`pyproject.toml`](pyproject.toml) or [`requirements.txt`](requirements.txt) listing `fastmcp`, `boto3`/`botocore`, `requests`, `streamlit`, and relevant API clients.
    - `.env.example` documenting required secrets (AWS, Microsoft, Google, Movie API, Yelp).
- **Set up AWS & external apps** (can be iterative, but plan them early)
- Ensure Bedrock access with Claude 3.5 Sonnet, and AgentCore enabled.
- Register applications/credentials for Microsoft Graph (Outlook + To Do), Google Calendar, Movie API (TMDB/MovieGlu), and Yelp.

---

## Phase 1: Visual Identity & Persona

- **Logo & assets**
- Create/export the "gentleman with rose" icon at multiple sizes.
- Save as `assets/logo.png` and `assets/favicon.ico` for reuse in Streamlit and deployment.
- **System prompt for Valentin**
- Add [`agent/persona_prompt.md`](agent/persona_prompt.md) containing:
    - Role: sophisticated, sexy, elegant English gentleman, always respectful and proactive.
    - Duties: planning dates, managing calendars, suggesting gifts, remembering partner details.
    - Style guide: romantic vocabulary, voice, do/don't list (e.g., no explicit content, no medical/financial advice).
    - Tool-usage guidelines: when to check calendars, when to propose movies/restaurants, when to ask clarifying questions.
- **Prompt template for runtime**
- In [`agent/prompting.py`](agent/prompting.py), define helper functions:
    - `build_system_prompt()` – loads `persona_prompt.md` and appends tool and safety instructions.
    - `build_user_prompt(context)` – formats chat history and any structured context (e.g., known partner name, city).

---

## Phase 2: MCP Server & Tools (fastmcp)

### 2.1 MCP Server Skeleton

- **Core server entrypoint**
- Create [`mcp_server/main.py`](mcp_server/main.py) with a `fastmcp` server instance, registering tool modules for calendars, tasks, movies, and restaurants.
- Expose the MCP server via stdio for local development, and via HTTP/SSE (using `fastmcp` patterns) for remote access if supported.
- **Configuration & secrets**
- Add [`mcp_server/config.py`](mcp_server/config.py) to read config from environment (API keys, OAuth client IDs, base URLs).
- Decide on a minimal config schema (e.g., `Settings` dataclass or Pydantic model) and centralize validation here.

### 2.2 Calendar Tools (Outlook & Google)

- **Calendar abstraction layer**
- Create [`mcp_server/tools/calendars/base.py`](mcp_server/tools/calendars/base.py) defining a provider-agnostic interface, e.g., `CalendarClient` with methods like `list_events`, `create_event`, `find_free_slots`.
- **Microsoft Graph implementation**
- Implement [`mcp_server/tools/calendars/ms_graph.py`](mcp_server/tools/calendars/ms_graph.py) using Microsoft Graph API:
    - OAuth token acquisition (client credentials or auth code, depending on MVP scope).
    - Methods for reading/writing events to Outlook calendars.
- **Google Calendar implementation**
- Implement [`mcp_server/tools/calendars/google_calendar.py`](mcp_server/tools/calendars/google_calendar.py):
    - Use Google Calendar API client or raw HTTP via `googleapis` endpoints.
    - Same methods as base `CalendarClient` for parity.
- **MCP-exposed tools**
- In [`mcp_server/tools/calendars/tools.py`](mcp_server/tools/calendars/tools.py), register MCP tools such as:
    - `get_calendar_summary(provider, days_ahead)` – high-level, date-focused view.
    - `schedule_date_event(provider, title, start_time, duration, location)`.
    - `find_next_free_evening(provider, min_hours)`.

### 2.3 Microsoft To Do Integration

- **To Do client**
- Implement [`mcp_server/tools/todo/ms_todo_client.py`](mcp_server/tools/todo/ms_todo_client.py) using Microsoft Graph To Do endpoints.
- **MCP To-Do tools**
- In [`mcp_server/tools/todo/tools.py`](mcp_server/tools/todo/tools.py), define tools:
    - `list_romantic_tasks(list_name)` – pulls tasks from a specified list.
    - `create_task(list_name, title, due_date, notes)` – allows Valentin to create reminders.

### 2.4 Movie API Integration

- **API client**
- Create [`mcp_server/tools/movies/movie_client.py`](mcp_server/tools/movies/movie_client.py) for TMDB/MovieGlu:
    - Functions for `search_movies`, `get_showtimes(location, time_window)`.
- **MCP movie tools**
- In [`mcp_server/tools/movies/tools.py`](mcp_server/tools/movies/tools.py), expose tools:
    - `suggest_movie_night(location, date, genre_preferences)` – returns curated options.

### 2.5 Yelp Integration

- **Yelp client**
- Implement [`mcp_server/tools/restaurants/yelp_client.py`](mcp_server/tools/restaurants/yelp_client.py):
    - Handle search, ratings, price filters, and reservation links if available.
- **MCP restaurant tools**
- In [`mcp_server/tools/restaurants/tools.py`](mcp_server/tools/restaurants/tools.py), define tools:
    - `find_date_restaurants(location, price_level, cuisine, vibe)` – emphasize romantic places.

### 2.6 Local Testing of MCP Server

- **CLI harness**
- Add [`mcp_server/dev_client.py`](mcp_server/dev_client.py) using the `modelcontextprotocol` Python client (or similar) to:
    - Connect to the fastmcp server.
    - Call each tool with sample inputs.
    - Verify outputs are clean, well-structured JSON with human-friendly descriptions for the LLM.

---

## Phase 3: Bedrock AgentCore & MCP Bridge

### 3.1 AgentCore Definition

- **Agent configuration**
- In the Bedrock console (or IaC in [`infra/bedrock_agent.yaml`](infra/bedrock_agent.yaml)):
    - Create an Agent using Claude 3.5 Sonnet.
    - Load the `persona_prompt.md` text into the Agent system prompt.
    - Enable session memory and configure keys for user-specific attributes (e.g., partner name, home city).

### 3.2 Action Group & Lambda Bridge

- **Bridge function code**
- Implement [`agent/mcp_bridge.py`](agent/mcp_bridge.py) as a Lambda-style handler that:
    - Receives AgentCore action invocations with tool name and parameters.
    - Maps them to MCP tool calls using a Python MCP client against your MCP server (HTTP or stdio over a sidecar, depending on deployment).
    - Normalizes and returns results in the format AgentCore expects.
- **Action Group configuration**
- Define an Action Group (via console or IaC) pointing to this bridge Lambda, with actions corresponding 1:1 to MCP tool functions:
    - Example actions: `CheckCalendar`, `ScheduleDate`, `ListRomanticTasks`, `SuggestMovieNight`, `FindRestaurants`.
    - Ensure action parameters mirror MCP tool signatures, with clear descriptions.
- **Python function for automatic tool use (immediate next step)**
- Within `mcp_bridge.py`, design a function like `call_mcp_tool(tool_name, arguments)` that:
    - Resolves the correct MCP tool.
    - Calls the MCP server and handles timeouts/retries.
    - Logs and sanitizes outputs before returning to AgentCore.

### 3.3 Memory & Context

- **Session memory design**
- Configure AgentCore to store structured fields in session memory (e.g., `partner_name`, `anniversary_date`, `preferred_cuisine`).
- Update `persona_prompt.md` and `prompting.py` so Valentin leverages these memories naturally in replies.
- **Stateful front-end support**
- Decide how the Streamlit app passes a stable `user_id` / `session_id` so AgentCore can link chats to memories.

---

## Phase 4: Streamlit Frontend

### 4.1 Basic Chat UI

- **Streamlit app skeleton**
- Create [`frontend/app.py`](frontend/app.py) with:
    - Sidebar branding using `assets/logo.png` and a short Valentin tagline.
    - Main chat area using `st.chat_message` or similar APIs.
    - Input box and send button; support pressing Enter to send.
- **Conversation state**
- Use `st.session_state` to store chat history and a stable session identifier.
- Display assistant and user messages with appropriate styling (Valentin’s responses styled more elegantly).

### 4.2 Backend wiring to Bedrock AgentCore

- **Bedrock client helpers**
- In [`frontend/bedrock_client.py`](frontend/bedrock_client.py), implement:
    - `invoke_agentcore(agent_id, session_id, messages)` – wraps the Bedrock AgentCore invocation/streaming API.
- **Handling streaming responses**
- Use Streamlit’s streaming support to display Valentin’s responses incrementally for a more "alive" feel.
- **Error handling & fallbacks**
- Handle timeouts or AgentCore errors gracefully with romantic, in-character messages (e.g., “My sincerest apologies, my dear—something went awry with my correspondence. Shall we try once more?”).

### 4.3 Simple Settings Panel

- **User preferences**
- In the Streamlit sidebar, add controls for:
    - Default city.
    - Relationship status / partner name.
    - Preferred date budget level (low/medium/high).
- Pass these as context variables to AgentCore (and allow them to be stored in memory).

---

## Phase 5: Packaging & Deployment

### 5.1 Containerization

- **MCP server Dockerfile**
- Add [`mcp_server/Dockerfile`](mcp_server/Dockerfile) that:
    - Uses a slim Python base image.
    - Installs dependencies, copies `mcp_server/`, exposes the appropriate port for MCP HTTP/SSE.
- **Agent bridge Dockerfile (optional)**
- If not using plain Lambda zip, add [`agent/Dockerfile`](agent/Dockerfile) for container-based Lambda or Fargate.
- **Streamlit Dockerfile**
- Create [`frontend/Dockerfile`](frontend/Dockerfile) to containerize the UI app.

### 5.2 Hosting MCP Server

- **Choose a host**
- Prefer an AWS-native option (App Runner or ECS/Fargate) for low-friction connectivity with Bedrock.
- Configure environment variables/secrets for all external APIs.
- **Networking & security**
- Restrict access so that primarily the AgentCore bridge (and you, for testing) can reach the MCP server.

### 5.3 Deploy AgentCore & Streamlit

- **Agent bridge deployment**
- Deploy `mcp_bridge.py` as an AWS Lambda (zip or container), grant it network access to the MCP server and necessary IAM permissions.
- **Streamlit deployment**
- Deploy the Streamlit app to Streamlit Community Cloud (or an alternative like ECS/App Runner), configuring secrets (AWS credentials, Agent ID, region) via the platform’s secrets manager.
- **Domain & polish**
- Optionally configure a custom domain for the Streamlit app.
- Ensure favicon and logo are correctly wired so Valentin has a consistent visual identity.

---

## Phase 6: QA, Guardrails, and Iteration

- **End-to-end test flows**
- Test core scenarios:
    - Planning a date on a free evening (calendar + Yelp + movie API).
    - Creating romantic reminders (To Do).
    - Multi-turn conversations where Valentin remembers partner details.
- **Safety and constraints**
- Review outputs for tone and safety; refine `persona_prompt.md` to enforce boundaries.
- Add simple guardrails in `mcp_bridge.py` (e.g., maximum number of events created, rate-limiting external API calls).
- **Logging and observability**
- Implement structured logging in MCP server and Agent bridge for tool calls and errors.
- Optionally add minimal analytics to track usage patterns (e.g., most requested date types).
- **Iteration hooks**

