Combining ideas from the Blockchain Training Conference, Aragon discussions, Native discussions, NY Blockchain Week, CO Blockchain discussions, the literature (sources listed below), Vitalik Buterin, DAOs like Aragon, platforms like Wyzant, Github projects like Gitcoin, and the community in general, we have the following design of a simple DAO:

## Membership
A member of the DAO is 
anyone who contributes
1. funds 
and/or 
2. work.

Anyone can become a member by
1. buying tokens 
and/or 
2. PR/forking/creating any project and working on it.

## Funding

To be sustainable, funding must come directly from the DAO's products and/or services themselves. To be fair to investors/customers and workers, we use the funding mechanism published by our researchers in [Augmented Token Bonding Curves](https://hackmd.io/@themathematicianisin/BkikbN2kr). This article is publicly viewable and commentable (no sign-in required! click anywhere then click speech bubble to comment). We welcome your feedback. 

As an interesting sidenote, this article proved that you can tell whether a currency is fully backed by its reserve by checking whether it satisfies R < C(R)p(R), which is only known to happen when R = aC^k. 

Basically, Augmented Token Bonding Curves are a way to create an economically self-sustaining organization, by rewarding contributors with:
1) tokens whose value is tied to a good/service, in return for purchase of tokens
2) the development of said good/service, in return for funding of projects.

Anyone can contribute at any time, either as an investor or worker. Investors contribute funds to the organization's 
1) Reserve Fund 
2) Project Fund

with the funds split as follows:

### Goods
For organizations providing goods, investments are split in a 

𝜆 : 1−𝜆

Reserve:Project ratio 

set by the organization (for example, .1:.9 is fitting for an early-stage startup expecting high returns, while .5:.5 would be fitting for a mature startup with positive cash flow).

### Services
For organizations providing services, investors pay a

1−𝜆%

annual service fee

on their purchased token holdings to the Project Fund (for example, 6% annually is reasonable for an index fund).

Finally, tokens are a currency, as they can be:
1) Store of Value - redeemed for the underlying asset (**Equity**) 
2) Medium of Exchange - exchanged for other tokens (**Currency**)
3) Unit of Account - used to purchase goods/services (**Utility**)

## Meritocracy

**Q: How do we allocate resources optimally?**

**A:**

* Transparently

* Every time incoming funds arrive to a project, based on merit.


**Step 1** 

Any member of the DAO can create a project in the DAO by specifying:

i. the project repository

ii. the wallet address of the project fund (in, say, a readme file)

**Step 2**

Anyone can become a project member (receive funds according to merit) by adding their wallet address to the project (by, say, forking the project and updating the readme). 

**Step 3** 

Members of a project (they choose which fork to use) continuously use their tokens to signal % merit (support) for the subprojects. The % of incoming project funds received by a subproject is equal to the current % merit held by the subproject (see [Optimization of Resource Allocation](https://hackmd.io/@themathematicianisin/SyLhKHCWS)):

_subproject's merit ÷ sum of all subprojects' merits = incoming funds to subproject ÷ incoming funds to project_

**Step 4**

This is applied recursively to each DAO/project/subproject/…/task/subtask/contributor.

## Voting by Contributing
The only way voting can be fair is if there are no votes involved. It is key that this process is continuous and self-amending:

1. Anyone makes a proposal anytime by creating a project for it and directly working on it.

2. Anyone votes for a proposal anytime by contributing to it. 

**The above by design addresses continuity, manipulation, enforcement, decentralization, consensus, futarchy, plutocracy, meritocracy, corruption (51% attack, collusion, nepotism, bribery, data abuse...), innovation, transparency, privacy, security (money laundering, sybil attack, prejudice, anonymity, single point of failure...), etc.**

What if two projects conflict? This is a question of ownership (see [Questions](https://hackmd.io/@themathematicianisin/SyLhKHCWS#Questions)), basically:

## Ownership

It's not about **ownership** of a product, but **competence** of the teams building the products:

1. Each creator owns the particular instance they built.
2. Investors (through the token bonding curve) are funding the competence of the team building the product, not the product itself.
3. This will take us to the [Future of Ideas](http://www.the-future-of-ideas.com/download/lessig_FOI.pdf).
4. Good behavior is enforced by transparency:
 - Lawyers -> fact checkers and provers
 - Bad actors get shunned (no one wants to do business with them)

## Other Use Cases
### I. "Decentralized Patreon" (*Currencyless* DAO)
*Q*: Say a musician wants to make a living as a musician, without depending on copyright restrictions/paywalls/producer contracts/expensive venues/tours/conforming to mainstream tastes. How do we connect musicians that actually care with audiences that actually care, without the middleman?

*A*: Well, the musician can create their own DAO using the funding and voting mechanisms described above, except there are no investors/tokens. Anyone can create a proposal (for example, concert/event times/dates/venues/collaborations) by forking the DAO (for example, to modify the calendar) and anyone can vote for any proposal by joining/contributing to that fork (for example, by rsvping/contributing work), in other words the fork is just another DAO within the DAO (recursive! and self-similar).

### II. Decentralized Academy

Similar to Decentralized Patreon, except with:

A wiki for lecture content/student content (only page creators can edit their own pages, but anyone can create a page, and anyone can suggest edits).

A whiteboard/screenshare/chat-enabled chatroom for class/discussion use (anyone can post to chat, but only the teacher can toggle audio/whiteboard permissions).

### III. Reversing the debt/war/oppression cycle

### IV. Redefining countries

### V. Retirement Investments

## Resources
* [Decentralizing Decentralization](https://github.com/vkli/BTC2019)
* [Optimal Resource Allocation](https://hackmd.io/@themathematicianisin/SyLhKHCWS)
* [Conviction Voting](https://medium.com/giveth/conviction-voting-34019bd17b10)
* [Augmented Token Bonding Curve Investment Model](https://hackmd.io/@themathematicianisin/BkikbN2kr)
* [Mechanism Design](http://www.cs.columbia.edu/coms6998-3/lecture1-auctions.pdf)
* [Gibbard's Theorem](https://www.eecs.harvard.edu/cs286r/courses/fall11/papers/Gibbard73.pdf)
* [Social Choice Theory](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-254-game-theory-with-engineering-applications-spring-2010/lecture-notes/MIT6_254S10_lec21.pdf)
* [Deep Dive: Augmented Bonding Curves](https://medium.com/giveth/deep-dive-augmented-bonding-curves-3f1f7c1fa751)
* [Rewriting the Story of Human Collaboration (or, an Introduction to Token Bonding and Curation Markets)](https://blog.goodaudience.com/rewriting-the-story-of-human-collaboration-c33a8a4cd5b8)
* [Continuous Organizations whitepaper](https://github.com/C-ORG/whitepaper)
* [Bancor Protocol](https://storage.googleapis.com/website-bancor/2018/04/01ba8253-bancor_protocol_whitepaper_en.pdf)
* [A DAO Story](https://youtu.be/50KHNELfxtA)
* [Native](https://app.nativeproject.one/)
* [Colony](https://docs.colony.io/colonynetwork/whitepaper-tldr-tasks/#rate)
* [Explanation of DAICOs](https://ethresear.ch/t/explanation-of-daicos/465)
* [How the ASF Works](http://www.apache.org/foundation/how-it-works.html)
* [Futarchy (Vitalik Buterin's website)](https://vitalik.ca/general/2019/04/03/collusion.html)
* [Nested Multisigs: Or Turtles All the Way Down](https://medium.com/odyssy/nested-multisigs-or-turtles-all-the-way-down-61b56368f9a0)
* [BUIDL Academy](https://forum.buidl.academy/)
* [Patreon](https://www.patreon.com/)
* [Gitcoin](https://gitcoin.co/)
* [Wyzant](https://support.wyzant.com/hc/en-us/articles/208804266-Tutor-Payment-Policies)
* [Autark](https://github.com/AutarkLabs/flock/blob/autark-proposal/teams/Autark/2019Q1-2.md)
* [Aragon Governance](https://wiki.aragon.org/documentation/governance/)