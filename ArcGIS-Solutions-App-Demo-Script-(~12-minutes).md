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

# Build Your Own Solution (8 minutes)

## Introduction (90 seconds)

While Esri’s curated set of solutions address a wide range of common workflows, we know we can’t build a solution for every use case.

We also know GIS professionals are often asked by the business teams they support, “I need a map to help me do this…,” and in many cases, the hardest part is turning that idea into something concrete people can react to, refine, and improve.

To support this scenario, the June release will introduce a new Build Your Own solution capability that allows users to turn ideas into deployable solutions in minutes.

**_(Click New Conversation)_**

Let’s walk through that scenario. I will take on the role of the GIS Professional. The transit team came to me this morning and said they need to inspect their bus stops to assess if they are ADA compliant.

I first searched for an existing solution, but I didn’t find one for this specific use case. Rather than starting from scratch, I can use the Solutions assistant to build my own solution.

**_(Click “I want to build my own solution” prompt)_**

Instead of starting with data models or app configurations, I can simply describe the solution I would like to build.

**_(Enter use case: “I want to inspect my bus stops and understand ADA compliance”)_**

If the use case closely aligns with an existing ArcGIS Solution, the assistant recommends that solution and gives the user the option to use it or continue building their own.

In this case I find that although the Sidewalk Management solution does support workflows to understand the ADA compliance of the path of travel, it is missing aspects important to the transit team. So, I will continue building my solution.

**_(Click Submit to continue)_**

## Generate solution design (30 seconds)

Now the assistant begins generating the solution design. Based on the use case, the assistant recognizes this as an inspection workflow and selects a field inspection solution pattern that’s grounded in ArcGIS best practices. These patterns represent what we’ve learned from building and supporting hundreds of solutions across industries.

Using this pattern, the assistant assembles the solution, updating the name and description, defining the included items, and generating a feature layer schema tailored to this use case.

When the assistant finishes, what’s generated is an initial solution design that I can review and refine before deploying the solution. 

**_(Solution Builder UI displays)_**

## Iterate on design (90 seconds)

My Bus Stop ADA Compliance Inspections solution includes a Field Map to inventory bus stops and conduct field inspections focused on ADA compliance, an Instant app to create and assign bus stop inspection tasks to mobile workers, and Dashboards to monitor work and inspection progress.

Let’s take a closer look at the layer schema.

**_(Open Customize Layers)_**

I can use my knowledge to configure the solution to make sure it aligns with what I heard from the transit team earlier that day. 
Changes can be made directly in the UI or conversationally through the assistant. For example, I can ask the assistant to add additional fields to inspect the accessibility of the path of travel to the bus stop.

**_(Ask assistant “Add additional fields to inspect the accessibility of the path of travel to the bus stop”)_**

When I’m happy with the design, I can deploy the solution.

**_(Click Deploy)_**

## Deploy solution and localized solutions (60 seconds)

When I click deploy, the Solutions app will create all the content defined in the solution design, including the apps, maps, and layers.

**_(Show localized solution example in separate tab)_**

While that’s deploying, I want to highlight another benefit of this capability.

Imagine the transit agency was located in France…..Because users interact with the Assistant in their own language, they can generate solution content that reflects not only that language, but also their local standards, terminology, and practices. This goes beyond translation and helps solutions better reflect how work is done in different regions.

**_(Go back to original tab)_**

When deployment completes, I’m taken directly to the deployed solution page, where everything is live and ready to use. In minutes, not days, I’ve created a solution that reflects the conversation I had with the transit team, and I can walk back to them the same day with a working version of what we discussed.

## Demo use of items (90 seconds)

**_(Open the Field Maps map in the map viewer)_**

Let’s open the Field Map and start using the solution. For example, I can load a list of bus stops or add a few sample locations and run an inspection.

**_(Add a new feature and related inspection)_**

This is where the conversation with stakeholders changes. Instead of talking abstractly about what’s possible, they’re interacting with real apps and real workflows.

Seeing the solution in action makes it much easier to identify what works, what needs adjustment, and what’s missing.

From here, there are two common paths:
- The GIS professional can extent the deployed solution using the full set of ArcGIS tools and capabilities to modify the schema, refine the maps and apps, and add new information products to meet their needs.
- Or because the assistant makes it so fast to go from idea to deployment, start again with what they learned and deploy a refined version.

# Conclusion (45 seconds)

Today, we’ve shown how the updated ArcGIS Solutions app helps users more easily discover, deploy, and manage Esri’s curated set of solutions, and how the Solutions assistant extends that experience.

With Build Your Own solution, users can leverage nearly 20 years of experience Esri has building solutions to move from an idea to a working solution for their organization in minutes. The Build Your Own solution capability uses proven patterns and allows users to shape the design to fit their specific workflows, standards, and practices. And we’re excited to see the innovative solutions our users create to apply ArcGIS to solve real-world challenges.
