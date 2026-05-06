# Introduction & Context (~1 minute)

**_(Open ArcGIS Solutions app)_**

The ArcGIS Solutions app is where users discover, deploy, and manage industry‑specific solutions in ArcGIS Online and ArcGIS Enterprise.

We first released the Solutions app six years ago, and since then it’s been used by more than 25,000 organizations to deploy over 175,000 solutions in ArcGIS Online alone, and many more in ArcGIS Enterprise.

In the February update of ArcGIS Online, we delivered a major update to the Solutions app focused on making it easier to discover solutions, get started after deployment, and manage them over time.

Today, I’ll highlight some of these new features and demo some new capabilities coming in the June update.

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


# ArcGIS Solutions Assistant (~7 minutes)

## Introduction

Everything I’ve shown so far focuses on improving the experience for users who already know which solution they want to deploy.

But we also hear from many users who are earlier in their journey—users who may not know whether a solution exists, or how to turn a specific business need into a working solution.

**_(Open ArcGIS Solutions Assistant)_**

That’s the problem the ArcGIS Solutions Assistant is designed to help solve.

**_(Describe a use case: “I need help administering elections in my community”)_**

The Assistant was introduced in the February release and today it helps users discover and learn about solutions using natural language. Instead of relying on keywords or knowing solution names, I can describe the workflow or problem I’m trying to solve, and the Assistant can recommend relevant solutions and summarize how they’re used.

In the June release we’re updating it to leverage the new AI assistant components in the Maps SDK for JavaScript seen here. This helps create a more consistent assistant experience across ArcGIS applications, while tailoring the behavior specifically for ArcGIS Solutions.

## Build Your Own Solution

**_(Click New Conversation)_**

There are nearly endless use cases for geospatial solutions across the industries we support, and we also see growing competition from point solutions—many of which are built on maps and location data.

We know we cannot build every solution, but over time we have identified common, repeatable patterns we can leverage and apply to a variety of use cases. 

**_(Click “I want to build my own solution” prompt)_**

So to support, in the June release we are also introducing an exciting new feature that will allow users to build their own solution. Allowing them to leverage these patterns to turn an idea into a deployable solution in a matter of minutes.

The workflow starts by describing the use case.

**_(Enter use case: “I want to inspect my bus stops and assess their ADA compliance”)_**

Based on that description, the Assistant matches the use case to a set of predefined patterns and asks the user to select the one that best fits.

**_(Select inspection pattern and click Submit)_**

If the use case closely aligns with an existing ArcGIS Solution, the Assistant also surfaces that solution and gives me the option to use it instead or continue building my own.

This helps users avoid recreating something that already exists, while still keeping them in control.

## Solution Draft Design

When I continue, the Assistant generates a **draft solution design** based on the selected pattern and my use case.

This draft includes:
- A proposed solution name and description
- The items that would be created
- And an initial layer schema to support the workflow

At this stage, nothing is created yet. This is a design I can review and refine before deployment.

**_(Solution Builder UI appears)_**

## Review, Iterate, and Deploy

Once the draft is ready, I can review and edit it.

I can adjust the solution and item names, review the layer schema, and make changes either directly in the UI or conversationally through the Assistant—for example, by adding or updating fields.

**_(Demo schema change through Assistant)_**

This allows users to iterate on the design until it meets their needs.

When I’m satisfied, I can deploy the solution.

**_(Click Deploy)_**

This is the point where the Solutions app creates all of the maps, layers, apps, and supporting content defined in the design.

**_(Show localized solution example)_**

Another benefit of this approach is support for multiple languages. Users can interact with the Assistant and generate solution content in their own language, helping us reach a global audience.

When deployment completes, I’m taken directly into the deployed solution page and can begin configuring and using the solution immediately.