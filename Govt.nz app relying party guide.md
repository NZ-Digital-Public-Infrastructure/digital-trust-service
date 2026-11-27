# Relying Party Technical Guide

This page describes technical requirements for verifier tools that verify credentials accredited under the New Zealand Digital Identity Standards Trust Framework (DISTF). 

* [Govt.nz app wallet properties](#govtnz-wallet-properties)
* [Credential requests](#credential-request)
  * [Privacy](#privacy)
  * [Selective disclosure](#selective-disclosure)
* [Trust model](#trust-model)
  * [DISTF VICAL](#distf-vical)
  * [Certificate Revocation Lists](#certificate-revocation-lists)
* [Credential status checks](#credential-status-checks)
  * [Status list caching](#status-list-caching)

## Background

The [Govt.nz app](https://www.govt.nz/about/the-govt-nz-app/) contains a DISTF accredited wallet that may hold accredited digital credentials. Relying parties may use in-person or online verifier tools to verify credentials in the wallet.

The wallet does not require reader authentication during credential verification as New Zealand does not currently have a formal framework for regulation of relying parties. Relying parties remain subject to applicable privacy obligations, including the Privacy Act 2020.

These sections of the Draft DISTF Reference Architecture provide more details about relying party roles and obligations in the digital credential ecosystem:

* [Privacy](https://github.com/nz-trust-framework/DISTF-reference-architecture/blob/main/4-PRIVACY.md)
* [Relying party role](https://github.com/nz-trust-framework/DISTF-reference-architecture/blob/main/5-ROLES.md#54-relying-party)
* [Verifying services](https://github.com/nz-trust-framework/DISTF-reference-architecture/blob/main/7-TRUST.md#734-verifying-service)

## Govt.nz wallet properties

The wallet uses the [MATTR Pi mDocs Holder SDK](https://learn.mattr.global/docs/holding/sdk-overview). 

The wallet supports in-person verification compliant with ISO 18013-5, and online presentation through either the Digital Credentials API or redirect flow using ISO 18013-7 Annex B, modelled on OpenID4VP Draft 18. It does not current support OpenID4VP 1.0.

Refer to the [Credential presentation](https://github.com/NZ-Digital-Public-Infrastructure/govt-nz-app-wallet/blob/main/Govt.nz%20app%20wallet%20technical%20guide.md#credential-presentation) section of our wallet technical guide for more details of credential presentation compatibility and wallet behaviour.

## Credential request

Credential verification requests should follow the [privacy principles](https://www.privacy.org.nz/privacy-principles/) of the Privacy Act 2020.

### Privacy

Where personally identifiable information is sought, the verifying service should provide the user with a privacy statement that states:

* why the information is being collected
* which PII is being stored
* what is shared with third parties
* the required retention period for the data
* states whether the data is shared with any other third parties (and with whom)

The presentation request must use the `intent_to_retain` parameter to indicate which data from the credential will be stored by the relying party. 

### Selective disclosure

A core privacy benefit of digital credentials is selective disclosure. Only the minimum necessary attributes should be required in a credential verification.

If there is a legal requirement for proof of age in a credential verification, this should be achieved using `age_over_nn` claims rather than retrieving the holder's date of birth.

## Trust model

Verifiers must manage a collection of the Issuing Authority Certificate Authority (IACA) public keys for trusted credential issuers and use these when validating that a credential has been signed by a trusted issuer.  

### DISTF VICAL

The [Digital Trust Service](https://github.com/NZ-Digital-Public-Infrastructure/digital-trust-service) provides a Verified Issuer Certificate Authority List (VICAL) that IACA certificates used in the issuance of DISTF accredited credentials.

Relying parties can retrieve the VICAL and decode the payload to extract IACAs for storage in a local trust store. Refer to the MATTR documentation for further detail:
* [How to consume a VICAL as a relying party](https://learn.mattr.global/docs/digital-trust-service/vical-consumption)

The VICAL can be regularly retrieved to ensure that the local trust store has the current list certificates for accredited credentials. 

### Certificate Revocation Lists

Certificate Revocation Lists (CRLs) are used to communicate information about revoked certificates to relying parties. The certificates may be IACAs, Document Signer Certificates (DSCs), or Status List Signer Certificates (SLSCs). 

Revocation could occur in various scenarios, including where a private key is compromised, where a certificate was created with incorrect configuration, or where the issuer is no longer accredited. 

Each IACA includes the endpoint for the associated CRL Distribution Point (CDP). Relying parties should regularly check the CDP to get the latest published CRL, in order to ensure that any credentials or status lists signed by compromised certificates are identified and not trusted. 

Relying parties should consider what the appropriate period for checking the CRL is, based on the potential impact of passing a credential that had been signed with a certificate that has since been revoked. 

A CRL contains a `nextUpdate` field after which the CRL **must** be checked. For DISTF credentials, CRLs are regularly updated on a 90 to 120 day cycle.  

## Credential status checks

All DISTF accredited credentials with an expiry period of over 72 hours must provide means for revoking the credential. The wallet supports this through use of the [Token Status List](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-status-list-14) mechanism.

A credential presented during a verification will include a status list endpoint and an index value. The index is a pointer to the item in the referenced status list, indicating whether the credential is valid or permanently revoked.

The status must be checked during a credential validation, either through directly checking the published status list or checking a cached copy.  

### Status list caching

Relying parties may locally cache status lists as an alternative to doing a live check on the published status list endpoint. This can enable faster and more reliable verifications as there is no dependency on the availability of the status list during a verification. It further enables offline in-person credential checks. 

IACAs for DISTF accredited credentials include a pointer to the status list distribution point:

* The extension with `extnID 1.3.6.1.4.1.61546.100` has `extnValue` which is the BER encoding of an ASN1 UTF8String of the status list distribution endpoint. The endpoint publishes a JSON array of status list tokens, each of which may contain the status details for up to 500,000 credentials. 

The signed status list token includes indicators for how often the list should be retrieved:

* `ttl` (CBOR claim 65534) Time to Live (seconds): The recommended duration before re-retrieving the status list. This duration is selected by the issuer to be appropriate for the type of credential, balancing the risk of a relying party accepting a recently revoked credential with the practicalities of frequently retrieving the status list.
* `exp` (CBOR claim 4): Timestamp at which the token expires and **must not be used** for checking credential status.


## Credential verification for New Zealand government 

New Zealand Crown agencies, Crown entities, and State services may use the online credential verification capabilities of the All of Government Digital Credential Issuance Platform (DCIP). The verification capability is included in the fee charged to entities that issue credentials. Entities that do not issue credentials and only require the verification capability will be charged an annual fee. 

Refer to the [DCIP documentation](https://github.com/NZ-Digital-Public-Infrastructure/nz-digital-credential-issuance-platform/blob/main/README.md#using-the-dcip) for information about how to onboard to the DCIP for credential issuance and/or verification. 

The MATTR documentation describes how to use the platform for remote verification:

* [Remote verification overview](https://learn.mattr.global/docs/verification/remote-overview)

Marketplace provides access to alternative verification solutions or additional capability that may be required (such as hardware) from approved vendors. This reduces procurement and security efforts.

* [Digital Identity Services - Marketplace](https://www.marketplace.govt.nz/about-marketplace/whats-open-on-marketplace/digital-identity/digital-identity-services)
* [Approved suppliers - Marketplace](https://www.marketplace.govt.nz/about-marketplace/whats-open-on-marketplace/approved-suppliers)
