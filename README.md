# Hardware Licensing Kit (HLK) — Unreal Engine 5 Documentation

**Hardware Licensing Kit** is a lightweight, offline-first C++ and Blueprint plugin for Unreal Engine 5 that provides hardware-bound license generation, cryptographic signing, and runtime validation without requiring external servers or third-party dependencies.

---

## Features

* **Hardware Device Fingerprinting**: Generates a deterministic device fingerprint (`GetDeviceFingerprint`) tied to the host machine.
* **Offline License Generation & Validation**: Create and verify signed `.lic` files directly in Blueprint or C++.
* **Runtime Secret Management**: Set and manage signing secrets dynamically at runtime (`SetRuntimeSigningSecret`) without hardcoding keys into shipped assets.
* **Claim-Based Licensing**: Bind licenses to specific product names, licensees, versions, expiration dates (UTC), and hardware fingerprints.
* **Zero External Dependencies**: Built purely with Unreal Engine's native C++ modules.

---

## Blueprint API Reference

| Node Name | Category | Description |
| :--- | :--- | :--- |
| `Get Device Fingerprint` | `Hardware Licensing Kit \| Secrets` | Retrieves the unique hardware fingerprint of the current machine. |
| `Set Runtime Signing Secret` | `Hardware Licensing Kit \| Secrets` | Stores the signing secret in memory for subsequent runtime issuance/validation calls. |
| `Generate License File` | `Hardware Licensing Kit \| Issuance` | Generates a signed `.lic` file using an explicit signing secret. |
| `Generate License File with Runtime Secret` | `Hardware Licensing Kit \| Issuance` | Generates a signed `.lic` file using the active runtime secret. |
| `Validate License File` | `Hardware Licensing Kit \| Validation` | Validates a `.lic` file against an explicit signing secret, product name, expiration, and device ID. |
| `Validate License File with Runtime Secret` | `Hardware Licensing Kit \| Validation` | Validates a `.lic` file using the active runtime secret. |

---

## Security Best Practices

* **Do not ship license generation tools to end users**: Keep license issuance inside an internal admin build or separate tool, and ship only the validation logic in your public game/app build.
* **Protect your signing secret**: Avoid storing raw signing secrets in plain text inside public Blueprints; fetch or assemble the secret dynamically at runtime.

---

## Support

For technical support, bug reports, or integration questions, please contact **Dominus Systems**.
