Combining ideas from Aragon discussions, Native discussions, NY blockchain week, CO Blockchain discussions, the literature (sources listed below), Vitalik Buterin, blockchains like Gitcoin, DAOs like Aragon, platforms like Wyzant, Github projects, and the community in general, we have the following draft of a simple DAO:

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

To be sustainable, funding must come directly from the DAO's products and/or services themselves. To be fair to customers and workers, we use an augmented token bonding curve and/or sponsorship and/or service fee combined funding mechanism:

**Augmented Token Bonding Curve**

We implement the augmented token bonding curve investment model published by our researchers in [Augmented Token Bonding Curve Investment Model](https://hackmd.io/@themathematicianisin/BkikbN2kr). This article is publicly viewable and commentable (no sign-in required! doesn't work on phone browser). We welcome your feedback.

**Sponsorship**

Any individual, business, or organization that feels they benefit from a project of the DAO can donate to the project fund in return for being featured on the DAO webpage as a sponsor.

For example, the tiers could be determined like the following: https://webpack.js.org

**Service Fee**

If the customer would like service in addition to open source software, they pay a monthly service fee to the project fund in return for monthly service.
 
For example, in the case of Disclosure Exchange:

1. Customer buys DISC30 token (dynamically updated cryptocurrency composition) --> smart contract --> 3rd-party custodial wallet

2. Customer pays .5% monthly service fee (+ any exchange/gas fees) --> smart contract --> project fund

3. Customer can withdraw funds anytime --> smart contract --> customer's wallet

4. Customer pays withdrawal fee --> smart contract --> project fund

**Q: How do we decide/redetermine rules/fees/distribution of project funds?**

**A:**

* Transparently

* Continuously at every time that incoming funds arrive to a project, based on [merit](https://github.com/disclosure-exchange/whitepaper/wiki/R&D#merit-system).

## Meritocracy

1. Any member of the DAO can create a project in the DAO by specifying:

i. the project repository

ii. the wallet address of the project fund

2. Any member of the DAO can become a project member (receive funds according to merit) by adding their wallet address to the project (if someone wants to contribute but not receive merit ratings/funds they can directly fork/PR/join the repository)

3. Contributors to projects/subprojects/.../milestones/tasks/subtasks constantly use their tokens as votes to determine % conviction which determines % Community funding which goes to said project/subproject/.../milestone/task/subtask/contributor (see https://medium.com/giveth/conviction-voting-34019bd17b10)

i. each project member's merit is determined based on their contributions (by some combination of voting/ratings/reviews/repository metrics)

ii. the project funds are distributed according to 

(project member's merit)/(sum of all project members' merits) = fraction of project funds received by project member

4. All of the above are displayed publicly on the DAO's website

## Voting Without Voting

The only way voting can be fair is if there are no votes involved. It is key that this process is continuous and self-amending:

1. Anyone makes a proposal anytime by:

i. sending a pull request to

or 

ii. making a fork/branch from

the current repository, associating it with a DAO project, and directly working on that.

2. Anyone votes for a proposal anytime by contributing to it. 

**The above by design addresses continuity, decentralization, consensus, futarchy, meritocracy, plutarchy, corruption (51% attack, collusion, nepotism, bribery, data abuse...), innovation, transparency, privacy, security (money laundering, sybil attack, prejudice, anonymity, single point of failure...), etc.**

## Other Use Cases
### I. "Decentralized Patreon" (*Currencyless* DAO)
*Q*: Say a musician wants to make a living as a musician, without depending on copyright restrictions/paywalls/producer contracts/expensive venues/tours/conforming to mainstream tastes. How do we connect musicians that actually care with audiences that actually care, without the middleman?

*A*: Well, the musician can create their own DAO using the funding and voting mechanisms described above, except there are no investors/tokens. Anyone can create a proposal (for example, concert/event times/dates/venues/collaborations) by forking the DAO (for example, to modify the calendar) and anyone can vote for any proposal by joining/contributing to that fork (for example, by rsvping/contributing subproposals), in other words the fork is just another DAO within the DAO (recursion! or fractal?).

### II. Decentralized Academy

Similar to Decentralized Patreon, except with:

A wiki for lecture content/student content (only page creators can edit their own pages, but anyone can create a page, and anyone can suggest edits).

A whiteboard/screenshare/chat-enabled chatroom for class/discussion use (anyone can post to chat, but only the teacher can toggle audio/whiteboard permissions).

### III. Reversing the debt/war/oppression cycle

### IV. Redefining countries

### V. Retirement Investments

## Resources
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