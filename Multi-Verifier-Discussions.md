# Challenges in building Mutliple Verifier System

As Attesters evolve, they are getting complex. Essentially Attesters are moving towards Composite Attesters.

For Appraisal of Evidence from Composite Attesters needs Multiple Verifiers to work in coordinated manner.
Please refer to PR [23](https://github.com/ietf-rats/draft-deshpande-multi-verifier/pull/23) for a complete motivation behind need for Multiple Verifiers.

Building a Multi Verifier System pose many challenges. Few are highlighted below:

## Capability Discovery
Composite Attester is a collection of many Component Attesters. Each Component Attester may have their own Root of Trust and thus own Attesting Environment, different set of Evidence Claims. When the Evidence from a Composite Attester is received by a Lead Verifier (in a Hierarchical Pattern) or the first Verifier in a Cascaded Pattern, the Verifier needs to have the correct information about the capabilities of all the Verifier to which it can communicate. Only then it can forwards component Attester Evidence (in Hierarchical Pattern) or the Composite Evidence (in a Cascade Pattern ), to the correct Verifier. The capability discovery should be through a suitable API which a Verifier may be able to query to other Verifiers. 

One of the requirement that may come up from this document, may be to identify suitable standards based discovery protocol, that may help the community in setting up a Discovery mechanism in an Inter-Operable manner.
 
## Trust Relationship

There are three levels of Trust:
1. Evidence Trust
A Composite Attester Evidence comprise of many Component Attester Evidence combined together. How an aggregator trust each of the Component Evidence to form a Composite Attester Evidence is driven by other standards and is Out of Scope for this document and the IETF Draft.

2. Trust among Verifiers - in a MultiVerifier System
In order for Appraisal of Evidence from a Composite Attester, Multiple Verifiers needs to work in a coordinated manner. It is essential how communicating Verifiers trust each other.

3. Trust between Verifier/Verifiers and Relying Party

## Signalling and Message Exchange

## Security of Messages

## Privacy of Information

## Requirements of New Conceptual Messages





