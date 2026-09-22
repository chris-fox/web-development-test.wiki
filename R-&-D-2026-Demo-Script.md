## Introduction (30 seconds)

**(ArcGIS Solutions app home page)**

Earlier this year, we introduced the ArcGIS Solutions Assistant to help users discover solutions, learn how they work, and build solutions tailored to their own workflows.

For the November release, we're taking the next step by enabling the assistant to perform actions directly within the ArcGIS Solutions app.

Users can now work through the UI, through conversation, or combine both experiences together. This significantly expands what users can accomplish and makes the assistant a much more active participant throughout the entire solution lifecycle, from discovering and designing solutions to deploying and managing them.

Let's take a look.

## ArcGIS Solutions Assistant Actions and Workflows (2 minutes)

**(Open ArcGIS Solutions Assistant)**

With the current assistant, users can discover solutions, learn how they work, and build their own solutions through a conversational experience.

With the November release, the assistant can now take action on the user's behalf as part of accomplishing a task.

The important thing is that users don't need to know where functionality exists within the application or explicitly tell the assistant how to perform every step.

They simply describe what they want to accomplish.

**(Enter: "I need a solution to help manage road closures")**

The assistant searches available solutions, identifies relevant matches, and automatically updates the gallery to focus on the solutions most relevant to my request.

Notice that I never asked it to search the gallery or apply filters. I simply described my objective and the assistant determined the actions needed to help me accomplish that task.

**(Assistant opens Road Closures solution)**

The assistant can also open solution details and navigate through the application when it determines that doing so will help complete the workflow.

As a user, I don't need to understand where information lives within the application or which page to visit next.

I simply focus on what I want to accomplish.

**(Ask a follow-up question about the solution)**

The assistant can answer questions about the solution, summarize documentation, and help users determine whether it meets their needs.

**(Enter: "Deploy this solution")**

The assistant recognizes that deployment is the next logical step and begins preparing the deployment workflow.

**(Approval prompt appears)**

For actions that create, modify, or delete content, the assistant keeps the user in control through an approval experience.

In this case, I'll decline the request, but this demonstrates that the assistant can now move beyond answering questions and actively participate in workflows across the application.

What makes this powerful isn't any individual capability. It's the assistant's ability to understand a user's goal and combine the available tools and application functionality to help accomplish that goal.

## WebMCP Integration (45 seconds)

**(Open WebMCP example)**

Once these capabilities are exposed as tools, they don't have to be limited to the ArcGIS Solutions Assistant.

We're also exposing them through WebMCP.

This allows browser-integrated AI agents to discover and interact with ArcGIS Solutions capabilities directly through the browser.

**(Execute a tool through the browser)**

The same tools that power the Solutions Assistant can now be made available to other AI experiences without building separate integrations for each one.

This creates a consistent way for agents to understand what capabilities are available and how they can interact with the application.

## MCP and Claude Integration (1 minute 30 seconds)

**(Open Claude Desktop)**

We're also exploring exposing these capabilities through an MCP service so external clients, such as Claude, can connect to ArcGIS Solutions.

The value is not simply accessing ArcGIS Solutions from another client.

The real value comes from combining ArcGIS Solutions with the organizational information, data sources, and integrations already available to that assistant.

Let's look at a trail inspection scenario.

### Provide Organizational Context

**(Show Parks Department trail asset inventory)**

The Parks Department already maintains an inventory of trails, trailheads, bridges, signs, and other assets.

**(Show trail inspection standards document)**

They also maintain inspection standards that define what inspectors evaluate, including trail conditions, accessibility concerns, vegetation management, erosion, signage, and safety hazards.

Rather than manually designing a solution, I can provide this information to Claude and ask it to build around the way the department already operates.

### Design the Solution

**(Return to Claude)**

**(Enter prompt: "Design a trail inspection solution for our Parks Department using our existing trail asset inventory and inspection standards.")**

Claude reviews the available information, identifies the assets being managed, understands the inspection requirements, and begins designing a solution based on the information already available within the organization.

**(Show Claude generating the design)**

Using ArcGIS Solutions tools exposed through MCP, Claude can identify an appropriate solution pattern and begin creating the solution design.

### Review the Schema

**(Show generated schema)**

The proposed design includes trail assets, a related inspection table, and fields that align directly with the department's standards, including surface condition, erosion severity, vegetation obstruction, accessibility barriers, signage condition, and recommended actions.

It can also preserve existing identifiers, classifications, and district information found in the department's existing asset inventory.

Instead of asking users to manually translate documents, spreadsheets, and business processes into a GIS schema, the assistant helps transform that organizational knowledge into an initial solution design.

### Why MCP Matters

This is the real value of exposing ArcGIS Solutions through MCP.

The Solutions Assistant provides an integrated experience within our application.

An external assistant can extend that experience by bringing in documents, datasets, standards, knowledge bases, and other enterprise systems that are unique to the organization.

ArcGIS Solutions provides proven patterns and execution capabilities, while the external assistant provides the broader organizational context needed to tailor the solution to that organization's specific needs.

## Conclusion (15 seconds)

The ArcGIS Solutions Assistant began as a way to help users discover solutions, learn how they work, and build solutions tailored to their own needs.

With the addition of tools, it becomes an active participant in solution workflows, helping users move from learning and planning to taking action.

Through WebMCP, those capabilities become available to browser-integrated agents.

And through MCP, they can be combined with organizational knowledge, enterprise systems, and external AI capabilities to help users move from an idea to a tailored GIS solution faster than ever before.