# The Hard Part of Cryptographic Agility Is Saying Goodbye

*Introducing stronger cryptography is only half the challenge. Retiring the old mechanisms is the other.*

**By Dmitry Izumskiy**

In 2006, NIST urged a rapid move away from SHA-1 for digital signatures. A public collision followed in 2017. In 2020, researchers demonstrated a chosen-prefix collision with more serious implications for certain signing applications. NIST's target for completing its transition away from the remaining SHA-1 uses is December 31, 2030. That is nearly a quarter-century from the early warning to the final transition target. [NIST's timeline](https://www.nist.gov/news-events/news/2022/12/nist-transitioning-away-sha-1-all-applications) and the [chosen-prefix research](https://www.usenix.org/conference/usenixsecurity20/presentation/leurent) tell different parts of that story.

That timeline does not mean every use of SHA-1 was exposed in the same way. A collision does not break every application, and many stopped using SHA-1 years ago. Still, the long tail should feel familiar to anyone who has maintained a production system. Cryptography settles into certificates, device firmware, file formats, partner integrations, and processes that nobody wants to interrupt. Replacing the library call is often the easy part.

That is the question behind *cryptographic agility*: when a mechanism becomes unacceptable, can we replace it everywhere that matters, and can we make the old path stop working? NIST's [crypto agility guidance](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) treats this as a problem spanning software, hardware, protocols, and operations. An algorithm menu helps engineers start the migration. An enforceable cutoff finishes it.

## Follow one request

Imagine a fleet of devices that signs a challenge to prove its identity. An identity service checks that proof and issues a short-lived access token. An API accepts the token and performs an action. There are at least three cryptographic decisions here: how the device proves its identity, how the service signs the token, and how the API decides which signatures to trust. The connection between them has its own protection.

Now the identity service replaces its token-signing mechanism. It publishes a new public key and starts issuing tokens under a new profile: a named set of signing rules and trusted keys. The API is updated to accept them. The rollout dashboard turns green.

But the API still accepts tokens signed under the old profile to give existing tokens time to expire. If the old signing key is exposed, or the old signature mechanism becomes vulnerable, that compatibility path can still authorize an action. New tokens being issued securely does not change what the API will accept from an attacker.

JSON Web Key Sets make a useful example because they are built for publishing multiple keys during rollover. A token's `kid` value helps find a key; it does not grant permission to use that key. The `alg` header is also supplied with the token. The verifier must apply its own policy for the issuer, the key, and the allowed algorithm. [RFC 7517](https://www.rfc-editor.org/rfc/rfc7517.html#section-4.5) describes `kid`, while [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html#section-3.1) requires the verifier to control acceptable algorithms and bind a key to one algorithm.

Planned rollovers can need an overlap period. Make that period explicit, stop issuing under the old profile, and know when the last legitimate old token will expire. A compromised key may call for an immediate cutoff instead. Either way, somebody has to own the moment when the API begins saying no. If the old verifier stays enabled indefinitely, the migration stays unfinished.

## Post-quantum migration widens the map

In 2024, NIST approved three post-quantum standards: ML-KEM for key establishment, and ML-DSA and SLH-DSA for digital signatures. Its [2026 transition report](https://csrc.nist.gov/pubs/ir/8547/final) sets out the move away from quantum-vulnerable public-key standards. These algorithms serve different jobs; there is no single switch marked “post-quantum.” [NIST's standards announcement](https://csrc.nist.gov/News/2024/postquantum-cryptography-fips-approved/) explains the distinction.

Return to the device fleet. Upgrading the connection's key exchange can protect that part of a session, but the device might still prove its identity with a classical signature rooted in hardware. The identity service might still sign access tokens with a classical key. Firmware updates might depend on another signing chain entirely. Each of those paths has a different owner, replacement schedule, and failure mode.

A useful inventory follows the whole trust path. List the signer, verifier, trust root, key format, and lifetime for each important action. Ask which devices can receive new firmware, which roots are fixed in hardware, and which partners still require an old format. A product can honestly support a post-quantum connection while other parts of its identity and update path remain classical. Say which part has changed.

The physical limits matter, too. New keys and signatures can be larger. A message field, secure element, or firmware image that was sized around an older mechanism may need redesign. Some hardware roots cannot be changed remotely. In those cases, agility includes a plan to replace equipment or retire the affected function. A configuration flag cannot give a chip a capability it lacks.

## Give the old path an end date

A workable migration starts with a policy the relying party can enforce. For each operation, name the minimum acceptable cryptographic profile: the permitted identity roots, proof and signature mechanisms, key formats, and, where relevant, key establishment. The choice must be authenticated as part of the exchange. A client cannot raise its own assurance level by putting a new profile name in an unsigned field.

Then move the fleet in stages. Prepare replacement keys and roots, verify them independently, and test the new profile with a small group. Allow a bounded period of coexistence where the threat permits it. Stop issuing old credentials. Let legitimate short-lived credentials expire, or revoke them when waiting is unsafe. Finally, require the new profile at every verifier that can authorize the action. [NIST's guidance](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) and [RFC 7696](https://www.rfc-editor.org/rfc/rfc7696.html) both emphasize that operational transition and deprecation are part of agility.

An emergency can compress that sequence. If the old key is stolen or a practical attack appears, a comfortable overlap may be the wrong choice. The system might have to fail closed while devices are re-enrolled or replaced. It helps to make that decision before the emergency, when the tradeoffs can still be discussed calmly.

Retirement also needs a precise meaning. A stored document may still need historical verification with an old hash or signature. That is different from accepting the old mechanism to approve a *new* request. [NIST makes this distinction](https://www.nist.gov/news-events/news/2022/12/nist-transitioning-away-sha-1-all-applications) in its SHA-1 plan: information protected before the termination date may still need to be handled afterward. The security boundary is what an old proof is allowed to do today.

## Make change part of the architecture

Much of the machinery already exists. Many IETF protocols have algorithm identifiers and transition mechanisms; JWKS supports key rollover. NIST's crypto agility guidance covers inventory, policy enforcement, automated discovery, and deployment. [RFC 7696](https://www.rfc-editor.org/rfc/rfc7696.html) and the [NIST guidance](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final) describe these pieces. The architectural challenge is connecting them so cryptographic change becomes a routine, policy-driven operation.

That means distributing the policy each verifier must enforce, tracking which components have moved, and setting a date for refusing the old path. We should measure the time from approving a replacement to the last verifier rejecting the retired mechanism. Migration latency is a property of the system, much like recovery time.

The mechanisms that distribute cryptographic policy and authorize changes must themselves remain trustworthy throughout the transition.

Quantum computing motivates today's transition. AI-assisted cryptanalysis could shorten the warning time for a future one; that is a possibility to plan for, not a claim that a particular algorithm has fallen. Cryptographic agility deserves a place in a system's nonfunctional requirements, alongside availability and resilience.

## Test the refusal

Teams usually test that the new path works. The more revealing test is to submit an otherwise valid request through the retired path after cutover. Does the API reject a token signed by the old key? Does a stale device root still pass enrollment? Can a client omit one required proof from a hybrid design and be accepted anyway? If a rollback is needed, does it return to a profile that is still approved?

Those tests are often less glamorous than a demonstration of a new algorithm. They tell us whether the change reached the final verifier, where it counts. They also expose dependencies that an inventory missed: an old service instance, a partner endpoint, a recovery path, or a device that never received the update.

SHA-1's long retirement is a warning about those dependencies. Post-quantum migration gives us the chance to handle them deliberately. For every new cryptographic profile, write down who will deploy it, who will enforce it, and when the old one will stop authorizing new actions. The last date is the one that shows whether the migration is finished.

## An open question

What would security architecture look like if cryptographic change were a normal operating condition? How far can we automate the introduction and retirement of cryptographic mechanisms while keeping the protections they provide?

I plan to explore individual protocols and their existing building blocks in follow-up articles. I would welcome examples, disagreements, and hard cases from engineers doing this work.
