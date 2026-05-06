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

But we also hear from many users who are earlier in their journey, users who may not know whether a solution exists, or how to turn a specific business need into a working solution.

**_(Open ArcGIS Solutions Assistant)_**

That’s the problem the ArcGIS Solutions Assistant is designed to help solve.

**_(Describe a use case, "I need help administering elections in my community")_**

The Assistant was introduced in the February release, and in the June release we’re updating it to leverage the new AI assistant components in the Maps SDK for JavaScript. This allows us to deliver a consistent assistant experience with other ArcGIS applications and tailor the behavior for solutions.

The first thing the Assistant helps with is discovering and learning about existing solutions.

Instead of relying on keywords or knowing solution names, I can simply describe what workflow or the problem I am trying to solve. The Assistant can recommend existing solutions and summarize how they’re used using our documentation and related content

## Build Your Own Solution

**_(Click New Conversion)_**

Today, there are nearly endless use cases for geospatial solutions across the industries we support, and we hear new ideas from our users all the time. At the same time, we see increasing competition from point solutions in these industries—many of which are built around maps and location data.

We know we cannot build every solution, but over time we have identified common, repeatable patterns we can leverage and apply to a variety of use cases. 

**_(Click 'I want to build my own solution' prompt)_**

The new Build Your Own solution capability is designed to let users take advantage of those patterns and quickly turn their ideas into working solutions. The workflow starts by describing the use case, what they want to do or what business challenge they want to solve.

**_(Enter the use case `I want to inspect my bus stops and assess their ADA compliance)_**

From there, the Assistant matches my use case against the available set of predefined patterns. If one or more patterns could fit my use case, the Assistant will present the available options for me to choose from.

**_(Select inspection pattern and click Submit)_**

Next, If my use case closely aligns with an existing ArcGIS Solution, the Assistant will also suggest an existing solution in a separate step and give me the option to either deploy it as‑is or continue building my own.

This keeps users from reinventing something that already exists, while still giving them full control over how they proceed.

**_(Click Submit to continue)_**

Next the Assistant will begin assembling all of the pieces needed for the solution using the selected pattern and tailoring it to the specific use case I described.

This is where we bridge the gap between an idea and something that can actually be deployed and used.

This Solution design includes:
- The solution name and description
- The items that will be created, along with their titles and descriptions
- And the initial layer schema for the workflow

## Solution Design Generation

**_(Trigger design generation)_**

Once I select a pattern, the Assistant generates a complete solution design.

This includes:
- The solution name and description
- The items that will be created, along with their titles and descriptions
- And the initial layer schema for the workflow

Generating this design takes about 20 to 25 seconds.

**_(While generating, talk)_**

During this step, the Assistant is assembling all of the pieces needed for a deployable solution using the selected pattern, while tailoring it to the specific use case I described.

This is where we bridge the gap between an idea and something that can actually be deployed and used.

## Reviewing and Iterating on the Design

**_(Design UI appears)_**

Once the design is ready, I can review and edit it before anything is created.

I can:
- Update the solution name or description
- Review item titles and descriptions
- Inspect the layer schema, including fields and domains

I can make changes directly in the UI, or I can continue iterating conversationally through the Assistant—for example, asking to add new fields or adjust existing ones.

**_(Demo schema change through Assistant)_**

This allows users to refine the design iteratively until it meets their needs.

## Deploying the Solution & Global Reach

**_(Start deployment)_**

When I’m satisfied with the design, I can deploy the solution.

Deployment takes about 30 seconds, during which the Solutions app creates all of the maps, layers, apps, and supporting content defined in the design.

**_(While deploying)_**

One additional benefit of this approach is that the Assistant supports building solutions in different languages. Users can interact with the Assistant and generate solution content in their own language, which helps us better serve a global audience.

Once deployment completes, I’m taken directly into the deployed solution page, just like with any other ArcGIS Solution, and I can start configuring and using it immediately.