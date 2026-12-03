# Workday MCP with Workato and Claude

**Natural-language access to live Workday data through Claude, built on a secure MCP integration layer in Workato.**

This project exposes Workday HCM data as Model Context Protocol (MCP) tools. Employees and managers can ask Claude questions like *"Who is my manager?"* or *"Get worker details for 21001"* and get answers from Workday in real time.

Each request runs as the signed-in user, using their own Workday OAuth token and security. Claude can only return data that user is already allowed to see in Workday.

**Highlights**
- **Per-user authorization:** Workato Identity controls who can reach the MCP server, and end-user OAuth connections apply each caller's own Workday permissions.
- **Custom AI tools:** Workday REST calls (Staffing v7) wrapped as Workato skills, with trimmed output schemas, IF/ELSE handling and structured error responses.
- **AI-friendly tool design:** read-only tool settings, clear tool descriptions and readable failure messages, so Claude picks the right tool and explains errors accurately.

> Built and tested in a Workday developer tenant with sample data. Credentials and tenant details are not included in this repo.

---

## Demo

https://github.com/user-attachments/assets/eb9126d7-d87f-47d2-8ea0-c07963ce4b29

---

## What it does

| You ask Claude | Tool called | What comes back |
| --- | --- | --- |
| "Show my profile" | `get_my_profile` | Your worker profile from Workday |
| "Who is my manager?" | `get_my_manager` | Your manager |
| "Show my reporting chain" | `get_my_reporting_chain` | Your management chain up to the top |
| "List my direct reports" | `list_my_direct_reports` | Your team (managers only) |
| "Get worker details for 21001" | `Get_Worker_Details` | Name, worker type, job profile, location and organization for that worker |

Every call runs as **the person who signed in**, using their own Workday security. Claude never sees data that user couldn't see in Workday.

---

## Architecture

```mermaid
flowchart LR
    U([User]) --> C[Claude<br/>MCP client]
    C -- "OAuth 2.0<br/>Workato Identity" --> M[Workato MCP server<br/>Workday MCP]
    M --> S1[Pre-built Workday tools]
    M --> S2[Custom skill:<br/>Get Worker Details]
    S1 --> W[(Workday tenant<br/>REST APIs)]
    S2 -- "End-user connection<br/>OAuth 2.0 auth code" --> W
```

| Layer | What it does |
| --- | --- |
| **Workday** | Holds the data. A registered API client issues OAuth 2.0 tokens with scoped access. |
| **Workato connection** | Authenticated link to Workday: REST endpoint, auth and token endpoints, client ID and secret. |
| **Recipe** | The logic: a trigger, a Workday REST call, mapping and error handling. |
| **Skill** | A recipe packaged with a name, a description and an input/output schema, so an AI model can call it as a tool. |
| **MCP server** | Publishes the skills to MCP clients and controls who can connect. |
| **Claude** | Reads each tool's name and description, chooses the right tool and calls it. |

---

## Technical details

### Authentication: two separate layers

1. **Who can reach the MCP server.** Workato Identity (OAuth 2.0, email and password). Only members of an assigned end-user group can connect.
2. **Whose Workday permissions apply.** Skills use an **end-user connection**, so each Workday call runs with the signed-in user's OAuth token. The builder's credentials are never used. A worker ID of `me` resolves to the caller.

### Custom skill: `Get_Worker_Details`

- **Input:** `workerID` (string, required).
- **Workday call:** a custom action, `GET` on the Staffing v7 `workers/{ID}` endpoint, using a tenanted URL path. The standard *Get worker by ID* template lacks job profile, worker type and organization details; Staffing v7 includes them.
- **Output schema:** generated from a real response, with sensitive fields (for example `person` and pre-hire ID) removed before the result reaches the AI.
- **Flow:**

```
MONITOR (error handling)
 ├─ Custom action: GET staffing/v7/workers/{workerID}
 ├─ IF   worker ID is not present → RETURN message "No worker found with worker ID <id>"
 └─ ELSE (worker found)           → RETURN worker details
ON ERROR
 └─ RETURN workerID, message "Failed to retrieve worker details for worker ID <id>",
           error "<error type>: <error message>"
```

- **Why errors are returned, not thrown:** an AI assistant is only as reliable as its tools. A clear `message` and `error` let Claude explain what went wrong instead of guessing.

### Custom skill: `Get My Profile`

Calls *Get worker by ID* with `me` inside a Monitor block. It retries up to 3 times, 2 seconds apart, and then returns a structured `error` field.

### Tool safety settings

- All tools are marked **Read only** in Workato, so Claude groups them as read actions and never treats them as write or delete.
- Tool descriptions say when to use each tool and which input it needs. This is how Claude chooses between tools.

---

## Configure it yourself (simplified)

**Prerequisites:** a Workday tenant (the free Workday Developer Program personal tenant works), a Workato account, and a Claude plan that supports custom connectors.

1. **Register an API client in Workday**
   - Run the **Register API Client** task with these settings:
     - Grant type: **Authorization Code Grant**
     - Access token type: **Bearer**
     - Redirection URI: `https://www.workato.com/oauth/callback`
   - Add the functional-area scopes your tools need, such as Staffing, Worker Profile and Skills, Personal Data, and System.
   - Save the client ID, client secret, and the REST API, authorization and token endpoints.

2. **Create the Workato project and connection**
   - Create a project with a `Connections` folder.
   - Add a **Workday** connection using the values from step 1.

3. **Add the MCP server**
   - Create an MCP server from the **Workday** template in the Workato catalog. It ships with pre-built tools.
   - Start the pre-built tools you want to use.

4. **Build a custom skill**
   - Create a skill, add an input field, and add a Workday action (template or custom action).
   - Switch the step to the **End-user connection**.
   - Paste a sample response to generate the output schema, then map the fields into the Return step.
   - Wrap the steps in **Handle errors** and return a readable `error` or `message` on failure.
   - Test it in Workato, then **start** the recipe.

5. **Publish and secure the server**
   - Add the skill to the MCP server and write a clear tool description.
   - Set the access method to **Workato Identity**.
   - In **Workspace admin → End users**, add yourself and accept the email invite to set a Workato ID password. Workspace admins aren't granted access automatically.
   - Mark read tools as **Read only**.

6. **Connect Claude**
   - Copy the server's **Remote MCP URL**.
   - In Claude, go to **Customize → Connectors → Add custom connector**, paste the URL and connect.
   - Sign in with your Workato ID.

7. **Try it**
   - Ask: *"Who is my manager?"*, *"List my direct reports"* or *"Get worker details for &lt;worker ID&gt;"*.

---

## Key design decisions

- **MCP as the integration surface:** Workday logic is built once as Workato skills, so any MCP client (Claude, ChatGPT and others) can reuse it without changes.
- **Per-user authorization, not just server access:** end-user connections make every Workday call run with the caller's own token and security.
- **AI-facing output design:** trimmed schemas, readable error messages and precise tool descriptions, so the model picks the right tool and explains failures.
- **Richer Workday data:** a custom action on Staffing v7 with a tenanted URL path, instead of the default worker template, to return job profile, worker type and organization.

---

## Tech stack

Workday REST APIs (Staffing v7) · Workato (recipes, skills, Enterprise MCP, Workato Identity) · Model Context Protocol · Claude custom connectors · OAuth 2.0

---

Credits to Sreenivas Raman for the tutorials this project follows: [YouTube link here](https://www.youtube.com/watch?v=wHO_wQMb45g&pp=0gcJCagIAYcqIYzv)
