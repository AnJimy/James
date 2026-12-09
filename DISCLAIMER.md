# Disclaimer

> [!WARNING]
> **Modifying CAN bus messages on a vehicle can cause dangerous behaviour
> or permanently damage your car.** The CAN bus carries braking, steering,
> airbag, and powertrain control signals. A malformed or out-of-spec frame
> can have serious physical consequences.

> [!WARNING]
> **FSD is a premium Tesla feature and must be properly purchased or
> subscribed to.** This project intercepts and modifies UI configuration
> frames at the CAN bus level. It does not bypass any cryptographic
> entitlement check on Tesla's servers, and using it without an active
> subscription is a violation of Tesla's Terms of Service. Doing so is
> your decision and your risk.

> [!CAUTION]
> **Tesla has begun issuing VIN-level bans** (confirmed April 2026,
> issue #18). Affected vehicles lose the TLSSC toggle silently — no OTA
> update, no warning. The ban persists across account transfers, FSD
> re-subscriptions, and software reinstalls from Service. Pulling the
> SIM card before use reduces but does not eliminate detection risk.

This project is published for testing, research, and educational purposes.
It is intended for use on **private property** and **off public roads**
unless and until you have your own legal opinion that operating it on a
public road is permitted in your jurisdiction.

The authors and contributors accept **no responsibility** for:
- Damage to your vehicle, including warranty voiding
- Personal injury or property damage
- Tesla account suspension or service revocation
- Violation of road traffic regulations in your country
- Civil or criminal liability arising from any of the above

If you don't fully understand what each setting does, **do not enable it
on a vehicle that drives on a public road**.

Modifying vehicle systems may void your warranty and may violate local
laws. You are solely responsible for what you do with this. Full safety
and responsible-use notes in [`SECURITY.md`](SECURITY.md).
