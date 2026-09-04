1. Introduce the terms sub-entity, layer and others terms and add them to glossary and refer to RFC9334 for their precise definition.

2. Clarify Shape of Attester, Agree other comment on Section 2.

On Section 3 comment:

`On a related note, the two use cases given are not mutually exclusive. Quite the opposite, in fact. The one in 3.2 would very likely be combined with 3.1. Worth calling this out in the text, I think.` 
Team will not incorporate this, as it will be confusing and rat hole to say why two use cases, and also we want to avoid complexity in reference use cases..

Team Agrees that Confidential Computing” and “TEE” terms are  NOT to be defined here, as it is inside Reference Use Cases...

TEE may be expanded to Trusted Execution Environment(TEE) to make it more clear.

Dangling object (Attester/RP) Commment is followed from convention used in RFC 9334, Reference Use cases.

Section 4 Comments.

Add inside Glossary: Composite Device ( Refer to RFC 9334)
Layered Attester (Refer to RFC 9334)

Add CE inside the term itself rather than adding explaination

Section 5:

the term Component Verifier is too long to be inside the picture and also CV does not convey much so we drop the comment

`Section 5.1 has no mention of signing of PARs or AARs. Should the PARs be signed by CVs? Will the Lead Verifier check those signatures? Does the Lead Verifier sign the final AAR (seems to me that it must do).`

Agree that Section 5.1.3 Trust Relationship shallcover signing of PAR(by CE) and AAR (by LV)

`In 5.1.3, does every CV always have to trust the Lead Verifier?`
Yes, we will go with this assumption ONLY. For now!!!


---

`In the cascade pattern, there’s no mention of whether the intermediate PARs need to be signed and/or integrity checked as they propagate around. (Again, the sec-cons has stronger statements on this, but it’s a jarring omission at the point of describing the topology).`
For this comment, we will ONLY Reference Security Section!!!

Last paragrpagh of Section 5.2 ==> Add a reference to Verifier Discovery Example!!!

SubHeading Comments is a Valid Comment, we will address it

---

Section 8 Comments Needs More Careful Consideration!!!