Welcome to our Ventur Wiki, the one-stop-shop for all things you need to know when it comes to development at Ventur. Here you'll find:

* Our roadmap
* Style guides
* Contributor guides 
* Ventur GitHub commit strategies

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

