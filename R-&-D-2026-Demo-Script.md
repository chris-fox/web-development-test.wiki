## Introduction (30 seconds)

**(ArcGIS Solutions app home page)**

Earlier this year, we introduced the ArcGIS Solutions Assistant to help users discover solutions, learn how they work, and build solutions tailored to their own workflows.

For the November release, we're taking the next step by enabling the assistant to perform actions directly within the ArcGIS Solutions app.

Previously, the assistant could tell users what to do. Now it can help them do it.

This makes the assistant a much more active participant throughout the solution lifecycle, from discovering and designing solutions to deploying and managing them.

Let's take a look.

## ArcGIS Solutions Assistant Actions and Workflows (2 minutes)

**(Open ArcGIS Solutions Assistant)**

With the current assistant, users can discover solutions, learn how they work, and build their own solutions through a conversational experience.

With the November release, the assistant can now take action on the user's behalf as part of accomplishing a task.

Users no longer need to understand where functionality exists within the application or how to navigate through individual workflows.

They simply describe what they're trying to accomplish.

**(Enter: "I need to communicate road closures and detours to residents")**

The assistant doesn't just provide recommendations.

It uses the available application capabilities to help move me through the workflow.

The assistant identifies relevant solutions and automatically updates the application to focus on the solutions most likely to help address my need.

Notice that I never asked it to search the gallery, apply filters, or navigate to a solution page. I simply described the outcome I wanted, and the assistant determined the actions needed to help me get there.

**(Assistant opens Road Closures solution)**

The assistant can also navigate the application when it determines additional context will help move the workflow forward.

I don't need to know what page to visit next. I simply focus on what I want to accomplish.

**(Ask a follow-up question about the solution)**

The assistant can answer questions about the solution, summarize documentation, explain how it's used, and help me determine whether it meets my needs.

**(Enter: "Deploy this solution")**

The assistant recognizes that deployment is the next logical step and begins preparing the deployment workflow.

**(Approval prompt appears)**

For actions that create, modify, or delete content, the assistant keeps users in control through an approval experience.

I'll decline the request, but this demonstrates that the assistant can now move beyond answering questions and actively participate in workflows throughout the application.

What makes this powerful isn't any single capability.

It's the assistant's ability to understand a goal and combine multiple application capabilities to help accomplish it.

## WebMCP Integration (30 seconds)

**(Open WebMCP example)**

Once these capabilities are exposed as tools, they don't have to be limited to the ArcGIS Solutions Assistant.

We're also exposing them through WebMCP.

This allows browser-integrated AI agents to discover and interact with ArcGIS Solutions capabilities directly through the browser.

**(Execute a tool through the browser)**

The same capabilities that power the ArcGIS Solutions Assistant can now be discovered and used by browser-based AI agents.

Rather than building separate integrations, we expose the capabilities once and make them available anywhere AI is working within the browser.

## MCP and Claude Integration (1 minute 45 seconds)

**(Open Claude Desktop)**

We're also exploring exposing these capabilities through an MCP service.

This allows external clients, such as Claude, to connect to ArcGIS Solutions and access those same capabilities.

The value isn't accessing ArcGIS Solutions from another client.

It's combining ArcGIS Solutions with the data, documents, and systems already available within that environment.

Let's look at a trail inspection scenario.

### Provide Organizational Context

**(Show Parks Department trail asset inventory spreadsheet)**

Most organizations don't start with a blank page.

They already have spreadsheets, standards, documents, and other information that describe how they operate.

**(Show trail inspection standards document)**

Traditionally, someone would need to manually translate that information into a GIS solution design.

Instead, I can provide this information to Claude and ask it to build around the way the department already operates.

### Design the Solution

**(Return to Claude)**

**(Enter prompt: "Design a trail inspection solution for our Parks Department using our existing trail asset inventory and inspection standards.")**

Claude reviews the available information, understands the inspection requirements, and identifies the data needed to support the workflow.

**(Show Claude generating the design)**

What makes this different from the Solutions Assistant is that Claude can incorporate information that exists outside of ArcGIS Solutions.

Using ArcGIS Solutions tools exposed through MCP, Claude can identify an appropriate solution pattern and begin creating the solution design.

### Review the Schema

**(Show generated schema)**

The proposed design includes trail assets, a related inspection table, and fields that align directly with the department's standards, including surface condition, erosion severity, vegetation obstruction, accessibility barriers, signage condition, and recommended actions.

It can also preserve existing identifiers, classifications, and district values from the asset inventory.

Instead of manually translating documents and business processes into a GIS schema, users start with an initial design grounded in the information they already have.

### Why MCP Matters

This is the real value of exposing ArcGIS Solutions through MCP.

The Solutions Assistant provides an integrated experience within our application.

External AI assistants can extend that experience by bringing in documents, datasets, standards, and enterprise systems that are unique to the organization.

ArcGIS Solutions provides proven patterns and solution-building capabilities, while the external assistant provides the context needed to tailor those solutions to an organization's specific needs.

## Conclusion (15 seconds)

The ArcGIS Solutions Assistant began as a way to help users discover solutions, learn how they work, and build solutions tailored to their own needs.

With the addition of tools, it becomes an active participant in solution workflows.

Through WebMCP and MCP, those same capabilities can be made available wherever AI is helping users get work done.

What we're really doing is transforming ArcGIS Solutions from a destination users visit into a set of capabilities that can participate throughout the broader AI ecosystem.