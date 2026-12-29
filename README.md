> This page is *work in progress* and may contain mistakes.

# Priorism

Priorism is an economic system in development that uses scores to prioritize demand when supply is scarce/unavailable, to enable universal access to abundant/available goods and services. 

Due to its scoring paradigm, novel mechanisms can be incorporated as part of the systems core functionality. For example, mutually beneficial, large scale, zero-leverage investment and licensing mechanisms could increase cooperation and national security, besides other benefits, such as better alignment of market incentives with long-term desires and interests of the people through additional feedback channels, and comparative mechanisms to limit economic and political inequality. 

The benefits could be achieved by the systems incentive structure and automatic, verifiable scoring mechanisms, making human oversight, institutional enforcement, guardrails, and trust unnecessary.

> Priorism is an answer to the question: Can we design a system where everyone, even a purely self-interested, sovereign entity with great intellect and capability, is incentivized to participate, be honest and cooperate with all others, and where no entity or group of entities can rise to accumulate unmatched and unlimited power?
> 
> We don't believe private property, capital or profit are necessarily the problem.  
> *Trade* is the problem. More specifically, the negotiation and exchange of valuables to determine resource allocation and incentives.
> 
> Instead of explaining why by pointing out what others already have, it's probably better to propose an alternative.  
> Priorism aims to be that alternative.
	
This repository documents how Priorism works, offers an open-source implementation of the ESSP Network protocol, experimental test results, a project roadmap, an idea for how to transition to Priorism, and further resources.

# How Priorism works

Instead of exchanging currencies for valuable resources, market participants (also referred to as entities) agree to provide goods and services free-of-charge, to earn priority for their own future demands, referred to as Economic Score, as a reward for the value they created.

Economic Score is downloadable, cryptographically verifiable, not tied to ledgers and issued by a network of open, people-governed, independent and interoperable Economic Score Service Providers (referred to as ESSP; the equivalent to a bank in Priorism).

ESSPs operate fully automatically and enforce all rules and mechanisms by code, math and strict protocols, rather than human discretion.


## Economic Score

Whenever human demand is satisfied, value is created and Economic Score (ES) can be earned.

> In the light of AI-driven automation of the economy, it's important to specify what actions can create value.
> 	
> We believe value can only be created by satisfying the demands of humans or other conscious, self-persistent individuals in possession of a unique set of self-determined tastes and desires. 
> 
> To be able to do this reliably, human online verification will be a necessity. This is outside the scope of this page, but a solution for anonymous online verification is also being worked on in connection with this project.

When demand is waiting for available supply, ES incentivizes suppliers to deliver their own goods and services in order, because demand with higher ES attributes full value to the supplier in that circumstance.

When supply is immediately available for delivery (e.g. in stock or load is below full capacity), all demand creates full value and following "first come, first served" earns suppliers the same ES.

The conversion of value to ES is based on the comparative performance of supplying and contributing entities, in accordance with mutually agreed upon performance schemas specified and implemented by each ESSP independently. ES is only recognized by suppliers, when they directly or indirectly agree with the ESSP that issued it.

Since ES conversion is tied to comparative performance, being ahead of everyone else does not give more than 100% conversion. And since there is no floor to performance, but a ceiling, the equilibrium is the best possible performance. Therefore, cooperation towards the collectively best performance is the most beneficial strategy for all entities.

The total ES created is not divided and entities don't compete for it. It is created multiplicatively. So the more entities participate, the more ES is distributed overall. 

ES can be downloaded in form of certificates, moved between ESSPs and independently verified, but not transferred to or split with other entities.

ES is issued frequently and decays over time, while contribution accumulates and doesn't decay.


## Cost

> Cost is a necessity, because there can be no value without it.

Market participants allow ESSPs to track how much Cost entities create and hold. They agree to transfer items of Cost along with delivered goods and services and are free to define a rate of decay for those items.

The Cost of work is measured in watt-hours and attention-hours, while the Cost of tangibles is additionally measured in metric tons.

How much Cost is created and its decay rate are negotiated between entities.

Whenever Cost is transferred and held by any entity that neither caused nor contributed to its creation, its creator and contributors accumulate new value in their name every hour for as long as the Cost item exists. 

The amount of Cost does not affect the value accumulated by its creator and contributors.

Cost is tracked by ESSPs to measure comparative performance, which can result in more or less ES earned by the Cost-bearer.

Cost-bearers can add Cost and split Cost items, but they cannot destroy them. Only its creator can destroy an item before it's fully decayed.


## Cost Sharing Collectives

> Ideally, you want a self-enforcing economy where everyone is invested in the success of everyone else and nobodies investment can become leverage to threaten the sovereignty and security of another.
> 
> The Cost Sharing Collective mechanism is designed to reach such a market state where investing is by default beneficial without providing leverage. Importantly, good investments still outcompete bad ones.
> 
> Governments can use this mechanism to invest into their people and other nations to earn ES tied to their success and be able to fulfill the interests of the public with higher priority.

The Cost Sharing Collective (CSC) agrees to hold a copy of all the Cost the Cost Sharing Entity (CSE) is holding, evenly distributed among CSC members (Shareholders).

The CSC will in turn be attributed a copy of value created by the CSE. Shareholders earn ES from that value pool, relative to how much Cost they have held over time compared to other members. Early Shareholders earn up to 100%, while the latest CSC member only earns 50%.

The CSE will in turn temporarily be granted 1 additional ES per Shareholder. CSEs will therefore have a possible way to increase their ES before beginning to create value, without risking a loss of control to Shareholders. The CSC has just as much voting power as the market itself.

When a CSE becomes part of another CSC, the Cost it accepts is also copied to its own CSC to allow value to propagate. Cost originating from the same source is only counted once per Shareholder.


## Cost Licensing Agreements

> Ideally, you want intellectual property to be accessible and used by anyone freely to build on top of it and invent more efficiently. 
> 
> To achieve this you want a mechanism that encourages entities to admit their own dependencies honestly. For this to happen and credit to be given where it's due, they must be given an incentive.
> 
> Cost Licensing enables original creators to earn from value created by redistribution and usage of their invention, while distributors earn ES based on a collective value pool they contribute to that is naturally going to be greater than what they could create on their own.

Cost of intangible items can be licensed, which means the full development Cost of the item is shared with Licensees.

When Licensees use the item to develop other items or redistribute the original, the created value is pooled together for all Licensees and the Licenser to earn from.

ES earned by all entities is relative to each entities lifetime contribution to the value pool compared to others. The pooled value is not divided, it is only used as a base to calculate earnings.

Cost Licensing thereby builds dependency graphs for whole supply-chains from consumer products down to basic research and provides the means to reward researchers and developers objectively by the value they create, without negotiating public grants, patents, copyrights, etc.


## Debt and funding in Priorism

> Debt to other entities doesn't exist. 

To fund endeavors, entities simply take as much Cost onto themselves as they wish at the expense of their performance and ES earnings. To enable entities without a lot of ES to launch costly projects, entities can seek to raise their own ES through Cost Sharing Collectives.

Entities basically self-fund and are their own creditor and debtor at once, while they are also able to fund projects collectively. Budgeting becomes a matter of how much of your potential future gains you're willing to sacrifice, rather than how much you're able to spend right now.

Taking Cost cannot spiral into instability or hyperinflation, while it maintains the possibility for sustainable growth and a positive-sum environment.


## Value Creation

> Work in progress; more information later.

Multiple forms of value can be created when human demand is satisfied. Each form has its own base unit, leading to different amounts of ES earned.

	1. Global impact value (scalable, small unit value)
	2. Local impact value (unscalable, large unit value)

This separation is done to reward contributions to personal and unscalable local services more, e.g. work in agriculture, logistics, hospitals, schools, daycare, stores, restaurants, theatres, etc., because the constraints make it otherwise impossible for entities to create as much value as with scalable goods and services.


## Performance Schemas

> Work in progress; more information later.

Before ES is created and distributed, entities and items are evaluated against each other. The evaluation should result in several percentage scores, based on the best performing entity or item in each category.

The current design consists of the following scores:

	- Cost Contribution Score (50-100%)
	- Cost Efficiency Score (0-100%)
	- Responsibility Score (50-100%)
	- Preference or Alignment Score (0-100%)
		○ A direct feedback channel for people to compare items against another and reward desirable and appreciated goods and services, rather than just those they depend on or consume for a lack of a better alternative.

Scores are updated monthly by each ESSP. The average of those scores is then used as an entities or items performance score.

Every month value created by entities or items is accounted and pooled.

The total value created by an entity or item during the previous month is then multiplied by its performance score, which results in the total ES earned by an entity for the previous month. Previously earned ES decays.


# The ESSP Network Project

The Economic Score Service Provider (ESSP) Network Project aims to

	- develop economic mechanisms, 
	- a prototype implementation of Priorism, 
	- setup a test environment for evaluation and
	- conclude with a publication of test results.

The project duration is set to start in 2027 and finish in 2028.

    This page is being maintained as its primary source of information and status page.

*Current Status: **Ideation / Design***

Project Roadmap:

	1. Design (~80% done)
	2. Technical specifications
	3. Prototype implementation
	4. Test environment
	5. Results, conclusion and outlook


# How to transition from Capitalism to Priorism

> Work in progress; more information later.
