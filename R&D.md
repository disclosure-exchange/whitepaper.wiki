Combining ideas from Aragon discussions, Native discussions, NY blockchain week, CO Blockchain discussions, the literature (sources listed below), Vitalik Buterin, blockchains like Gitcoin, DAOs like Aragon, platforms like Wyzant, Github projects, and the community in general, we have the following draft of a simple DAO:

## Funding

To be sustainable, funding must come directly from the DAO's product and/or service itself. To be fair to customers and workers, we use a combined sponsorship/service fee funding mechanism:

**Sponsorship**

Any individual, business, or organization that feels they benefit from this can donate to the DAO project fund in return for being featured on our webpage as a sponsor.

For example, in the case of Disclosure Exchange the tiers could be determined like the following: https://webpack.js.org

**Service Fee**

If the customer would like additional services besides the OSS software, they can pay a monthly service fee to the DAO project fund in return for monthly service.
 
For example, in the case of Disclosure Exchange:

1. Customer pays cryptocurrency + .5% monthly service fee (+ any exchange/gas fees) --> smart contract --> project fund

2. Customer receives DISC30 cryptocurrencies (dynamically updated) --> smart contract --> 3rd-party custodial wallet

3. Customer can withdraw funds anytime --> smart contract --> customer's wallet

4. Customer pays withdrawal fee --> smart contract --> project fund

**Q: How do we decide/redetermine rules/fees/distribution of project funds?**

**A:**

* Transparently

* Monthly at the time of smart contract creation/renewal, based on current [merit](https://github.com/disclosure-exchange/whitepaper/wiki/R&D#merit-system).

**Free Open Source Code:**
 
* attracts customers and contributors

* solves single-point-of-failure

* allows for [merit system](https://github.com/disclosure-exchange/whitepaper/wiki/R&D#merit-system)

* solves HR/customer service/regulation/bureaucracy

* is transparent

For example, in the case of Disclosure Exchange: 

For usability and the above reasons, we will provide the free open source code for dynamic indexing and optimal trading of DISC30 in the form of a GUI that the customer can download and run themselves. 

**Service Fee-Based Service:**

* saves time for customers

* attracts founders/servicers

For example, in the case of Disclosure Exchange:

If the customer does not wish to create their own 130 api keys with 130 exchanges, and would like the dynamic indexing and optimal trading to be continuous and automated, they can pay a 0.5% monthly service fee in return for this service. Since 

i. the service fee is a percentage of the customer's fund holdings

ii. the service is renewed monthly

iii. Disclosure Exchange will be a registered investment advisor with the SEC

iv. the registration is subject to renewal

all parties are incentivized to achieve a positive sum outcome through a series of checks and balances.

**Terms of Use**

The only terms of use are: 

* customer agrees to abide by the software license and/or pay the DAO

* DAO agrees to pay the contributors/servicers

* contributors/servicers agree to deliver the product/services

**This solves sustainability, paywalls, ads, middlemen, ponzi schemes, etc, is fair to sponsors/customers/found/team members, and allows us to keep our code open source and free, and our service ideal-driven and quality-focused.**

## Merit System

* Project funds are distributed among workers according to the above smart contracts, which are:

i. viewable only by the parties of that smart contract (on say, a Github repository or Google doc or private server)

ii. renewed monthly based on merit (for example, see how contracting platforms like Gitcoin, Wyzant, Colony, etc. work)

* A "worker" is defined as: any member of a smart contract's repository who has committed to delivering a specific result described in that repository (for example, see how Aragon Flock proposals like Autark work). This includes admins, devs, advisors, and the customer for that smart contract (outsiders can contribute forks/pull requests to projects, they just don't have to deliver any results, nor do they have to be rewarded).

* An admin must create the DAO's smart contract Github page or Google Drive or private server and put the smart contracts into repositories so they can manage members (customers and workers).

* All workers in a particular smart contract repository can rate/review each other any time by posting it as a comment in that repository.

* The DAO's smart contract Github page admin doesn't have to follow this rule, but there are strong reasons for them to base their decisions on it:

"worker's current average rating / sum of all average ratings = worker's share of new smart contract's transaction fees"

* All workers’ repositories/histories/reviews/ratings are connected to their Github profile, so unsatisfactory ratings make them a LOT less competitive relative to the plethora of highly rated customers and workers out there.

## Voting

The only way voting can be fair is if there are no votes involved. It is key that this process is continuous and self-amending:

1. Anyone makes a proposal anytime by:

i. sending a pull request to

or 

ii. making a fork/branch from

the current repository and directly working on that.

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
* [Mechanism Design](http://www.cs.columbia.edu/coms6998-3/lecture1-auctions.pdf)
* [Gibbard's Theorem](https://www.eecs.harvard.edu/cs286r/courses/fall11/papers/Gibbard73.pdf)
* [Social Choice Theory](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-254-game-theory-with-engineering-applications-spring-2010/lecture-notes/MIT6_254S10_lec21.pdf)
* [Deep Dive: Augmented Bonding Curves](https://medium.com/giveth/deep-dive-augmented-bonding-curves-3f1f7c1fa751)
* [Rewriting the Story of Human Collaboration (or, an Introduction to Token Bonding and Curation Markets)](https://blog.goodaudience.com/rewriting-the-story-of-human-collaboration-c33a8a4cd5b8)
* [Continuous Organizations whitepaper](https://github.com/C-ORG/whitepaper)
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