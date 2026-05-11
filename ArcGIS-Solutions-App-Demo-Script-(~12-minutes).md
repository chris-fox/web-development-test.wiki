# Introduction (30 seconds)

**_(Open ArcGIS Solutions app)_**

The ArcGIS Solutions app is where users discover, deploy, and manage industry-specific solutions in ArcGIS Online and ArcGIS Enterprise. 

In February, we delivered a major update to the Solutions app focused on making it easier to discover solutions and manage them after deployment. 

Today, I’ll highlight some of these enhancements and preview new capabilities coming in the June release.

# February Release Overview (3 minutes)

## ArcGIS Solutions Assistant

The first enhancement I want to highlight is the new ArcGIS Solutions assistant.

**_(Open ArcGIS Solutions assistant)_**

The assistant provides an in-app, conversational helper that supports users as they work with solutions.

**_(Describe a use case: “I need help administering elections in my community”)_**

Let’s say I’m a user who needs help administering elections.

Instead of needing to know specific solution names, I can describe the workflow or problem I’m trying to solve. The assistant references our documentation to identify relevant solutions and summarize how they’re typically used.

I can also ask follow‑up questions about a specific solution, how it works, what is included, and how to configure it, all within the app.
From the response, I can select a recommended solution to explore it further.

**_(Click one of the recommended solutions)_**

## Solution Details Page

This takes me to the new solution details page. It brings together everything I need to evaluate a solution in one place and is optimized for search so solutions are easy to find both inside and outside the app.

From here, I can quickly:

- Understand what the solution does and how it’s used
- Learn more through documentation and videos
- Review what will be deployed, what’s required, and what’s new

When I’m ready, I can deploy the solution from here.

## Deployed Solution Page

**_(Show deployed solution page)_**

When a deployment completes, I’m now taken to the deployed solution page. 

A common question we hear from users is, “I deployed a solution—how do I get started?” 

That’s exactly what the deployed solution page is designed to answer. It shows everything that was created as part of the deployment—apps, maps, layers, and supporting items—and gives me direct links to help documentation and management tools, including the new rename items tool.

**_(Show rename items UI)_**

Many users manage multiple deployments of the same solution. With the rename items tool, I can apply a prefix or suffix across all items in a deployment, making solution related content much easier to identify in my organization.

## Resources Page

**_(Show resources page)_**

We also added a new Resources page, which brings together

- Help documentation
- Blogs and videos
- Esri Community and ArcGIS Ideas
- And technical support

This helps users find the right help in one place, without jumping across ArcGIS sites.

# ArcGIS Solutions assistant (8 minutes)

## Introduction (45 seconds)

Next, let’s take a look at the ArcGIS Solutions assistant.

**_(Open ArcGIS Solutions assistant)_**

The ArcGIS Solutions assistant provides an in‑app, conversational helper that supports users as they work with solutions.

**_(Describe a use case: “I need help administering elections in my community”)_**

The assistant was introduced in the February release and helps users discover and learn about solutions using natural language. Instead of relying on keywords or knowing specific solution names, users can describe the workflow or problem they’re trying to solve, and the assistant recommends relevant solutions and summarizes how they’re used.

In the June release, we’re updating the assistant to leverage the new AI components in the Maps SDK for JavaScript shown here. This helps us stay consistent with other assistants across ArcGIS and provides a way for us to share feedback with the team to improve the experience for the entire platform.

## Build Your Own Solution (90 seconds)

While our solutions address a wide range of common workflows, we know we can’t build a solution for every use case.

We also know it is very common for GIS professionals to be asked “Can we do something like this with GIS?” from the business teams they support. In many cases, the hardest part isn’t the technology, it’s quickly turning an idea into something concrete that people can react to, refine, and improve.

**_(Click New Conversation)_**

Let’s walk through that scenario. The transit team comes to a GIS professional in the morning and says: “We need a better way to inspect our bus stops and understand ADA compliance.” There isn’t an existing solution for that exact need, but there is a clear workflow.

**_(Click “I want to build my own solution” prompt)_**

To better support this scenario, the June release introduces a new Build Your Own Solution capability that allows users to turn ideas into deployable solutions in minutes.

Instead of starting with data models or app configuration, the GIS professional simply describes the need.

**_(Enter use case: “I want to inspect my bus stops and understand ADA compliance”)_**

Based on that description, the assistant recognizes this as a common inspection workflow and selects a field inspection solution pattern that’s grounded in ArcGIS best practices. These patterns represent what we’ve learned from building and supporting hundreds of solutions across industries.

If the use case closely aligns with an existing ArcGIS Solution, the assistant recommends that solution and gives the user the option to use it or continue building their own.

This helps users take advantage of existing solutions when they apply, while still keeping them in control.

**_(Click Submit to continue)_**

## Generate solution design (30 seconds)

If they choose to continue, the assistant begins generating a solution design. It takes the use case and applies guidance from the selected pattern to assemble a complete design. This includes updating the solution name and description, defining the included items, and generating an initial schema for the feature layers.

The pattern provides the structure for what is included, and the assistant adapts the details to fit the specific use case.

Items are not being created yet. What’s generated here is a solution draft that users can review and refine before deploying the solution.

**_(Solution Builder UI displays)_**

## Iterate on design (90 seconds)

From here, users can review the solution and item names and descriptions, as well as the proposed feature layer schema.

Changes can be made directly in the UI or conversationally through the assistant, for example, by adding or adjusting fields.

**_(Demo schema change through assistant)_**

This is where the GIS professional sanity‑checks the solution before deploying it, making sure it aligns with what they heard from the transit team earlier that day. When they’re happy with the design, they can deploy the solution.

**_(Click Deploy)_**

## Deploy solution and localized solutions (60 seconds)

At this point, the deployment experience is the same as all other solutions. The Solutions app is creating all of the content defined in the solution design, including the apps, maps, and layers.

**_(Show localized solution example in separate tab)_**

While that’s deploying, I want to highlight another benefit of this capability.

Because users interact with the Assistant in their own language, they can generate solution content that reflects not only that language, but also their local standards, terminology, and practices. This goes beyond translation and helps solutions better reflect how work is done in different regions.

**_(Go back to original tab)_**

When deployment completes, I’m taken directly to the deployed solution page, where all the items are live and ready to use. So for the GIS Professional, this happened in minutes, not days. They can now walk into a meeting with the transit team and say, “Here’s a working version of what we discussed.”

## Demo use of items (90 seconds)

**_(Open the Field Maps map in the map viewer)_**

Let's look at the Field Map in the map viewer and create some new data. 

**_(Add a new feature and related inspection)_**

This is where the conversation with stakeholders changes. Instead of talking abstractly about what’s possible, they’re interacting with real apps, seeing real data, and reacting to actual workflows.

It becomes much easier to see what works, what doesn’t, and what is missing.

From here, there are two common paths.
- The GIS professional can extent the deployed solution using the full set of ArcGIS tools and capabilities to modify the schema, refine the maps and apps, and add new information products to meet their needs.
- Or because the assistant makes it so fast to go from idea to deployment, start again with what they learned and deploy a refined version.

# Conclusion (45 seconds)

Today, we’ve shown how the updated ArcGIS Solutions app helps users more easily discover, deploy, and manage solutions, and how the Solutions assistant extends that experience.

With Build Your Own Solution, users can move from an idea to a working solution using proven patterns, while shaping the design to fit their specific workflows, standards, and practices. With this feature we’re excited to see the innovative solutions our users create to apply ArcGIS to solve real‑world challenges.