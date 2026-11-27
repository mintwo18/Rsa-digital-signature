# Digital-Signature UI Workflow

The group demonstration presented the following interaction sequence:

1. Generate a key pair from the interface.
2. Enter text or upload a data file.
3. Start the signing process.
4. Display the SHA-256 digest and generated signature.
5. Load the data and signature at the verification stage.
6. Run verification and display the result.

## Scenarios shown in the group report

| Scenario | Expected demonstration outcome |
|---|---|
| Original data and matching signature | Verification succeeds |
| Modified signature | Signature is reported as invalid |
| Modified source data | Data-integrity verification detects the change |

**Personal contribution boundary:** My confirmed role was the UI and user interaction flow. The RSA cryptographic core was group implementation work and is not presented here as my individual coding contribution.
