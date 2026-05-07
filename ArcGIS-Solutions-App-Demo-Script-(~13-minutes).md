# Introduction (~1 minute)

**_(Open ArcGIS Solutions app)_**

The ArcGIS Solutions app is where users discover, deploy, and manage industry‑specific solutions in ArcGIS Online and ArcGIS Enterprise.

We first released the Solutions app six years ago, and since then it’s been used by more than 25,000 organizations to deploy over 175,000 solutions in ArcGIS Online alone, and many more in ArcGIS Enterprise.

In the February update of ArcGIS Online, we delivered a major update to the Solutions app focused on making it easier to discover solutions and manage them after deployment.

Today, I’ll highlight some of these enhancements and demo some new capabilities coming in the June update.

# February Release Overview (~3 minutes)

## Solution Details Page

**_(Show solution details page)_**

The first enhancement I want to highlight is the new solution details page. This page is designed to act like a marketplace or app‑store listing for a solution. The solution pages are optimized for search engines so new and existing users can easily discover an ArcGIS Solution. 

From here, I can quickly:
- Understand what the solution does and how it’s used
- Learn more through documentation and videos
- Review what will be deployed and what’s required
- Read about what’s new and discover related solutions

Once I’ve evaluated the solution and I am ready to use it, I can deploy it directly from this page. 

## Deployed Solution Page

**_(Show deployed solution page)_**

A common question we hear from users is, “I deployed a solution…how do I get started?”

To address that, we introduced a new deployed solution page. This is what users see immediately after deployment, and it shows everything that was created with the solution such as the apps, maps, layers, and other supporting items.

From here, I get direct links to help documentation and quick access to management and configuration tools, including the new rename items tool.

**_(Show rename items UI)_**

Many users manage multiple deployments of the same solution. With the rename items tool, I can apply a prefix or suffix across all items in a deployment, making it much easier to identify solution related content in my organization.

## Resources Page

**_(Show resources page)_**

We also added a new Resources page, which centralizes access to:
- Help documentation
- Blogs and videos
- Esri Community and ArcGIS Ideas
- And technical support

This page helps users quickly find the right help and learning resources in one place, reducing time spent searching across multiple ArcGIS sites.

# ArcGIS Solutions assistant (~8 minutes)

## Introduction

Next, let’s take a look at the ArcGIS Solutions assistant.

**_(Open ArcGIS Solutions assistant)_**

The ArcGIS Solutions assistant provides an in‑app, conversational helper that supports users as they work with solutions.

**_(Describe a use case: “I need help administering elections in my community”)_**

The assistant was introduced in the February release and helps users discover and learn about solutions using natural language. Instead of relying on keywords or knowing specific solution names, users can describe the workflow or problem they’re trying to solve, and the assistant recommends relevant solutions and summarizes how they’re used.

In the June release, we’re updating the assistant to leverage the new AI components in the Maps SDK for JavaScript shown here. This helps us stay consistent with other assistants across ArcGIS and provides a way for us to share feedback with the team to improve the experience for the entire platform.

## Build Your Own Solution

While our solutions address a wide range of common workflows, we know we can’t build a solution for every use case.

A pattern we see all the time is a GIS professional being asked by a business team, “Can we do something like this with GIS?”

In many cases, the hardest part isn’t the technology, it’s quickly turning an idea into something concrete that people can react to, refine, and improve.

**_(Click New Conversation)_**

Let’s walk through that scenario. The transit team comes to a GIS professional in the morning and says: “We need a better way to inspect our bus stops and understand ADA compliance.” There isn’t a perfect, out‑of‑the‑box solution for that exact need, but there is a clear workflow.

**_(Click “I want to build my own solution” prompt)_**

To better support this scenario, the June release introduces a new Build Your Own Solution capability that allows users to turn ideas into deployable solutions in minutes.

Instead of starting with data models or app configuration, the GIS professional simply describes the need in plain language.

**_(Enter use case: “I want to inspect my bus stops and understand ADA compliance”)_**

Based on that description, the assistant recognizes this as a common inspection workflow and suggests an field inspection pattern that’s grounded in ArcGIS best practices. These patterns represent what we’ve learned from building and supporting hundreds of solutions across industries.

**_(Select inspection pattern and click Submit)_**

If the use case closely aligns with an existing ArcGIS Solution, the assistant recommends that solution and gives the user the option to use it or continue building their own.

This helps users take advantage of existing solutions when they apply, while still keeping them in control.

**_(Click Submit to continue)_**

## Generate solution design

If they choose to continue, the assistant begins generating a solution design. It takes their use case and applies guidance from the selected pattern to assemble a complete design. This includes updating the solution name and description, defining the items that will be included, and generating an initial schema for the feature layers including field names, types, descriptions, and domains.

The pattern provides the structure for what needs to be included, and the assistant adapts those details to fit the specific use case.

Items are not being created yet. What’s generated here is a solution draft that users can review and refine before deploying the solution.

**_(Solution Builder UI displays)_**

## Iterate on design

From here, users can review the solution and item names and descriptions, as well as the proposed feature layer schema.

Changes can be made directly in the UI or conversationally through the assistant, for example, by adding or adjusting fields.

**_(Demo schema change through assistant)_**

This allows users to quickly iterate on the design until it meets their needs. When they’re happy with the design, they can deploy the solution.

**_(Click Deploy)_**

## Deploy solution and localized solutions

At this point, the deployment experience is consistent with other solutions. The Solutions app is now creating all of the content defined in the solution design, including the apps, maps, and layers.

**_(Show localized solution example in separate tab)_**

While that’s deploying, I want to highlight another benefit of this capability.

Because users interact with the Assistant in their own language, they can generate solution content that reflects not only that language, but also their local standards, terminology, and practices. This goes beyond language alone and allows solutions to better align with how work is done in different regions—something our existing solutions don’t fully support today.

**_(Go back to original tab)_**

When deployment completes, I’m taken directly to the deployed solution page, where all the items defined in the design are now live and ready to use. In our scenario, this happens the same day the request comes in. The GIS professional can now walk into a meeting with the transit team and say, “Here’s a working version of what we discussed.”

## Demo use of items

**_(Open the Field Maps map in the map viewer)_**

Let's look at the Field Map in the map viewer and create some new data. 

**_(Add a new feature and related inspection)_**

This is where the conversation with stakeholders changes. Instead of talking abstractly about what’s possible, they’re interacting with real apps, seeing real data, and reacting to actual workflows.

What’s missing, what needs to change, what could come next becomes immediately clear.

From here, there are two common paths.
- The GIS professional can take this deployed solution and continue to evolve it using the full set of ArcGIS tools, modifying the schema, adding new information products, integrating additional data, or refining apps to meet their needs.
- Or because the assistant makes it so fast to go from idea to deployment, they can just as easily start again, incorporating what they learned and deploying a revised version.

# Conclusion (~1 minute)

Today, we’ve shown how the updated ArcGIS Solutions app helps users more easily discover, deploy, and manage solutions, and how the Solutions assistant extends that experience.

With Build Your Own Solution, users can move from an idea to a working solution using proven patterns, while shaping the design to fit their specific workflows, standards, and practices. With this feature we’re excited to see the innovative solutions our users create to apply ArcGIS to solve real‑world challenges.