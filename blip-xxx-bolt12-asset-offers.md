bLIP: XXX
Title: Asset Metadata Extensions for BOLT12 Offers
Author: KaleidoSwap <contact@kaleidoswap.com>
Status: Draft
Created: 2026-03-25
License: CC0

## Abstract

This bLIP defines TLV extensions to [BOLT12][bolt12] offers, invoice requests,
and invoices that enable multi-asset invoicing over the Lightning Network. A
payee can advertise which assets they accept and on which Bitcoin Layer 2
protocols, allowing payers to settle invoices directly in RGB, Taproot Assets,
Liquid, Spark, or Arkade assets without requiring an intermediate swap.

## Copyright

This bLIP is licensed under the CC0 license.

## Motivation

[BOLT12][bolt12] offers today are denominated exclusively in bitcoin (or fiat
via `offer_currency`). As tokenized assets proliferate across Bitcoin Layer 2
protocols — stablecoins on RGB and Taproot Assets, security tokens on Liquid,
synthetic assets on Spark and Arkade — there is no standard way for a payee to
express "I accept payment in asset X on protocol Y."

This creates friction:

- Merchants wanting to accept stablecoin payments must operate separate
  invoicing infrastructure per protocol.
- Wallets cannot discover which assets a payee accepts from a single offer.
- No interoperability standard exists for asset-denominated Lightning invoicing.

BOLT12's TLV extensibility makes it the natural place to encode asset metadata:

- **Reusable offers** allow a merchant to publish a single offer accepting
  multiple assets.
- **Invoice requests** let the payer select their preferred asset and protocol.
- **Invoices** confirm the settlement terms with protocol-specific delivery
  instructions.
- **Onion messaging** preserves privacy throughout the negotiation.

This bLIP is intentionally scoped to direct asset payments — the payer sends
asset X and the payee receives asset X. No conversion or exchange takes place.

## Specification

### Feature Bit

A new feature bit, `bolt12_asset_offers`, for the `I` context is added using
bits from the experimental range:

| Bits    | Name                   | Description                                     |
|---------|------------------------|-------------------------------------------------|
| 280/281 | `bolt12_asset_offers`  | Supports BOLT12 asset metadata extensions       |

Nodes advertising bit 280 (even) indicate they require counterparties to
support these extensions. Bit 281 (odd) indicates optional support.

An offer writer that includes `offer_accepted_assets` MUST set this feature bit
in the `offer_features` field (type 12) of the offer. An invoice writer MUST
set this feature bit in the invoice feature field.

### TLV Type Ranges

All types defined in this bLIP use the range above 65535 reserved for bLIP
extensions per [bLIP-0002][blip-0002]. Even-numbered types have "must
understand" semantics; odd-numbered types are safe to ignore.

| Range             | `tlv_stream`   | Purpose                               |
|-------------------|----------------|---------------------------------------|
| 1100002–1100098   | `offer_tlvs`   | Accepted assets and delivery protocols|
| 1100102–1100198   | `invreq_tlvs`  | Payer's asset and protocol selection  |
| 1100202–1100298   | `invoice_tlvs` | Confirmed asset and delivery details  |
| 1100302–1100398   | `invoice_error_tlvs` | Asset-specific error codes      |

### Asset Standard Enum

All assets are identified by a 1-byte `asset_standard` tag followed by a fixed
32-byte `asset_id`. BTC uses a special tag with no `asset_id`.

| Value     | Standard        | `asset_id` (32 bytes)  | Description |
|-----------|-----------------|------------------------|-------------|
| `0x00`    | BTC             | None (0 bytes)         | Native bitcoin (satoshis) |
| `0x01`    | RGB             | `contract_id`          | [RGB][rgb-spec] contract identifier ([BLAKE3][blake3] hash of contract genesis commitment) |
| `0x02`    | Taproot Assets  | `asset_id`             | [TAP][bip-tap] asset identifier (SHA-256 of genesis outpoint, asset tag hash, metadata hash, output index, and asset type) |
| `0x03`    | Liquid          | `asset_hash`           | [Liquid][liquid-docs] asset hash (SHA-256 of issuance entropy concatenated with 32 zero bytes) |
| `0x04`    | Spark           | `token_id`             | [Spark][spark-docs] 32-byte BTKN standard token identifier |
| `0x05`    | Arkade          | `asset_id`             | [Arkade][arkade-assets] normalized asset identifier: SHA-256(genesis_txid \|\| big-endian u32 group_index) |
| `0x06`–`0xFF` | Reserved    | —                      | Reserved for future asset standards |

If `asset_standard` is `0x00`, no `asset_id` bytes follow. For all other
values, exactly 32 bytes of `asset_id` MUST follow immediately.

### Protocol Enum

Delivery protocols define how the asset is transferred from payer to payee.

| Value  | Protocol      | Description |
|--------|---------------|-------------|
| `0x00` | `RGB_LN`      | [RGB][rgb-spec] consignment delivered over Lightning (HTLC-bound) via Storm, proxy server, or Nostr relay |
| `0x01` | `TAP_LN`      | [Taproot Assets][taproot-assets] over native multi-asset Lightning channels |
| `0x02` | `LIQUID`       | [Liquid Network][liquid-docs] confidential transaction |
| `0x03` | `SPARK`        | [Spark][spark-docs] off-chain transfer (TTXO-based BTKN token) |
| `0x04` | `ARKADE`       | [Arkade][arkade-assets] round-based VTXO transfer via ASP |
| `0x05` | `RGB_ONCHAIN`  | RGB consignment on-chain (no Lightning) |
| `0x06` | `TAP_ONCHAIN`  | Taproot Assets on-chain transfer (no Lightning) |
| `0x07`–`0xFF` | Reserved | Reserved for future protocols |

Protocol values `0x05` (`RGB_ONCHAIN`) and `0x06` (`TAP_ONCHAIN`) are allocated
but their `payer_protocol_hints` and `delivery_instructions` payloads are not
defined in this bLIP. Implementations MUST NOT use these values until a future
bLIP defines their wire formats.

### Offer TLV Extensions

The following TLVs are added to `offer_tlvs`.

#### `offer_accepted_assets`

1. `tlv_stream`: `offer_tlvs`
2. types:
    1. type: 1100002 (`offer_accepted_assets`)
    2. data:
        * [`u8`:`num_assets`]
        * [`u8`:`asset_standard`]
        * [`0 or 32*byte`:`asset_id`]
        * [`u8`:`num_protocols`]
        * [`num_protocols*byte`:`protocols`]

The `asset_standard`, `asset_id`, `num_protocols`, and `protocols` fields
repeat `num_assets` times in sequence.

##### Requirements

The writer:
  - MUST set `num_assets` to the count of accepted assets (1 to 32).
  - MUST include a valid `asset_standard` per the asset standard table for each
    entry.
  - MUST include 32 bytes of `asset_id` for any `asset_standard` other than
    `0x00`.
  - MUST NOT include duplicate `asset_standard` + `asset_id` pairs.
  - MUST set `num_protocols` to at least 1 and at most 8 for each entry.
  - MUST include only valid protocol values per the protocol table that are
    compatible with the asset standard.

The reader:
  - MUST reject the offer if any `asset_standard` value is unknown.
  - MUST reject the offer if `num_assets` is 0 or greater than 32.
  - MUST reject the offer if any `num_protocols` is 0 or greater than 8.
  - SHOULD select a protocol the reader supports from the listed options.

#### `offer_asset_precision`

1. `tlv_stream`: `offer_tlvs`
2. types:
    1. type: 1100004 (`offer_asset_precision`)
    2. data:
        * [`u8`:`num_entries`]
        * [`num_entries*byte`:`precision`]

Each `precision` byte specifies the number of decimal places (0–18) for the
corresponding asset entry in `offer_accepted_assets`. A raw integer amount of
`10000000` with precision `6` represents `10.000000` display units.

##### Requirements

The writer:
  - MUST set `num_entries` equal to `num_assets` in `offer_accepted_assets`.
  - MUST set each `precision` value accurately per the asset's smallest
    divisible unit.

The reader:
  - MUST reject the offer if `num_entries` does not equal `num_assets`.
  - MUST use the precision value when interpreting amounts in subsequent
    messages.

#### `offer_asset_limits`

1. `tlv_stream`: `offer_tlvs`
2. types:
    1. type: 1100006 (`offer_asset_limits`)
    2. data:
        * [`u8`:`num_entries`]
        * [`u64`:`min_amount`]
        * [`u64`:`max_amount`]

The `min_amount` and `max_amount` fields repeat `num_entries` times. Amounts
are in the asset's smallest unit (per the corresponding `precision`). If both
are `0` for an entry, no limits apply.

##### Requirements

The writer:
  - MUST set `num_entries` equal to `num_assets` in `offer_accepted_assets`.
  - MUST set `max_amount` greater than or equal to `min_amount` when limits
    apply.

The reader:
  - MUST reject the offer if `num_entries` does not equal `num_assets`.
  - MUST NOT send an invoice request with an amount outside the stated limits.

#### `offer_asset_metadata`

1. `tlv_stream`: `offer_tlvs`
2. types:
    1. type: 1100007 (`offer_asset_metadata`)
    2. data:
        * [`u8`:`num_entries`]
        * [`u8`:`ticker_len`]
        * [`ticker_len*byte`:`ticker`]
        * [`u8`:`name_len`]
        * [`name_len*byte`:`name`]

The `ticker_len`, `ticker`, `name_len`, and `name` fields repeat
`num_entries` times. Both fields are UTF-8 encoded.

##### Requirements

The writer:
  - SHOULD set `num_entries` equal to `num_assets` in `offer_accepted_assets`.
  - SHOULD keep `ticker_len` at most 12 bytes and `name_len` at most 64 bytes.

The reader:
  - MUST NOT rely on `ticker` or `name` for asset identification.
  - MAY display `ticker` and `name` to the user for informational purposes.
  - MAY ignore this TLV entirely (type 1100007 is odd).

### Invoice Request TLV Extensions

The following TLVs are added to `invreq_tlvs`.

#### `asset_payment_choice`

1. `tlv_stream`: `invreq_tlvs`
2. types:
    1. type: 1100102 (`asset_payment_choice`)
    2. data:
        * [`u8`:`asset_standard`]
        * [`0 or 32*byte`:`asset_id`]
        * [`u8`:`protocol`]
        * [`u64`:`amount`]

##### Requirements

The writer:
  - MUST set `asset_standard` and `asset_id` to match one of the entries in
    the offer's `offer_accepted_assets`.
  - MUST set `protocol` to a value listed in the offer's protocol list for the
    chosen asset entry.
  - MUST set `amount` in the asset's smallest unit. For fixed-price offers, it
    MUST match the offer amount (converted to the chosen asset's precision).
  - MUST NOT send an `amount` outside the limits in `offer_asset_limits`.

The reader:
  - MUST reject the invoice request if the `asset_standard` + `asset_id` pair
    does not match any entry in the corresponding offer.
  - MUST reject the invoice request if `protocol` is not listed for the matched
    asset entry.
  - MUST reject the invoice request if `amount` is outside the stated limits.
  - MUST reject the invoice request if `amount` is zero.

#### `payer_protocol_hints`

1. `tlv_stream`: `invreq_tlvs`
2. types:
    1. type: 1100104 (`payer_protocol_hints`)
    2. data:
        * [`u8`:`protocol`]
        * [`...*byte`:`hints`]

The `protocol` field MUST match `asset_payment_choice.protocol`. The `hints`
payload is protocol-specific:

**`RGB_LN` (0x00):**

* [`u8`:`consignment_transport`]
* [`u16`:`transport_data_len`]
* [`transport_data_len*byte`:`transport_data`]

Where `consignment_transport` is:

| Value  | Transport                  | `transport_data` format |
|--------|----------------------------|-------------------------|
| `0x00` | Storm (p2p messaging over Lightning) | 33-byte Storm onion pubkey |
| `0x01` | RGB proxy server (HTTP JSON-RPC)     | UTF-8 URL |
| `0x02` | Nostr relay                          | u16 len + relay URL + 32-byte Nostr pubkey |

**`TAP_LN` (0x01):**

* [`33*byte`:`tap_channel_peer`] — payer's node pubkey for TAP channel
* [`u16`:`proof_courier_len`]
* [`proof_courier_len*byte`:`proof_courier`] — proof courier URL (UTF-8)

The proof courier acts as an authenticated mailbox for [Taproot Assets][taproot-assets]
universe proof exchange between sender and receiver.

**`LIQUID` (0x02):**

* [`33*byte`:`blinding_pubkey`] — payer's blinding pubkey (compressed, [SLIP-77][elip-0150] derivation)
* [`u8`:`address_len`]
* [`address_len*byte`:`confidential_address`] — payer's Liquid confidential address (for change)

**`SPARK` (0x03):**

* [`33*byte`:`spark_receiver_key`] — payer's Spark receiving pubkey
* [`u16`:`spark_endpoint_len`]
* [`spark_endpoint_len*byte`:`spark_endpoint`] — Spark operator node URL (UTF-8)

**`ARKADE` (0x04):**

* [`33*byte`:`asp_pubkey`] — the [Ark Service Provider][ark-protocol] pubkey the payer uses
* [`u16`:`vtxo_descriptor_len`]
* [`vtxo_descriptor_len*byte`:`vtxo_descriptor`] — payer's VTXO public descriptor

##### Requirements

The writer:
  - MUST set `protocol` to the same value as in `asset_payment_choice`.
  - MUST include all mandatory hint fields for the chosen protocol.

The reader:
  - MUST reject the invoice request if `protocol` does not match
    `asset_payment_choice.protocol`.
  - MUST validate all hint fields before constructing delivery instructions.
  - SHOULD return `INVALID_PROTOCOL_HINTS` (error code `0x0006`) if hints
    are malformed or unreachable.

### Invoice TLV Extensions

The following TLVs are added to `invoice_tlvs`.

#### `asset_payment_confirmation`

1. `tlv_stream`: `invoice_tlvs`
2. types:
    1. type: 1100202 (`asset_payment_confirmation`)
    2. data:
        * [`u8`:`asset_standard`]
        * [`0 or 32*byte`:`asset_id`]
        * [`u8`:`protocol`]
        * [`u64`:`confirmed_amount`]
        * [`u8`:`precision`]

##### Requirements

The writer:
  - MUST set `asset_standard`, `asset_id`, and `protocol` to match the values
    from the corresponding invoice request.
  - MUST set `confirmed_amount` equal to the amount from the invoice request.
  - MUST set `precision` to match the corresponding entry in
    `offer_asset_precision`.
  - MUST return an `invoice_error` with `asset_error` TLV instead of an invoice
    if the amount cannot be fulfilled.

The reader:
  - MUST reject the invoice if `asset_standard`, `asset_id`, or `protocol`
    differs from the invoice request.
  - MUST reject the invoice if `confirmed_amount` differs from the requested
    amount.
  - MUST reject the invoice if `precision` is inconsistent with the offer.

#### `delivery_instructions`

1. `tlv_stream`: `invoice_tlvs`
2. types:
    1. type: 1100204 (`delivery_instructions`)
    2. data:
        * [`u8`:`protocol`]
        * [`...*byte`:`instructions`]

The `protocol` field MUST match `asset_payment_confirmation.protocol`. The
`instructions` payload is protocol-specific:

**`RGB_LN` (0x00):**

* [`36*byte`:`blinded_utxo`] — 32-byte txid + 4-byte big-endian vout
* [`32*byte`:`consignment_id`] — expected [BLAKE3][blake3] hash of consignment data
* [`u16`:`beneficiary_len`]
* [`beneficiary_len*byte`:`beneficiary`] — [RGB invoice][rgb-spec] string (UTF-8, `rgb:` URI)

The payer constructs an RGB consignment (binary `.rgb` format) targeting the
`blinded_utxo` and delivers it via the transport specified in
`payer_protocol_hints`. The Lightning payment `payment_hash` binds the
consignment to the invoice. The payee validates the consignment before revealing
the preimage, ensuring atomicity.

**`TAP_LN` (0x01):**

* [`u16`:`tap_addr_len`]
* [`tap_addr_len*byte`:`tap_addr`] — [Taproot Assets address][bip-tap] (`tap1...` mainnet, `taptb1...` testnet, bech32m)
* [`u16`:`proof_courier_len`]
* [`proof_courier_len*byte`:`proof_courier`] — proof courier URL (UTF-8)

The payer sends Taproot Assets through a native multi-asset Lightning channel.
The TAP address encodes the payee's 32-byte `asset_id`, 33-byte `script_key`,
33-byte `internal_key`, and 8-byte amount. The proof courier handles universe
proof delivery for asset verification.

**`LIQUID` (0x02):**

* [`u8`:`address_len`]
* [`address_len*byte`:`confidential_address`] — payee's [Liquid][liquid-docs] confidential address (includes 33-byte compressed blinding pubkey)
* [`33*byte`:`asset_commitment`] — asset generator point for [confidential transaction][elip-0150] blinding

The payer constructs and broadcasts a Liquid confidential transaction sending
the confirmed amount to the payee's address. Blinding uses ECDH between the
sender's ephemeral key and the recipient's blinding key. Liquid supports 0–8
decimal places for asset precision.

**`SPARK` (0x03):**

* [`u16`:`spark_address_len`]
* [`spark_address_len*byte`:`spark_address`] — payee's [Spark][spark-docs] receiving address
* [`u16`:`ttxo_params_len`]
* [`ttxo_params_len*byte`:`ttxo_params`] — token transaction output parameters

The payer initiates a [Spark BTKN][spark-docs] token transfer to the payee's
address. The transfer creates a TTXO (token transaction output) containing the
owner pubkey, token identifier, amount, and revocation commitment. Spark
Operators validate the transfer via distributed key generation (DKG).

**`ARKADE` (0x04):**

* [`33*byte`:`asp_pubkey`] — [ASP][ark-protocol] (Ark Service Provider) coordinating the round
* [`u16`:`receiver_vtxo_len`]
* [`receiver_vtxo_len*byte`:`receiver_vtxo`] — payee's VTXO public descriptor
* [`u32`:`round_expiry`] — seconds until next Ark round

The payer participates in the next [Ark round][ark-protocol] coordinated by the
ASP, creating a VTXO assigned to the payee's descriptor. VTXOs are off-chain
pre-signed transaction trees where spend paths include cooperative (user + ASP
multisig), unilateral exit (user after 24-hour timeout), and ASP reclamation
(after 14 days). ASP rounds occur every 15–60 minutes.

##### Requirements

The writer:
  - MUST set `protocol` to match `asset_payment_confirmation.protocol`.
  - MUST include all mandatory instruction fields for the confirmed protocol.
  - MUST set `blinded_utxo` (for `RGB_LN`) to a valid UTXO controlled by the
    payee.
  - MUST set `tap_addr` (for `TAP_LN`) to a valid Taproot Assets address
    encoding the correct `asset_id` and amount.
  - MUST set `confidential_address` (for `LIQUID`) to a valid Liquid
    confidential address controlled by the payee.

The reader:
  - MUST reject the invoice if `protocol` does not match
    `asset_payment_confirmation.protocol`.
  - MUST validate the delivery target (address, UTXO, etc.) before sending
    assets.
  - SHOULD abort and report an error to the user if any instruction field is
    malformed or unrecognized.

### Invoice Error Extension

If the payee cannot fulfill the invoice request, it SHOULD return an
`invoice_error` message (per [BOLT12][bolt12]) containing this TLV:

1. `tlv_stream`: `invoice_error_tlvs`
2. types:
    1. type: 1100302 (`asset_error`)
    2. data:
        * [`u16`:`error_code`]
        * [`...*byte`:`error_data`]

| Code     | Meaning                        | `error_data`                |
|----------|--------------------------------|-----------------------------|
| `0x0001` | `ASSET_NOT_ACCEPTED`           | —                           |
| `0x0002` | `PROTOCOL_UNAVAILABLE`         | `u8`: requested protocol    |
| `0x0003` | `AMOUNT_BELOW_MINIMUM`         | `u64`: minimum amount       |
| `0x0004` | `AMOUNT_ABOVE_MAXIMUM`         | `u64`: maximum amount       |
| `0x0005` | `ASSET_SUSPENDED`              | `u32`: retry_after (seconds)|
| `0x0006` | `INVALID_PROTOCOL_HINTS`       | `u8`: hint field index      |
| `0x0007` | `PAYEE_TEMPORARILY_UNAVAILABLE`| `u32`: retry_after (seconds)|

##### Requirements

The writer:
  - MUST set `error_code` to a value from the table above.
  - MUST include valid `error_data` for codes that define it.
  - SHOULD return the most specific error code applicable.

The reader:
  - MAY retry with different parameters if the error is recoverable (e.g.,
    `AMOUNT_BELOW_MINIMUM` with the returned minimum).
  - SHOULD display the error to the user for non-recoverable errors.
  - MUST treat unknown `error_code` values as non-recoverable.

### Interaction with Existing BOLT12 Fields

#### `offer_amount` (type 8)

When `offer_accepted_assets` is present and `offer_amount` is also present, the
amount represents a fixed price denominated in the first listed asset's smallest
units (per the corresponding `offer_asset_precision` entry). If `offer_amount`
is absent, the offer is open-amount and the payer specifies the amount in
`asset_payment_choice`.

#### `offer_currency` (type 6)

`offer_currency` and `offer_accepted_assets` are mutually exclusive. An offer
MUST NOT include both. Implementations MUST reject an offer that contains both.

#### `offer_description` (type 10)

Implementations SHOULD include a human-readable description that mentions the
accepted assets (e.g., "Pay with USDT — RGB, Taproot Assets, or Liquid").

### Payment Flow

```
 PAYEE (Merchant)                              PAYER (Customer)

   BOLT12 OFFER
     offer_description, paths, ...
     [1100002] offer_accepted_assets
       RGB-USDT  via RGB_LN
       TAP-USDT  via TAP_LN             ----->  Step 1: Discovery
       L-USDT    via LIQUID                      Payer scans offer, wallet
     [1100004] offer_asset_precision             shows accepted assets
     [1100006] offer_asset_limits
     [1100007] offer_asset_metadata

                                                 Wallet auto-selects best
                                                 match from payer balances

   BOLT12 INVOICE_REQUEST
     offer_id, payer_key, ...
     [1100102] asset_payment_choice      <-----  Step 2: Selection
       asset=RGB-USDT, proto=RGB_LN              Payer commits to asset,
       amount=10000000 (10 USDT)                 protocol, and amount
     [1100104] payer_protocol_hints

   Payee validates:
     Asset + protocol in offer
     Amount within limits
     Payer hints parseable
     If invalid: invoice_error

   BOLT12 INVOICE
     payment_hash, paths, ...
     [1100202] asset_payment_confirm     ----->  Step 3: Confirmation
     [1100204] delivery_instructions             Payee returns invoice
       (blinded_utxo, tap_addr, etc.)            with delivery details

   ASSET DELIVERY (Step 4)

   RGB_LN:   Payer sends Lightning HTLC + RGB consignment.
             Payee reveals preimage after validation. Atomic.
   TAP_LN:   Payer sends TAP through multi-asset LN channel.
             Proof delivered via courier. Atomic.
   LIQUID:   Payer broadcasts confidential tx. Settled on
             Liquid federation consensus (~1 min).
   SPARK:    Payer transfers BTKN tokens via TTXO. Settled
             when Spark Operators confirm.
   ARKADE:   Payer joins Ark round, VTXO assigned to payee.
             Settled when ASP finalizes round.
```

### Security Considerations

#### Asset Identity Verification

Payers MUST independently verify that the `asset_id` in the offer corresponds
to the asset they intend to pay. A malicious payee could advertise a worthless
`asset_id` while using a recognizable ticker in `offer_asset_metadata`. Wallets
SHOULD maintain or reference a curated asset registry mapping well-known asset
names to their canonical protocol-specific identifiers.

#### Delivery Atomicity

For Lightning-bound protocols (`RGB_LN`, `TAP_LN`), asset delivery is atomic
with the HTLC. For `RGB_LN`, the payee reveals the preimage only after
validating the consignment; if invalid, the HTLC times out and both parties are
refunded. For `TAP_LN`, asset transfers are native to Lightning channel updates
and atomic in the same way as normal payments.

For non-Lightning protocols (`LIQUID`, `SPARK`, `ARKADE`), delivery is not
inherently atomic with a Lightning HTLC:

- `LIQUID`: Finality depends on Liquid federation block confirmation (~1 min).
- `SPARK`: Transfer completes when Spark Operators confirm the TTXO update.
- `ARKADE`: Transfer completes when the ASP finalizes the Ark round.

Implementations using non-Lightning protocols SHOULD display clear confirmation
status to the user. Future extensions MAY introduce HTLC-binding mechanisms for
these protocols.

#### Privacy

- Onion messaging for invoice_request/invoice exchange provides network-level
  privacy.
- Blinded paths in the offer (per [BOLT12][bolt12]) hide the payee's node
  identity.
- Liquid confidential transactions preserve amount and asset type privacy.
- RGB blinded UTXOs prevent linkage between the payee's UTXO and their
  identity.
- Taproot Assets proofs are delivered via courier rather than broadcast.
- Payer protocol hints MAY leak identity information. Implementations SHOULD
  use ephemeral or blinded identifiers where the protocol supports it.

#### Denial of Service

- Payees SHOULD rate-limit invoice request processing per offer.
- Payers SHOULD timeout if no invoice is returned within 30 seconds.
- Implementations SHOULD reject offers with `num_assets` greater than 32 or
  any entry with `num_protocols` greater than 8.
- Implementations SHOULD bound `ticker_len` to 12 bytes and `name_len` to 64
  bytes in `offer_asset_metadata`.

#### Protocol Hint Validation

The payee MUST validate all protocol-specific hints in `payer_protocol_hints`
before returning an invoice. Invalid or malformed hints SHOULD result in an
`INVALID_PROTOCOL_HINTS` error rather than a silent failure during delivery.

## Rationale

### Why support multiple assets per offer?

A merchant accepting "USDT" should not need to publish separate offers for
RGB-USDT, TAP-USDT, and Liquid-USDT. A single offer with multiple accepted
assets reduces the UX burden and allows the customer's wallet to select the best
option automatically based on available balances, protocol support, and fees.

### Why include precision in the offer?

Different protocols use different precision for the same logical asset. RGB
contracts define precision at issuance. Liquid uses 0–8 decimal places. Taproot
Assets define precision via `decimal_display` metadata. Including precision in
the offer prevents amount misinterpretation across protocols.

### Why are non-Lightning deliveries non-atomic?

Liquid, Spark, and Arkade transfers do not natively compose with Lightning
HTLCs. Requiring atomicity would exclude them entirely, fragmenting the
ecosystem. By supporting non-atomic delivery with documented tradeoffs, this
bLIP enables the broadest possible asset coverage. Atomicity extensions for
specific protocols can be layered on in future bLIPs.

### Why separate asset standard from delivery protocol?

An RGB asset can be delivered on Lightning (`RGB_LN`) or on-chain
(`RGB_ONCHAIN`). A Taproot Asset can be delivered through Lightning channels
(`TAP_LN`) or via on-chain commitment (`TAP_ONCHAIN`). Separating asset
identification from delivery mechanism gives payees flexibility based on their
infrastructure capabilities.

## Backwards Compatibility

Existing [BOLT12][bolt12] implementations that do not understand these
extensions will:

- **Even types** (1100002, 1100004, 1100006, 1100102, 1100104, 1100202,
  1100204): Reject the message as containing unknown mandatory TLVs. This is
  the desired behavior — a non-asset-aware wallet MUST NOT process an
  asset-denominated offer as a normal BTC payment.

- **Odd type** (1100007): Safely ignore asset metadata. This allows partial
  display-only compatibility — a wallet that parses standard BOLT12 fields but
  ignores unknown odd TLVs can still show the offer description.

## Reference Implementation

A reference implementation is available at:

- TypeScript: `@kaleidoswap/bolt12-asset-tlv` (forthcoming)
- Rust: `kaleidoswap-bolt12` crate (forthcoming)

Repository: https://github.com/kaleidoswap/bolt12-asset-tlv

## Appendix A: Test Vectors

### Test Vector 1: Single-asset offer (RGB-USDT via RGB_LN)

**Input:**

- Asset: RGB (`0x01`), `contract_id` = 32 bytes of `0xAA`
- Protocol: `RGB_LN` (`0x00`)
- Precision: 6

**`offer_accepted_assets` payload (hex):**

```
01 01 aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa 01 00
```

Payload length: 36 bytes (1 + 1 + 32 + 1 + 1)

**`offer_asset_precision` payload (hex):**

```
01 06
```

Payload length: 2 bytes

### Test Vector 2: Multi-protocol USDT offer

**Input:**

- Asset 0: RGB (`0x01`), `contract_id` = 32 bytes of `0xAA`, protocols=[`RGB_LN`], precision=6
- Asset 1: TAP (`0x02`), `asset_id` = 32 bytes of `0xBB`, protocols=[`TAP_LN`], precision=6
- Asset 2: Liquid (`0x03`), `asset_hash` = 32 bytes of `0xCC`, protocols=[`LIQUID`], precision=8

**`offer_accepted_assets` payload (hex):**

```
03
01 aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa 01 00
02 bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb 01 01
03 cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc 01 02
```

Payload length: 106 bytes (1 + 3 * 35)

**`offer_asset_precision` payload (hex):**

```
03 06 06 08
```

Payload length: 4 bytes

### Test Vector 3: Invoice request for RGB-USDT payment

**Input:**

- Asset: RGB (`0x01`), `contract_id` = 32 bytes of `0xAA`
- Protocol: `RGB_LN` (`0x00`)
- Amount: 10000000 (10.000000 USDT)

**`asset_payment_choice` payload (hex):**

```
01 aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa 00 0000000000989680
```

Payload length: 42 bytes (1 + 32 + 1 + 8)

### Test Vector 4: Spark and Arkade offer

**Input:**

- Asset 0: Spark (`0x04`), `token_id` = 32 bytes of `0xDD`, protocols=[`SPARK`], precision=6
- Asset 1: Arkade (`0x05`), `asset_id` = 32 bytes of `0xEE`, protocols=[`ARKADE`], precision=6

**`offer_accepted_assets` payload (hex):**

```
02
04 dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd 01 03
05 eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee 01 04
```

Payload length: 71 bytes (1 + 2 * 35)

## Appendix B: bLIP-0002 Registration

The following values require registration in [bLIP-0002][blip-0002]:

### Feature Bits

| Bits    | Name                  | Context | Link   |
|---------|-----------------------|---------|--------|
| 280/281 | `bolt12_asset_offers` | I       | This bLIP |

### TLV Fields

| `tlv_stream`   | Type    | Name                          |
|----------------|---------|-------------------------------|
| `offer_tlvs`   | 1100002 | `offer_accepted_assets`       |
| `offer_tlvs`   | 1100004 | `offer_asset_precision`       |
| `offer_tlvs`   | 1100006 | `offer_asset_limits`          |
| `offer_tlvs`   | 1100007 | `offer_asset_metadata`        |
| `invreq_tlvs`  | 1100102 | `asset_payment_choice`        |
| `invreq_tlvs`  | 1100104 | `payer_protocol_hints`        |
| `invoice_tlvs` | 1100202 | `asset_payment_confirmation`  |
| `invoice_tlvs` | 1100204 | `delivery_instructions`       |
| `invoice_error_tlvs` | 1100302 | `asset_error`           |

## Appendix C: Use Cases and Wallet Behavior

The following examples illustrate how wallets and merchants use this bLIP in
practice. Each example shows the full offer/request/invoice lifecycle with
concrete field values.

### Example 1: Coffee Shop Accepting USDT

A coffee shop in El Salvador wants to price drinks in USD-stable terms while
letting customers pay from whichever wallet and protocol they use.

**Setup:** The merchant generates a reusable BOLT12 offer and prints it as a QR
code on the counter. The offer accepts USDT on three protocols:

```
offer_description:  "KaleidoSwap Coffee — Pay in USDT"
offer_amount:       5000000              (5.000000 USDT, fixed price)
offer_features:     bit 280 set

offer_accepted_assets:
  num_assets: 3
  [0] RGB       contract_id=<rgb-usdt-mainnet>   protocols=[RGB_LN]
  [1] TAP       asset_id=<tap-usdt-mainnet>      protocols=[TAP_LN]
  [2] Liquid    asset_hash=<lusdt-mainnet>        protocols=[LIQUID]

offer_asset_precision:
  [0] 6    (RGB-USDT)
  [1] 6    (TAP-USDT)
  [2] 8    (L-USDT)

offer_asset_limits:
  [0] min=1000000   max=500000000    (1 – 500 USDT)
  [1] min=1000000   max=500000000    (1 – 500 USDT)
  [2] min=100000000 max=50000000000  (1 – 500 L-USDT at precision 8)

offer_asset_metadata:
  [0] ticker="USDT"  name="Tether USD (RGB)"
  [1] ticker="USDT"  name="Tether USD (Taproot Assets)"
  [2] ticker="USDT"  name="Tether USD (Liquid)"
```

**Customer wallet behavior:**

1. Customer scans the QR code. The wallet parses the offer and sees three
   accepted USDT variants at a fixed price of 5 USDT.

2. The wallet checks the customer's balances:
   - RGB-USDT on Lightning: 120.50 USDT
   - TAP-USDT: 0
   - L-USDT: 30.00 USDT

3. The wallet auto-selects **RGB_LN** (highest balance, Lightning-native,
   atomic delivery). It displays:

   ```
   KaleidoSwap Coffee
   Pay 5.00 USDT via RGB Lightning
   [Confirm]   [Change protocol ▾]
   ```

4. If the customer taps "Change protocol", the wallet shows available
   alternatives with their tradeoffs:

   ```
   ● RGB Lightning    — Instant, atomic         ✓ 120.50 USDT
   ○ Liquid           — ~1 min confirmation      ✓  30.00 USDT
   ○ Taproot Assets   — Instant, atomic          ✗  No balance
   ```

5. Customer confirms. The wallet sends an invoice request via onion message:

   ```
   asset_payment_choice:
     asset_standard: RGB (0x01)
     asset_id:       <rgb-usdt-mainnet>
     protocol:       RGB_LN (0x00)
     amount:         5000000

   payer_protocol_hints:
     protocol:            RGB_LN
     consignment_transport: 0x00 (Storm)
     transport_data:      <33-byte Storm onion pubkey>
   ```

6. The merchant's node validates the request, constructs an invoice with
   `delivery_instructions` containing a `blinded_utxo` and `beneficiary`
   (RGB invoice URI), and returns it via onion message.

7. The wallet pays the Lightning invoice and simultaneously delivers the RGB
   consignment via Storm. The merchant validates the consignment, reveals the
   preimage, and the payment settles atomically.

8. The customer sees: `Payment complete — 5.00 USDT sent`
   The merchant's POS shows: `Received 5.00 USDT (RGB Lightning)`

### Example 2: Freelancer Invoice for a Specific Amount

A developer sends an invoice to a client for 2,500 USDT. The developer has an
RGB Lightning node and a Liquid wallet, and wants to accept payment on either.

**Setup:** The freelancer generates a single-use BOLT12 offer:

```
offer_description:  "Invoice #0042 — Backend Development (March 2026)"
offer_amount:       2500000000           (2500.000000 USDT)

offer_accepted_assets:
  num_assets: 2
  [0] RGB     contract_id=<rgb-usdt>    protocols=[RGB_LN]
  [1] Liquid  asset_hash=<lusdt>        protocols=[LIQUID]

offer_asset_precision:
  [0] 6
  [1] 8
```

The freelancer shares this offer as a `lno1...` string via email or chat.

**Client wallet behavior:**

1. The client's wallet receives the offer. It only has L-USDT on Liquid.

2. The wallet shows:
   ```
   Invoice #0042 — Backend Development (March 2026)
   2,500.00 USDT
   Paying via: Liquid Network
   [Pay Now]
   ```

3. Client confirms. The wallet sends an invoice request choosing `LIQUID`:

   ```
   asset_payment_choice:
     asset_standard: Liquid (0x03)
     asset_id:       <lusdt>
     protocol:       LIQUID (0x02)
     amount:         250000000000         (2500 at precision 8)

   payer_protocol_hints:
     protocol:             LIQUID
     blinding_pubkey:      <33-byte compressed pubkey>
     confidential_address: <client's Liquid address for change>
   ```

4. The freelancer's node returns an invoice with `delivery_instructions`:

   ```
   delivery_instructions:
     protocol:             LIQUID
     confidential_address: <freelancer's Liquid confidential address>
     asset_commitment:     <33-byte asset generator>
   ```

5. The client's wallet constructs a Liquid confidential transaction sending
   2,500 L-USDT to the freelancer's address and broadcasts it.

6. After 1–2 Liquid block confirmations (~1–2 minutes), both wallets update:
   - Client: `Payment sent — 2,500.00 USDT (Liquid, 2 confirmations)`
   - Freelancer: `Received 2,500.00 USDT (Liquid)`

**Note:** Unlike RGB_LN, this delivery is not atomic with a Lightning HTLC.
The client's wallet SHOULD show "Pending" until sufficient Liquid confirmations.

### Example 3: Open-Amount Donation Page

A Bitcoin education nonprofit accepts donations in USDT and gold-backed tokens.
The donor chooses how much to give.

**Setup:** The nonprofit creates a reusable open-amount offer (no `offer_amount`):

```
offer_description:  "Donate to Bitcoin Academy"

offer_accepted_assets:
  num_assets: 3
  [0] RGB       contract_id=<rgb-usdt>      protocols=[RGB_LN]
  [1] TAP       asset_id=<tap-usdt>         protocols=[TAP_LN]
  [2] RGB       contract_id=<rgb-xaut>      protocols=[RGB_LN]

offer_asset_precision:
  [0] 6     (USDT)
  [1] 6     (USDT)
  [2] 9     (XAUT — Tether Gold, 9 decimals)

offer_asset_limits:
  [0] min=1000000     max=0       (min 1 USDT, no max)
  [1] min=1000000     max=0       (min 1 USDT, no max)
  [2] min=1000000000  max=0       (min 1 XAUT, no max)

offer_asset_metadata:
  [0] ticker="USDT"  name="Tether USD (RGB)"
  [1] ticker="USDT"  name="Tether USD (Taproot Assets)"
  [2] ticker="XAUT"  name="Tether Gold (RGB)"
```

**Donor wallet behavior:**

1. Donor scans the QR. The wallet sees an open-amount offer with three assets.

2. The wallet displays a selection screen:
   ```
   Donate to Bitcoin Academy

   Select asset:
     ● USDT  (RGB Lightning)     Balance: 500.00
     ○ USDT  (Taproot Assets)    Balance: 0
     ○ XAUT  (RGB Lightning)     Balance: 2.150

   Amount: [________] USDT
   [Donate]
   ```

3. Donor enters 50 USDT and confirms. The wallet sends:

   ```
   asset_payment_choice:
     asset_standard: RGB (0x01)
     asset_id:       <rgb-usdt>
     protocol:       RGB_LN (0x00)
     amount:         50000000
   ```

4. The nonprofit's node returns an invoice. The wallet pays and delivers
   the RGB consignment atomically via Lightning.

### Example 4: Point-of-Sale with Spark and Arkade

A market vendor in a developing country uses a mobile POS app. Many of their
customers use Spark or Arkade wallets for their simpler onboarding UX.

**Setup:**

```
offer_description:  "Maria's Market"

offer_accepted_assets:
  num_assets: 2
  [0] Spark    token_id=<spark-usdt>    protocols=[SPARK]
  [1] Arkade   asset_id=<ark-usdt>      protocols=[ARKADE]

offer_asset_precision:
  [0] 6
  [1] 6

offer_asset_metadata:
  [0] ticker="USDT"  name="Tether USD (Spark)"
  [1] ticker="USDT"  name="Tether USD (Arkade)"
```

The vendor enters the price (e.g., 15 USDT) on their POS app, which generates
a per-transaction offer with `offer_amount: 15000000`.

**Customer wallet behavior (Spark wallet):**

1. Customer scans the QR. Their Spark wallet sees the offer accepts Spark-USDT.

2. The wallet shows:
   ```
   Maria's Market — 15.00 USDT
   Paying via Spark
   [Pay]
   ```

3. Customer taps Pay. The wallet sends an invoice request:

   ```
   asset_payment_choice:
     asset_standard: Spark (0x04)
     asset_id:       <spark-usdt>
     protocol:       SPARK (0x03)
     amount:         15000000

   payer_protocol_hints:
     protocol:          SPARK
     spark_receiver_key: <33-byte pubkey>
     spark_endpoint:    "https://spark-node.example.com"
   ```

4. The vendor's node returns `delivery_instructions` with a Spark address and
   TTXO parameters.

5. The customer's wallet initiates a Spark transfer. The Spark Operators
   validate and confirm the TTXO update.

6. Both wallets update within seconds:
   - Customer: `Sent 15.00 USDT to Maria's Market`
   - Vendor POS: `Received 15.00 USDT (Spark) ✓`

**Customer wallet behavior (Arkade wallet):**

Same flow, but the customer's wallet chooses `ARKADE` protocol. The vendor's
invoice includes `asp_pubkey`, `receiver_vtxo` descriptor, and `round_expiry`.
The customer joins the next Ark round (up to 15–60 minutes), and the payment
settles when the ASP finalizes the round. The vendor's POS shows "Pending"
during the round and "Confirmed" after.

### Example 5: Wallet Protocol Selection Logic

A wallet implementing this bLIP SHOULD use the following logic when a user
scans an offer with multiple accepted assets:

```
1. Parse offer_accepted_assets.

2. For each asset entry:
   a. Check if the wallet holds this asset (asset_standard + asset_id).
   b. Check if the wallet supports at least one of the listed protocols.
   c. Check if the wallet's balance meets offer_asset_limits.min_amount
      (or offer_amount for fixed-price offers).

3. Build a candidate list of (asset, protocol) pairs that pass all checks.

4. If the candidate list is empty:
   → Display: "You don't have any of the accepted assets."
   → Optionally suggest where to acquire the asset.

5. If exactly one candidate:
   → Auto-select it. Show confirmation screen with asset, amount, and
     protocol. Proceed on user tap.

6. If multiple candidates, rank by:
   a. Delivery atomicity: prefer Lightning-bound (RGB_LN, TAP_LN) over
      non-atomic (LIQUID, SPARK, ARKADE).
   b. Settlement speed: prefer instant (Lightning) over round-based
      (ARKADE) over block-based (LIQUID).
   c. User balance headroom: prefer the asset with the largest remaining
      balance after payment.

7. Auto-select the top-ranked candidate. Show it as the default with a
   "Change protocol" option for the user to override.

8. On confirmation:
   a. Construct invoice_request with asset_payment_choice and
      payer_protocol_hints.
   b. Send via onion message to the offer's blinded path.
   c. Wait for invoice (timeout: 30 seconds).
   d. Execute delivery per the protocol in delivery_instructions.
   e. Display success or error to the user.
```

[bolt12]: https://github.com/lightning/bolts/blob/master/12-offer-encoding.md
[bolt1-tlv]: https://github.com/lightning/bolts/blob/master/01-messaging.md#type-length-value-format
[blip-0002]: https://github.com/lightning/blips/blob/master/blip-0002.md
[rgb-spec]: https://github.com/RGB-WG/rgb-core
[blake3]: https://github.com/BLAKE3-team/BLAKE3
[bip-tap]: https://github.com/Roasbeef/bips/blob/bip-tap/bip-tap.mediawiki
[taproot-assets]: https://github.com/lightninglabs/taproot-assets
[liquid-docs]: https://docs.liquid.net/
[elip-0150]: https://github.com/ElementsProject/ELIPs/blob/main/elip-0150.mediawiki
[spark-docs]: https://docs.spark.money/
[ark-protocol]: https://ark-protocol.org/
[arkade-assets]: https://blog.arklabs.xyz/native-assets-on-bitcoin-introducing-arkade-assets/
