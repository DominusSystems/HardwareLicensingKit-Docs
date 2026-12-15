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

## Quick Start (Blueprint)

### 1. Enable the Plugin
1. Copy the `HardwareLicensingKit` folder into your project's `Plugins/` directory (or install from Fab).
2. Open your project in Unreal Engine 5, go to **Edit -> Plugins**, search for **Hardware Licensing Kit**, enable it, and restart the editor.

### 2. Set a Runtime Signing Secret
Call **`Set Runtime Signing Secret`** early in your application lifecycle (e.g., on `Event BeginPlay` or in your `GameInstance`) and pass your private signing key.

### 3. Generate a License File
1. Call **`Get Device Fingerprint`** to retrieve the current machine's hardware ID.
2. Call **`Generate License File with Runtime Secret`** (or **`Generate License File`**).
3. Connect **`Make HLKLicenseClaims`** to the `Claims` pin and fill in:
   * **Product**: Your application or game identifier (e.g., `MyGame`).
   * **Device Fingerprint**: Connect the output from `Get Device Fingerprint`.
   * **Expires Utc**: Optional ISO-8601 UTC timestamp (e.g., `2027-12-31T23:59:59Z`).
4. Set **`Output File Path`** (e.g., `FPaths::ProjectSavedDir() + "license.lic"`).

### 4. Validate a License File
1. Call **`Validate License File with Runtime Secret`** (or **`Validate License File`**).
2. Provide the **`License File Path`** and optional **`Expected Product`**.
3. Enable **`bValidate Current Device`** to enforce hardware locking.
4. Break the returned **`FHLKValidationResult`** struct to check:
   * **`Valid`** (`bool`): `true` if the signature, product, expiration, and device fingerprint are valid.
   * **`Code`**: Status/error enum code.
   * **`Message`**: Human-readable validation status message.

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
