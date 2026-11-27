# RSA Digital Signature — UI Contribution

**Academic group project · Information Security · 2025**

## Overview
The group project studied RSA-based digital signatures and demonstrated a user workflow for generating a key pair, choosing data, signing it, and verifying whether the signature and data remained consistent.

## My confirmed contribution
My assigned responsibility was the **application UI and user interaction flow** for the digital-signature demonstration.

I do not claim authorship of the RSA mathematical implementation, key-generation logic, signing algorithm, or verification algorithm. Those cryptographic components are described in the group report as group implementation work.

## Demonstrated UI workflow
- Generate a public/private key pair from the application interface.
- Enter text or select a file as the data to be signed.
- Start the signing workflow and display the SHA-256 digest and signature result.
- Load data and a signature for verification.
- Display outcomes for a valid signature, a modified signature, and modified source data.

## Project context
- **Language / environment described in the group report:** C# and Microsoft Visual Studio 2022.
- **Cryptographic concepts:** RSA public/private key pair, SHA-256 hashing, signing, and verification.
- **Validation scenarios:** valid signature; tampered signature; modified signed data.

## Materials and source status
- Contribution statement: CONTRIBUTION.md
- UI workflow notes: UI_WORKFLOW.md

The original UI source-code folder was not included in the files available for this portfolio upload. This repository documents the confirmed UI contribution and project context; it is not currently a runnable application repository.

## Security limitation
This was an educational demonstration. The group report describes a simplified implementation and should not be treated as a production-grade digital-signature system. Do not use it to sign real documents or protect sensitive data. Production systems should use vetted cryptographic libraries, standardized signature schemes, safe key generation and storage, and appropriate certificate / PKI validation.
