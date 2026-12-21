# Fork-choice Enforced Inclusion Lists (FOCIL)

> [!WARNING]
> This covers an active research area. It may be out of date by the time you read it, and the design around inclusion lists is still changing.

## At a glance

| Item | Value |
| - | - |
| EIP | [EIP-7805](https://eips.ethereum.org/EIPS/eip-7805) (Draft) |
| Fork status | Declined for Inclusion (DFI) for Hegotá on 2026-12-10, after the champions withdrew support ([ACDC #193, 29:53](https://www.youtube.com/watch?v=iCCCBlbWUVA&t=1793s)) |
| Consensus layer | Heze (`specs/heze`) |
| Execution layer | Bogota (`engine/bogota.md`) |
| Related | [ePBS](/wiki/research/PBS/ePBS.md) (EIP-7732, Gloas) |

## Summary

FOCIL ([EIP-7805](https://eips.ethereum.org/EIPS/eip-7805)) is a censorship-resistance mechanism. Each slot, a small committee of validators publishes inclusion lists (ILs) built from their own view of the public mempool, and builders have to produce execution payloads that satisfy those lists. Attesters enforce this through fork choice, so a single proposer or builder no longer decides alone what gets included.

The reason it exists is Proposer-Builder Separation (PBS). Block construction has moved to a handful of specialized builders, and FOCIL puts the inclusion guarantee in the consensus protocol instead of relying on those builders to behave.

In short:

- **IL committee:** each slot a committee of validators is selected. Every member signs and gossips an inclusion list based on its local mempool.
- **Propagation:** validators receive, store and forward the lists. The next slot's proposer, builders and attesters collect whatever is available.
- **Building:** the builder's payload has to satisfy the IL conditions. A missing transaction must be included if there is room for it and it can validly be appended.
- **Enforcement:** attesters won't extend a payload that fails the IL conditions. The beacon block can still become canonical, but its execution payload is left empty for that slot.

## Motivation

Ethereum's credible neutrality rests on a goal: valid transactions that pay the required fees should be included once there is room, whoever sent them. FOCIL pursues that goal through conditional inclusion, not an unconditional guarantee.

Historically the validator set backed this up. Each proposer built its own payload from its own mempool, so censoring a transaction for long meant influencing a large share of proposers. PBS changed that. Validators now outsource payload construction to builders, mostly through MEV-Boost, an out-of-protocol marketplace connecting proposers, builders and relays. That cuts the computational burden on validators and makes block building more competitive, but it also leaves transaction selection and ordering with a small number of sophisticated builders.

So whoever controls block construction has a lot of say over what is included. Regulatory pressure, economic incentives or coordination among the dominant builders could add up to systematic exclusion. Local block building used to be the fallback, because another proposer could include what one proposer skipped. That fallback is weaker when most proposers outsource.

Censorship resistance therefore can't hinge on any one builder's willingness to include a transaction. It has to be enforced regardless of what the builder wants. There's also an argument for doing it early: a protocol-level baseline is easier to establish before censorship is widespread than to bolt on after centralization has set in.

Inclusion lists are the general tool for this. Validators pick transactions, and builders are required to account for them. FOCIL's twist is to enforce that requirement in fork choice, which avoids forcing every proposer back to local block building.

### Earlier designs

**EIP-7547 (Inclusion Lists).** The proposer builds an inclusion list, and the next block's builder must include its transactions. The proposer commits to a set of transactions without building the whole payload. The catch is the forward-inclusion design: lists are enforced one slot later, which adds timing complications and possible incentive problems.

**Protocol-Enforced Proposer Commitments (PEPC).** A more general idea. Proposers register arbitrary commitments (full block construction, transaction inclusion, other outsourced execution work) and the protocol enforces that outside parties satisfy them. FOCIL is narrower: it only covers transaction inclusion, through a committee. See [PEPC research](/wiki/research/PBS/PEPC.md).

**Block co-creation.** Proposers and builders jointly decide block contents, keeping builder specialization while giving proposers or other validators real influence over inclusion. FOCIL instead keeps the inclusion constraints separate from block building: committee members publish lists on their own, and consensus enforces them.

## Design properties

### Committee-based

A single proposer writing the list would be an easy target for bribery or coercion. FOCIL uses a committee, and each member builds a list independently from its own mempool view. An attacker has to reach every member, and one member failing to participate barely matters. The security assumption is 1-out-of-N honesty: at least one committee member has to include the transaction.

### Fork-choice enforced

A builder can't ignore the lists and still expect honest attesters to build on its payload. If the payload fails the applicable IL conditions, attesters pick the `EMPTY` branch instead of `FULL`. The beacon block itself isn't invalidated, only its payload goes unextended. Consensus keeps making progress, and a payload that breaks the inclusion rules doesn't become canonical.

### Same-slot

Lists for slot N are built and gossiped while the builder is preparing the slot N+1 payload, so transactions submitted during slot N can still be covered. Forward inclusion lists like EIP-7547 wait an extra slot.

### Conditional inclusion

Not every IL transaction has to appear in every payload. A builder may leave one out if:

- the payload has hit its gas limit,
- the payload has hit its size limit, or
- the transaction can't validly be appended to the end of the payload.

The size case is separate from gas, since a transaction can fit in the remaining gas and still overflow the size limit. Without this escape hatch, one unappendable transaction could make an otherwise valid payload impossible to build.

### Anywhere-in-block

FOCIL doesn't say where in the payload IL transactions go. Builders order things however they like as long as the conditions hold. That keeps the existing builder market intact, and it gives nobody a reason to set up an off-protocol market for positions.

### No explicit incentives

Committee members get no reward. The design leans on the honesty assumption alone, because a separate fee or reward mechanism would add protocol complexity the security property doesn't need. The cost is that participation depends on existing validator incentives and a bit of altruism.

## Roles and slot timeline

The mechanism spans two slots. Committee members create lists during slot N, and those lists constrain the payload proposed in slot N+1.

| Participant | Responsibility |
|---|---|
| **IL committee** | 16 validators, each responsible for proposing an inclusion list in its assigned slot. |
| **Validators** | Receive, validate, store and forward inclusion lists, and track equivocation evidence. |
| **Builder** | Collects inclusion lists and builds a payload that satisfies them. |
| **Proposer** | Selects an execution payload bid and proposes the beacon block that contains it. |
| **Attesters** | Check whether the payload satisfies the IL constraints and feed the result into fork choice. |
| **Execution client (EL)** | Supplies transactions for lists and evaluates whether a payload satisfies them. |

### Slot N: building and gossiping lists

At the start of slot N, each assigned committee member builds a list from its local view of the public mempool. First it decides which block to build against:

- If the slot N execution payload has been processed and confirmed as head, it uses that block.
- Otherwise it uses the local head from `get_head()`.

It then calls `ExecutionEngine.get_inclusion_list()` to get pending transactions from its execution client and assembles an `InclusionList` with:

- `slot`: the slot the list is for
- `validator_index`: the committee member proposing it
- `dependent_root`: the root that ties the list to the right consensus-chain view
- `transactions`: the selected transactions

The list is signed with `DOMAIN_INCLUSION_LIST_COMMITTEE` and broadcast as a `SignedInclusionList` on the inclusion-list gossip subnet. The deadline is `get_inclusion_list_due_ms()`, computed from `INCLUSION_LIST_DUE_BPS = 7500`, or 75% of the slot. With 12-second slots that is about 9 seconds.

### Slot N: validation and the view freeze

Every validator that receives a list validates it at the consensus layer before storing and forwarding it. The checks cover the slot and transaction-list size, the dependent block and root, committee membership and the BLS signature, among other gossip rules. Transactions aren't executed here. The execution layer evaluates them later.

Validators also watch for equivocation. If a member publishes conflicting lists for the same slot and dependent root, it is marked as an equivocator and its lists drop out of the inclusion-list view.

At roughly 9 seconds the view freezes, which separates timely lists from late ones. After that:

- newly received valid lists are marked untimely,
- validators keep storing and forwarding them,
- equivocation evidence keeps being recorded,
- the timely view attesters use stops growing.

Gossip validation ignores lists for any slot other than the current one. Nodes that missed a list can recover it through the retention and request mechanisms described under Networking.

### Slot N: the builder's view

For the rest of slot N the builder keeps collecting lists, including valid ones that arrived after the freeze. The builder and the attesters end up working from different views:

- The builder uses every valid, non-equivocating list it has seen, timely or not.
- Attesters judge the payload against the timely lists they received before the deadline.

The builder builds a payload that satisfies its view and sets `inclusion_list_bits` in its bid, with one bit per committee member showing whose lists it covered. If it is missing lists, it should fetch them from peers using the request mechanism.

### Slot N+1: proposal and enforcement

At the start of slot N+1 the proposer picks a bid and checks that the bid's inclusion-list bits cover the proposer's full observed view (`only_timely=False`). It then broadcasts the beacon block containing the signed bid.

The builder broadcasts the execution payload afterwards. Attesters receive it, verify it, and ask their execution clients whether it satisfies the inclusion lists. The execution client checks it against the timely list transactions for slot N and the relevant dependent root.

When attesters choose the head in the following slot, they select the `EMPTY` branch for a payload that failed the check. The beacon block stays canonical, but its payload isn't extended.

### Timeline

| Time | Event |
|---|---|
| Slot N, 0-9s | Committee members build, sign and gossip lists. Validators receive and store timely lists. |
| Slot N, about 9s | View-freeze deadline. Lists arriving afterward are marked untimely. |
| Slot N, 9-12s | Validators keep forwarding late lists. Builders collect the full non-equivocating view and prepare a payload. |
| Slot N+1, 0s | Proposer selects a bid and broadcasts the beacon block. |
| Slot N+1, 3-6s | Builder broadcasts the payload after the beacon block. Payloads arriving before `PAYLOAD_DUE_BPS` (50% of the slot, 6s) count as timely. Validators verify the envelope and request the EL inclusion-list check. |
| Slot N+1, by 9s | Payload timeliness attestations are due at `PAYLOAD_ATTESTATION_DUE_BPS` (75% of the slot, 9s). |
| Slot N+2, 0-3s | Attesters choose `FULL` or `EMPTY` depending on whether the payload satisfied the lists. |

## Consensus layer changes

FOCIL touches beacon-chain data structures, validator duties, list storage, networking and fork choice. The consensus layer never builds payloads. It only decides whether a payload gets accepted as canonical execution history.

### Containers and constants

An `InclusionList` holds one committee member's proposal:

| Field | Purpose |
|---|---|
| `slot` | The slot the list is for. |
| `validator_index` | The committee member proposing it. |
| `dependent_root` | Anchors the list to the right beacon-chain view. |
| `transactions` | The selected transactions. |

A `SignedInclusionList` wraps it with the member's BLS signature.

`InclusionListBits` is a bit vector with one bit per committee member. It lives in `ExecutionPayloadBid` and shows which members' lists the builder's bid covers.

The committee is a fixed-size vector of validator indices, with `INCLUSION_LIST_COMMITTEE_SIZE = 16`. List signatures use their own domain, `DOMAIN_INCLUSION_LIST_COMMITTEE = 0x10000000`, so they can't be confused with signatures for other consensus operations.

### Committee selection and dependent root

The committee comes from the beacon committees assigned to the slot. `get_inclusion_list_committee(state, slot)` gets those committees, concatenates their validator indices in order, and fills the 16 positions by cycling through the result (`indices[index % len(indices)]`).

The `dependent_root` is there because committee assignments depend on beacon state and shuffling. A list sets it to `get_shuffling_dependent_root(store, head_root, compute_epoch_at_slot(slot))`. Validation requires that the dependent block is known and has passed validation, that its slot is no later than the shuffling dependent slot for the epoch, and that it is a valid dependent root for the committee lookahead.

Without this anchor, nodes could read a list against different committee assignments or different chain views, and lists made against incompatible views could end up mixed into one set.

### Storage and processing

The consensus layer keeps an `InclusionListStore` to hold lists and track equivocation. It groups entries by slot and dependent root and records both the lists received and the members identified as equivocators.

| Helper | Responsibility |
|---|---|
| `get_inclusion_list_store()` | Returns the cached store, or creates one if needed. |
| `process_inclusion_list()` | Records a received list, notes whether it was timely and detects conflicting proposals from the same member. |
| `get_inclusion_list_transactions()` | Returns the unique transactions from the applicable valid, non-equivocating lists. |

Gossip validation allows up to two signed lists per member for a given slot and dependent root, so conflicting proposals can propagate. If two different lists arrive from the same member for the same key, `process_inclusion_list()` marks that member as an equivocator and its lists are excluded from the view. It also records whether the stored list arrived before the view-freeze deadline, which is how the layer keeps the builder's broader view apart from the timely view attesters enforce.

`get_inclusion_list_transactions()` merges the transactions from the applicable lists, drops duplicates and passes the set to the execution client, either for building a payload or for checking one.

### Inclusion-list bits

The builder reports its view through `InclusionListBits`:

| Helper | Responsibility |
|---|---|
| `get_inclusion_list_bits()` | Builds the bitfield of members whose lists the builder's view covers. |
| `is_inclusion_list_bits_inclusive()` | Checks whether a given bitfield covers the required members' lists. |
| `get_inclusion_list_transactions()` | Produces the transaction set for the chosen view. |

The builder builds its bid from everything valid and non-equivocating it has seen, late arrivals included (`only_timely=False`). The checks on those bits use different views:

- Proposer block construction requires the bid's bits to cover the proposer's full observed view (`only_timely=False`).
- Gossip validation of execution payload bids requires them to cover the local timely view (`only_timely=True`).
- Attesters don't check the bits at all. Execution clients evaluate the payload against the timely list transactions when the envelope is processed.

The timely requirement keeps differences in network propagation from letting a builder drop lists that honest attesters had already seen in time.

### Fork-choice enforcement

This is the core change: inclusion-list satisfaction becomes part of the fork-choice decision. The execution layer exposes a new method:

`ExecutionEngine.is_inclusion_list_satisfied(execution_payload, inclusion_list_transactions)`

It evaluates whether a payload satisfies the inclusion constraints for the transaction set it is given. The consensus layer doesn't re-execute anything. It hands the check to the execution client.

The fork-choice store gets a new field, `payload_inclusion_list_satisfaction: dict[Root, bool]`, which records whether the payload for a beacon block met its constraints.

| Helper | Responsibility |
|---|---|
| `record_payload_inclusion_list_satisfaction()` | Gets the applicable timely list transactions, queries the execution client and records the answer. |
| `is_payload_inclusion_list_satisfied()` | Returns whether the payload is locally verified and recorded as satisfying the constraints. |
| `should_extend_payload()` | Stops fork choice from extending a payload that fails the IL conditions. |
| `on_inclusion_list()` | Handles a newly received list: checks its context and records it in the store. |

Satisfying the lists is separate from being a valid payload. A payload can be execution-valid and still fail the IL conditions, and in that case fork choice just doesn't extend it. The modified `should_extend_payload()` checks IL satisfaction on top of the existing payload-verification, timeliness and data-availability conditions.

For optimistically imported payloads, `specs/heze/optimistic-sync.md` requires `is_inclusion_list_satisfied` to return `True` when the execution engine returns `NOT_VALIDATED`. When a payload later becomes `VALID`, the result the engine reports is recorded for that block, and the recorded satisfaction of its ancestors stays as it was.

### Validator duties

A validator finds out whether it's on the committee with `get_inclusion_list_committee_assignment()`. If it is, it should:

1. Get the appropriate beacon-chain head.
2. Ask the execution client for pending transactions through `ExecutionEngine.get_inclusion_list()`.
3. Build the `InclusionList` from the slot, validator index, dependent root and transactions.
4. Sign it with the inclusion-list committee domain.
5. Broadcast the `SignedInclusionList` before the view-freeze deadline.

Only validators assigned to the committee for that slot may propose lists. Everyone else just helps propagate and enforce.

### Builder behavior

On the consensus side, `prepare_execution_payload()` hands list transactions to the execution client through the `PayloadAttributes` it passes to `notify_forkchoice_updated()`. `PayloadAttributes` gains one field:

`inclusion_list_transactions: Sequence[Transaction]`

When it is non-empty, the payload build must produce a payload that satisfies the constraints for those transactions. The field is filled from `get_inclusion_list_transactions(..., only_timely=False)`. The builder also sets `inclusion_list_bits` in its bid with `get_inclusion_list_bits(..., only_timely=False)`.

Builders are deliberately asked to account for late lists where they can, even though attesters only enforce the timely ones. Builders keep control over ordering and the rest of the block, subject to the IL conditions.

## Networking

FOCIL adds a global gossip topic, `inclusion_list`, carrying `SignedInclusionList` objects. `validate_inclusion_list_gossip()` in `specs/heze/p2p-interface.md` defines what a node checks before storing or forwarding one. The size bounds are `MAX_TRANSACTIONS_BYTES_PER_INCLUSION_LIST = 8192` bytes for the encoded transactions and `MAX_SIGNED_INCLUSION_LIST_SIZE = 41112` bytes for the signed container.

The gossip rules cover six areas:

1. **Per-member proposal count:** a node ignores any valid list once it has seen two from the same `(slot, dependent_root, validator_index)` key. Allowing two is what lets equivocation evidence spread.
2. **Current slot:** the list's `slot` must be the current slot, and lists for other slots are ignored on gossip. Older slots go through request/response.
3. **Transaction size and shape:** a list with zero transaction bytes is ignored. A list whose transactions exceed 8192 bytes, or that contains an empty transaction, is rejected.
4. **Dependent block:** the block named by `dependent_root` must be known and validated, otherwise the list is ignored until it is. Its slot must not be after the shuffling dependent slot for the list's epoch (reject otherwise), and it must be a possible dependent root for the committee lookahead (ignore otherwise).
5. **Committee membership:** after advancing the dependent state to the shuffling lookahead start slot if necessary, `validator_index` must be in `get_inclusion_list_committee(state, slot)`. Lists from non-members are rejected.
6. **Signature:** the signature must verify under `DOMAIN_INCLUSION_LIST_COMMITTEE = 0x10000000` for the fork version of the list's epoch. Invalid signatures are rejected.

Gossip validation only looks at the container, size, context, membership and signature. Decoding and validity of the transactions themselves are left to the execution layer, and nothing is executed while validating a list.

### Equivocation

`process_inclusion_list()` stores the first valid list for a `(slot, dependent_root, validator_index)` key along with whether it was timely. If a different list shows up from the same member for that key, the member goes into the store's `equivocators` set and every list it sent for that key is excluded. `get_inclusion_list_transactions()` and `get_inclusion_list_bits()` skip equivocators.

Since at most two valid lists per member per key are forwarded, equivocation can't make gossip bandwidth unbounded. Per EIP-7805, worst-case bandwidth on the subnet can at most double per branch. `on_inclusion_list()` marks a list timely only if its slot is the current slot and it arrives before `get_inclusion_list_due_ms()`, which comes from `INCLUSION_LIST_DUE_BPS = 7500` (75% of the slot).

### Request/response

The `InclusionListsByIndices` protocol (`/eth2/beacon_chain/req/inclusion_lists_by_indices/1/`) lets a node ask for lists by `slot`, `dependent_root` and `indices: InclusionListBits`. The request is an SSZ container, and the response is zero or more chunks, each a `SignedInclusionList`. One request can ask for at most `MAX_REQUEST_INCLUSION_LIST = 16` lists.

Clients must support requests for slots at or after `minimum_request_slot = max(current_slot - MIN_SLOTS_FOR_INCLUSION_LISTS_REQUESTS, compute_start_slot_at_epoch(HEZE_FORK_EPOCH))`, with `MIN_SLOTS_FOR_INCLUSION_LISTS_REQUESTS = 1`. Requests for older slots may get `3: ResourceUnavailable` or come back without the lists. A peer should send a list once it passes gossip validation, and shouldn't send lists that fail validation or come from equivocators. Clients must return at least one list if they have it and may cap how many they return. Lists must be kept for at least `MIN_SLOTS_FOR_INCLUSION_LISTS_REQUESTS` slots past their own slot and can be pruned after that. Builders use this to fetch lists they missed on gossip before committing to a payload.

## Execution layer and Engine API

The execution layer both supplies transactions for lists and decides whether a payload satisfies them. Bogota adds the Engine API surface described in `execution-apis/src/engine/bogota.md`. On the consensus side, the `ExecutionEngine` protocol gains `get_inclusion_list()` and `is_inclusion_list_satisfied(execution_payload, inclusion_list_transactions)`. The Engine API exposes them through `engine_getInclusionListV1` and the `inclusionListSatisfied` field of `PayloadStatusV2`, returned by `engine_newPayloadV6` and `engine_forkchoiceUpdatedV5`.

- **`engine_getInclusionListV1`:** takes no parameters and returns an array of EIP-2718 encoded transactions from the client's local mempool view. Every transaction must be at least one byte, the total encoded size can't exceed `MAX_TRANSACTIONS_BYTES_PER_INCLUSION_LIST` (8192 bytes), and the client should omit transactions skipped by step 2 of the post-execution check below: blob transactions and EIP-8141 frame transactions. Which transactions to pick is up to the implementation. The call has a 1-second timeout.
- **`engine_forkchoiceUpdatedV5`:** extends the payload build request with `PayloadAttributesV5`, which adds `inclusionListTransactions`. The build has to take those transactions into account, and the resulting payload must satisfy the constraints for them. The client must not reject a payload just because `inclusionListTransactions` contains a malformed transaction. The response uses `PayloadStatusV2`, which adds `inclusionListSatisfied`: for a `VALID` payload it says whether the constraints were met, and otherwise it is `null`. The method returns `-38005: Unsupported fork` if the timestamp is outside Bogota, and the earlier fork methods must reject timestamps at or after Bogota activation.
- **`engine_newPayloadV6`:** adds an `inclusionListTransactions` parameter and returns `PayloadStatusV2` with `inclusionListSatisfied` set for `VALID` payloads and `null` otherwise. Clients must keep `inclusionListTransactions` for an `ACCEPTED` payload and may drop them once the payload is no longer the tip of a branch. A payload must not be rejected only because the supplied list has malformed entries. The call has a 6-second timeout.

### Post-execution check

After running all the payload's transactions and before processing withdrawals, the execution client holds state `S`, the remaining execution gas and state gas, and a computed `payload_size(B)`. `payload_size(B)` is the combined byte length of the payload's EIP-2718 encoded transactions, each counted as `len(tx) + TX_FRAMING_BYTES`, the RLP-encoded block access list under EIP-7928, and the non-empty execution requests under EIP-7685 (`request_type || request_data`).

For each IL transaction `T` that isn't already in the payload, it does the following without executing `T` or changing state:

1. Decode `T` as a canonical EIP-2718 encoding. If decoding fails, skip it.
2. If `T` carries blobs (a type 3 transaction, or any with non-empty `blob_versioned_hashes`) or is an EIP-8141 frame transaction, skip it.
3. Apply the pre-execution validation rules for the chain to `T` against `S`, including intrinsic gas under EIP-2780, fee and balance checks under EIP-1559 and sender code checks under EIP-7702. If any check fails, skip it.
4. Check that `T` fits in the block's remaining execution gas and state gas under EIP-8037. If not, skip it.
5. Check that `T` fits in the remaining size capacity: `payload_size(B) + len(T) + TX_FRAMING_BYTES <= MAX_IL_PAYLOAD_SIZE`, where `TX_FRAMING_BYTES = 4` and `MAX_IL_PAYLOAD_SIZE = MAX_RLP_BLOCK_SIZE - 2**12 = 8,384,512`. If not, skip it.
6. If every check passes, `T` could have been validly appended, and the client returns `false` for `inclusionListSatisfied`.

If the loop ends without finding such a transaction, the client returns `true`. Each transaction is checked independently against the same `S`, gas counters and payload size. The size check in step 5 covers both the EIP-7934 `MAX_RLP_BLOCK_SIZE` (8 MiB) bound and the consensus-layer `MAX_PAYLOAD_SIZE` envelope bound.

Step 5 counts the transaction itself but not the new block access list entries or request bytes that appending `T` could create. EIP-7805 bounds those effects separately. The fixed header, withdrawals, list prefixes and envelope overhead fit within the `2**12`-byte margin, leaving 2 MiB for the block access list and request bytes that `T` adds. Gas limits cap those bytes. Data paid with execution gas costs at least 58 gas per byte, and EIP-8037 caps a transaction's execution gas at EIP-7825's `TX_MAX_GAS_LIMIT`, so that part is under 283 KiB. Deployed code costs 1,530 state gas per byte. Entries not paid per byte, including what withdrawals and post-execution system calls write after `T`, add under 128 KiB, capped by the per-block withdrawal and request limits. Step 4 keeps `T.gas` within the block gas limit, so the total stays below 2 MiB for any block gas limit up to about 2.5 billion. These bounds depend on the gas schedule and related limits, so any fork that changes them must recheck the argument.

None of this tests execution validity. A payload that fails the check is still a valid payload, and the consensus layer only uses `inclusionListSatisfied` to decide whether fork choice may extend it.

## Interaction with ePBS

The Heze draft builds on the Gloas ePBS design ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)). There, the builder publishes a signed `ExecutionPayloadBid`, the proposer puts it in the beacon block body, and the builder later reveals the payload in an `ExecutionPayloadEnvelope`. The payload timeliness committee and fork choice then decide whether the payload is extended. FOCIL fits into that split without putting inclusion lists inside the payload.

- **Commitment in the bid:** `ExecutionPayloadBid` is a `ProgressiveContainer` whose active fields are widened for Heze, and FOCIL appends `inclusion_list_bits: InclusionListBits`, a 16-bit vector with one bit per committee member. It says which members' lists the bid covers without embedding the lists.
- **Builder and proposer views:** `specs/heze/builder.md` has the builder set `bid.inclusion_list_bits` with `get_inclusion_list_bits(..., only_timely=False)` over every valid, non-equivocating list it has seen. In `specs/heze/validator.md`, a proposer building or selecting a bid must ensure `is_inclusion_list_bits_inclusive(..., only_timely=False)` against its own full view. Gossip validation of `execution_payload_bid` applies the same check with `only_timely=True` against the node's timely view, and ignores bids that leave out members the node saw in time.
- **Payload construction:** `prepare_execution_payload()` in `specs/heze/validator.md` passes `get_inclusion_list_transactions(..., only_timely=False)` as `inclusion_list_transactions` in `PayloadAttributes` to `notify_forkchoice_updated()`, so a builder has to satisfy its full observed view.
- **Enforcement:** when the envelope is processed, `record_payload_inclusion_list_satisfaction()` asks the execution engine about the timely, non-equivocating transaction set (`only_timely=True`) and stores the result in `Store.payload_inclusion_list_satisfaction`, keyed by beacon block root. `is_payload_inclusion_list_satisfied()` returns false if the payload isn't locally verified and available, and the modified `should_extend_payload()` refuses to extend a payload whose entry is false. The beacon block and its envelope are separate objects, so the result is an empty payload for that slot, not an invalid block.

EIP-7805 was declined for inclusion (DFI) for Hegotá on 2026-12-10 after its champions withdrew support. The Heze and Bogota specification documents are draft work in progress, so these structures may be revised, moved to a later fork or removed. For the ePBS design itself, see [ePBS](/wiki/research/PBS/ePBS.md) and [ePBS specifications](/wiki/research/PBS/ePBS-Specs.md).

## Security considerations

### Liveness

The builder for slot N+1 can't produce a payload attesters will extend unless it accounts for the timely lists broadcast during slot N. Builders, including a proposer building locally, need good connectivity to committee members and enough time to collect the lists before the bid goes into the slot N+1 block and the payload is later broadcast. If a builder misses lists that attesters received in time, its payload may fail the check. Attesters then pick `EMPTY`, and the slot ends with a canonical beacon block and no extended payload. `InclusionListsByIndices` helps builders recover missed lists, but the mechanism still relies on network propagation and the timing buffer.

### Equivocation

A node forwards at most two valid lists per committee member for the same slot and dependent root. If the two differ, the member is marked as an equivocator and all its lists for that key are ignored. The worst case is losing one member's contribution, and subnet gossip bandwidth stays within roughly twice the non-equivocating case per branch. The draft doesn't slash members for IL equivocation. They're excluded from the view instead.

### Invalid and malformed transactions

Gossip validation doesn't execute anything, so a list can contain transactions that are invalid or malformed at the execution layer. The gossip rules reject empty transactions and enforce the 8192-byte limit, but anything about transaction semantics is checked only by the execution client. Its post-execution check decodes each transaction, skips malformed entries, blob transactions and frame transactions, and applies the pre-execution validity checks against `S`. Only a transaction that could validly be appended makes the payload fail. Validity is checked against the post-payload state and the remaining gas and size capacity. `get_inclusion_list_transactions()` also deduplicates across lists, so repeated entries don't multiply work or constraints.

### Bribery, extortion and incentives

With 16 members instead of one proposer, a transaction is protected as long as at least one honest, non-equivocating committee member sees it in its mempool and includes it in its list. An attacker would have to stop every such member from seeing or including the transaction, so network propagation and mempool visibility still matter. FOCIL adds no reward or fee for committee members. The reasoning is that a separate reward system would add complexity the property doesn't need, but it does mean long-term participation depends on altruism and existing validator incentives rather than dedicated pay.

### Payload construction cost

A naive builder appends each valid missing IL transaction and rechecks the post-state, which can take `O(n^2)` validity checks when transactions fund each other's senders in sequence. EIP-7805 suggests tracking the nonce and balance of every externally owned account (EOA) involved in IL transactions before building, and updating them as transactions execute (on nonce increments, or on balance changes without a nonce increment, such as account-abstraction interactions). The builder can then keep adding transactions until the rest are invalid or no longer fit in gas or size capacity. Conditional inclusion keeps this manageable, since a transaction can be omitted when the payload is full by gas or size, when it can't be validly appended, or when the execution-layer size check fails. The size rules depend on EIP-7934, EIP-7928 and EIP-8037 parameters, so any fork that changes the gas schedule, size limits or envelope format has to recheck them.

## Resources

- [EIP-7805: Fork-choice enforced Inclusion Lists (FOCIL)](https://eips.ethereum.org/EIPS/eip-7805), [archived](https://web.archive.org/web/20261219211825/https://eips.ethereum.org/EIPS/eip-7805)
- [All Core Devs - Consensus (ACDC) #193 (2026-12-10): FOCIL status discussion (29:53)](https://www.youtube.com/watch?v=iCCCBlbWUVA&t=1793s): covers EIP-7805's Scheduled for Inclusion (SFI) status for Hegotá, the withdrawal of champion support, and the move to Declined for Inclusion (DFI).
- [ethresear.ch: FOCIL discussion thread](https://ethresear.ch/t/fork-choice-enforced-inclusion-lists-focil-a-simple-committee-based-inclusion-list-proposal/19870), [archived](https://web.archive.org/web/20261129004641/https://ethresear.ch/t/fork-choice-enforced-inclusion-lists-focil-a-simple-committee-based-inclusion-list-proposal/19870)
- [consensus-specs: Heze inclusion list](https://github.com/ethereum/consensus-specs/blob/dev/specs/heze/inclusion-list.md)
- [execution-apis: Engine API Bogota](https://github.com/ethereum/execution-apis/blob/main/src/engine/bogota.md)

