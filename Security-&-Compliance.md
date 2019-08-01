Date: Aug 1 2019 \
Author: Paul Greene \
Job Title: [DevOps Team Lead](https://www.linkedin.com/in/prdgreene) \
Site: https://www.pgdevconsulting.com

_This writing is from a DevOps perspective based on personal job experience over the years & is a high level overview on how companies handle security and compliance. To give a little background, I've directly dealt with PCI Compliance, SOC 2 & SOX since 2009 across various companies._

In many organizations there's a lot of rules in place to ensure data is protected, to ensure clients don't get ripped off, to ensure companies are being honest & transparent with their financials and more. The way these different security initiatives are formally enforced are through compliance rules and audits such as PCI (various levels depending on the number of transactions you're dealing with), SOCI, SOCII & so on.

How many have you been in a situation where seemingly last minute you're informed that there's an audit happening internally to prep for the external audit, then people scramble to try to resolve any outstanding items on a checklist? 

In most companies that are more focused on new features as opposed to tech debt this is always a pain. A lot of these compliance rules seem to stem from a different time when infrastructure was in a data center & they don't always seem up to date with the ever changing technical landscape. \
For example rules that are focused on 'server' account security when you're infrastructure is in the cloud and servers are ephemeral. 

Yes server hardening is always a good goal, however that means nothing in the cloud if someone were to gain access to your admin account and can wreak havoc on all your virtual servers or set up new ones in a different region to mine for crypto-currencies. Using AWS as an example, what do you think is more important? Ensuring your IAM Users, Groups, Roles, Policies & ACLs are locked down or that your ephemeral EC2 instance users are locked down? Again, both are important but I would put higher priority on IAM security.

## Pain Points
Back to the pains of trying to follow & implement compliance rules \
1st pain point? Interpretation of these compliance rules \
2nd pain point? Trying to implement changes that directly impact the way developers and teams access resources (you end up losing a lot of friends) \
3rd pain point? Trying to get these changes implemented in time within on-going sprints that already have other 'higher' priorities in place

## Good Approach Guidelines
To handle compliance, this is a good approach 
* Define the goals & create the tasks, PBIs, Features however you normally plan your work in sprints or kanban 
* Ensure ownership is clearly defined, with deadlines
* For any larger tasks related to compliance that have not yet been implemented - let's say you need to implement database user auditing so that you know who is performing what action in your production databases at any time, are able to provide a log for these actions which are pushed to a centralized log store... ensure you create a tech plan, then execute & write supporting documentation 
* Don't get hung up on the tools - yes good tooling is important, but the priority is to meet the compliance rules regardless of how you do it (which should be defined in your tech plan)
* With any new projects, code or infrastructure ensure you are designing with best security practices in mind so that when the time comes where you need to be PCI Compliant you won't be stuck with as much tech debt related to security

Remember just because you are developing in the cloud such as AWS which also has to meet security standards and compliance, this does not automatically alleviate the need to do this with your code and infrastructure.

## Useful Links
* https://aws.amazon.com/blogs/security/tag/compliance-reports/
* https://security.berkeley.edu/secure-coding-practice-guidelines
* https://aws.amazon.com/blogs/apn/the-5-pillars-of-the-aws-well-architected-framework/
* https://www.datadoghq.com/blog/monitoring-101-alerting/

