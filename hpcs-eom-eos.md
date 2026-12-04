---

copyright:
  years: 2026
lastupdated: "2026-12-04"

keywords: HPCS, end of marketing, end of service, MACsec, CAK, BGP MD5, Secrets Manager

subcollection: dl

---

{{site.data.keyword.attribute-definition-list}}

# Action required: HPCS end of service for Direct Link keys and migration to Secrets Manager
{: #hpcs-eom-eos}

Hyper Protect Crypto Services (HPCS) support for {{site.data.keyword.dl_short}} keys ends on 28 March 2027. Migrate MACsec CAKs and BGP MD5 keys to Secrets Manager before that date.
{: shortdesc}

IBM Cloud is announcing the End of Marketing (EoM) and End of Service (EoS) for using IBM Cloud Hyper Protect Crypto Services (HPCS) to store MACsec Connectivity Association Keys (CAKs) and Border Gateway Protocol (BGP) Message Digest 5 (MD5) authentication keys with IBM Cloud Direct Link.

Direct Link clients can continue using existing HPCS-backed keys until the Direct Link EoS date of 28 March 2027, which aligns with the overall HPCS EoS date. However, Direct Link no longer allows new MACsec CAKs or BGP MD5 authentication keys to be created by using HPCS after the EoM date of 31 December 2026.

## Effective dates
{: #hpcs-eom-eos-dates}

* **End of Marketing (EoM):** 31 December 2026 at 00:01 UTC. Direct Link disables new HPCS key creation.
* **End of Service (EoS):** 28 March 2027 at 00:01 UTC. Direct Link ends support for all HPCS key references, and HPCS instances are deleted.

## Required client action
{: #hpcs-eom-eos-action}

If you currently use HPCS to store MACsec CAKs or BGP MD5 authentication keys for Direct Link, evaluate your migration options and complete migration planning before the EoM date of 31 December 2026.

Existing HPCS key references in Direct Link continue to operate and remain supported through the Direct Link EoS date of 28 March 2027. After the EoS date, IBM Cloud Direct Link no longer accepts or supports HPCS key references, and remaining HPCS instances are deleted. You must complete all migration activities before this date to avoid disruption to network encryption and routing sessions.

IBM recommends migrating all Direct Link authentication keys to IBM Cloud Secrets Manager.
{: important}

### Understanding which connections are impacted
{: #hpcs-eom-eos-impacted}

To identify whether your connections are affected, review the following information.

* **MACsec on Direct Link Dedicated:** You are affected if your connection uses MACsec CAKs (including primary and fallback CAKs) that are stored as key resources in an HPCS instance.
* **BGP MD5 authentication:** You are affected if your Direct Link connection (Direct Link Connect or Direct Link Dedicated) references MD5 authentication keys that are stored in an HPCS keystore.
* **No action required:** You don't need to take action for Direct Link gateways that don't use HPCS-backed keys or that already use IBM Cloud Secrets Manager.

### Available options when you migrate your keys
{: #hpcs-eom-eos-migrate}

IBM Cloud Secrets Manager is the designated replacement platform for Direct Link security credentials. It provides centralized secret management, single-tenant isolation (dedicated HashiCorp Vault deployment), automated secret rotation, IAM-governed access with full auditability, and compliance certifications including ISO 27001, SOC, PCI DSS, GDPR, ISMAP, C5, and ENS High.

To migrate your keys, complete the following steps. For detailed instructions, see [Migrating Direct Link MACsec CAKs and MD5 keys from HPCS to Secrets Manager](/docs/dl?topic=dl-hpcs-migration).

1. **Inventory your Direct Link connections.** Identify connections that use MACsec or BGP MD5 authentication and reference HPCS keys. Record the HPCS region, instance ID, and key ID for each.
2. **Retrieve the key material from HPCS.** Use the IBM Cloud CLI (`ibmcloud kp key show`). The key is the Base64-encoded payload value, used exactly as returned.
3. **Create each key in Secrets Manager.** Create an Arbitrary secret in your Secrets Manager instance. Preserve the key value exactly as required by Direct Link. Whitespace or encoding changes can prevent session establishment.
4. **Confirm that Direct Link can access the secrets.** Verify that the required IAM service-to-service authorizations and any applicable resource policies are properly configured.
5. **Schedule a maintenance window.** Update each connection's configuration to reference the Secrets Manager secret CRN. The MACsec or BGP session resets during this update, so coordinate the change with peer-side changes.
6. **Validate the connection.**
    * For MACsec, confirm that the session is secure and operational.
    * For BGP MD5 authentication, confirm that the BGP session reaches `Established` and routes are exchanged.
    * If issues arise, revert to the HPCS key reference and troubleshoot.
7. **Remove the HPCS key material.** Only after you confirm successful migration, remove unused HPCS key material and update your internal records with the Secrets Manager secret CRNs.

### Best practices for your migration
{: #hpcs-eom-eos-best-practices}

* **Migrate early:** Complete your migration before 31 December 2026 to avoid deadline pressure ahead of the 28 March 2027 deletion deadline.
* **Plan for session resets:** Because the cutover involves a brief, planned session reset for each connection, schedule each change during a standard maintenance window.
* **Maintain rollback readiness:** Don't delete HPCS key material until you validate that the connection is active and stable with Secrets Manager.
* **Coordinate peer-side updates:** Ensure that on-premises routers and MACsec peer configurations are ready for coordinated key rotation.

## Troubleshooting or requesting support
{: #hpcs-eom-eos-support}

IBM Support investigates each issue on a case-by-case basis. If you have questions or need assistance with your migration, contact your IBM Cloud representative, IBM Cloud Business Partner, or open a support case in the [IBM Cloud Support Center](https://cloud.ibm.com/unifiedsupport/supportcenter){: external}.

## Related resources
{: #hpcs-eom-eos-related}

* [Migrating Direct Link MACsec CAKs and MD5 keys from HPCS to Secrets Manager](/docs/dl?topic=dl-hpcs-migration)
* [Hyper Protect Crypto Services deprecation notice](/docs/hs-crypto?topic=hs-crypto-deprecation)
* [IBM Cloud Direct Link with IBM Cloud Secrets Manager](https://community.ibm.com/community/user/blogs/premnath-jaganathan/2026/03/09/bringing-enterprise-grade-security-to-ibm-cloud){: external}
* [MACsec on Direct Link Dedicated](https://www.ibm.com/new/announcements/bolstering-security-introducing-macsec-on-direct-link-dedicated){: external}
* [IBM Cloud Secrets Manager documentation](/docs/secrets-manager)
