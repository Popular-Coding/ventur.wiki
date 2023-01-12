Welcome to our Ventur Wiki, the one-stop-shop for all things you need to know when it comes to development at Ventur. Here you'll find:

* [A description of Ventur](https://github.com/Popular-Coding/ventur/wiki/Ventur-Wiki#ventur)
* [The Ventur Components](https://github.com/Popular-Coding/ventur/wiki/Ventur-Wiki#the-components-of-ventur)
* [Our roadmap](https://github.com/Popular-Coding/ventur/wiki/Ventur-Wiki#the-ventur-roadmap)
* [Contributor guides](https://github.com/Popular-Coding/ventur/wiki/Ventur-Wiki#contributing-to-ventur)

# [Ventur](https://ventur.network/)

## What Is Ventur?
Ventur is a business enablement parachain built on Substrate. The Ventur network is comprised of decentralized apps that support business processes such as:
* Credentialing
* Requests For Proposals and contracts
* Payments
* Subscriptions to Decentralized Autonomous Organizations (DAOs)
* Recruitment and Hiring
* Job Postings
* Crowdfunding
* Networking

### Perks of Being a Parachain
Because Ventur is built on Substrate, which means it is backed by all the security and transparency guarantees inherent to a blockchain, while having the flexibility and scalability of a [Polkadot Parachain](https://wiki.polkadot.network/docs/learn-parachains). 

Polkadot is also an open source ecosystem [seeing rapid growth in development activity](https://cointelegraph.com/news/polkadot-hits-all-time-high-in-development-activity). Not only are we excited to be a part of this growing community, we're excited for you all to help our products grow, as well. The goal of these guides is to help you help us, with an introduction to our visions for the future, and how we plan on achieving those goals. 

# The Components Of Ventur
## Pallets
### [NT-NFT](https://docs.ventur.network/pallet_ntnft/index.html)

The NT-NFT is the centerpiece of our network. Based on the [Uniques Pallet](https://crates.parity.io/pallet_uniques/index.html), it functions just as any other NFT might, except it is non-transferrable. Once an NFT is assigned to an account, it is theirs to keep until it is discarded. 

The primary use case for the NT-NFT is credentialing. As a business, you may restrict your Requests For Proposals to bidders only to bidders who have been certified with a certain DAO, or other organization. You can check for the presence of this NT-NFT, and know with certainty that they have earned the certification; it was not purchased or granted by anyone other than the certifying organization. This can give you peace of mind that your bidders are qualified. 

For details on implementation, functionality, and testing, check out the [source code](https://github.com/Popular-Coding/ventur/tree/wiki-dev-branch/pallets/nt-nft) and the [ReadMe](https://github.com/Popular-Coding/ventur/blob/wiki-dev-branch/pallets/nt-nft/README.md). 

### [Escrow](https://docs.ventur.network/pallet_escrow/index.html)

The Escrow Pallet allows you to set up an external account for the execution of a payment. With this pallet, you can create an account, fund it with individual or crowd-loaned funds, lock funds until the payment is executed, and finally execute a payment.

The Escrow Pallet empowers businesses by allowing them to more securely manage their payments, as well as open up payment contribution to communities or the general public. At the same time, the pallet protects the payee by guaranteeing the presence of funds before they perform the services. 

Check out our [source code](https://github.com/Popular-Coding/ventur/tree/wiki-dev-branch/pallets/escrow) for implementation details, and the [ReadMe](https://github.com/Popular-Coding/ventur/blob/wiki-dev-branch/pallets/escrow/README.md) for more information and details on testing. 

### [Payments](https://docs.ventur.network/pallet_payment/index.html)

The Payments Pallet draws funds from an individual or an escrow account, and executes payments in a single-lump sum, or executed in installments over a scheduled course of time. 

Take a look at our [source code](https://github.com/Popular-Coding/ventur/tree/wiki-dev-branch/pallets/payments) to see our implementation, and test it out yourself following the guide in our [ReadMe](https://github.com/Popular-Coding/ventur/blob/wiki-dev-branch/pallets/payments/README.md). 

### [RFP](https://docs.ventur.network/pallet_rfp/index.html)

With our RFP Pallet, businesses can publish Requests For Proposal and manage bids for work coming in from interested parties. RFP owners will be able to survey bids, negotiate proposals, and eventually accept a bid, kicking off the payment process. 

Here's our [source code](https://github.com/Popular-Coding/ventur/tree/wiki-dev-branch/pallets/rfp) and our [ReadMe](https://github.com/Popular-Coding/ventur/blob/wiki-dev-branch/pallets/rfp/README.md) for more information. 

## dApps

### Ventur Verified

### Subscription dApp

### RFP dApp

### Payroll dApp

### Hiring Portal

### Professional Networking dApp

# The Ventur Roadmap
### [Check out our Roadmap on GitHub](https://github.com/orgs/Popular-Coding/projects/6)

# Contributing to Ventur

We welcome all contributions to Ventur, but to keep our development consistent and efficient, we request that if you choose to help us, you follow these guidelines: 

## Ventur GitHub Flow

At Ventur, we intend to follow the [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)

### Branching Strategy

Our production code all lives on the `main` branch in our [GitHub Repository](https://github.com/Popular-Coding/ventur/tree/main). To commit your changes to our `main` branch, please develop on your own, separate branch. You can do this by calling: 

`git checkout -b <issue-name>-dev-branch`

Once you're ready, push your commit to GitHub, and submit a pull request to merge your branch into the `main` branch. Code review is required to merge code, so request the Popular Coding team members

* [Gryczka](https://github.com/Gryczka)
* [GinSiuCheng](https://github.com/GinSiuCheng)
* [d-z-o](https://github.com/d-z-o)
* [maciekzielonka](https://github.com/maciekzielonka)

as reviewers for the pull requests. Please describe the changes as well as your test plan when submitting your pull request. We will review the differential, and try to get back with comments within 24 hours. 

### Semantic Commits

Please follow [these style guidelines](https://www.conventionalcommits.org/en/v1.0.0/) when committing your code.

### Test Coverage

At Ventur, we know that a world that abandons testing abandons all hope for success and order, and instead plunges into a deep chasm of despair. That's why we strive for robust testing, which means manual end-to-end tests and extensive unit tests. For all of our pallets, we look to maintain a threshold of **75% test coverage**. Luckily, the `cargo tarpaulin` command will compile your code, run your unit tests, and tell you what amount of test coverage you've achieved. We have `cargo tarpaulin` running in our GitHub pipeline, but you're welcome to also run `cargo tarpaulin` locally on your command line. If your code lowers our test coverage, or if you cannot reasonably achieve at least 75% test coverage, please include explanations for why in your pull request. 

For manual e2e testing, you can look through some of our pallet ReadMes, such as [the one for our Payment Pallet](https://github.com/Popular-Coding/ventur/blob/wiki-dev-branch/pallets/payments/README.md), for a step-by-step walkthrough and examples for what we expect. 

### GitHub Actions

When you commit your changes to our repo, we will automatically run a series of actions to verify that merging your changes is safe. Here are the actions we run: 

* Run unit tests with `cargo test`
* Run test coverage check with `cargo tarpaulin -v`
* Verify code builds with `cargo check --release`. Verification occurs for Ubuntu and MacOS
* Verify docker builds with `docker-compose` and `docker build`
* Look for lint errors with `cargo clippy`
* Creates and pushes the image to Docker Hub

If any of the above steps fail, we will not be able to merge your changes into our `main` branch.

## Larger Changes

If you've any ideas for larger projects, or would like to take on a larger chunk of work, don't hesitate to reach out. You can reach out to any of the Popular Coding team:

* [Gryczka](https://github.com/Gryczka)
* [GinSiuCheng](https://github.com/GinSiuCheng)
* [d-z-o](https://github.com/d-z-o)
* [maciekzielonka](https://github.com/maciekzielonka)

or email Patrick at patrick@popularcoding.com to help coordinate how we can fit in your ideas into our roadmap. 