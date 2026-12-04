---

copyright:
  years: 2021, 2026
lastupdated: "2026-12-04"

keywords: direct link

subcollection: dl

---

{{site.data.keyword.attribute-definition-list}}

# Setting up BGP MD5 authentication keys for a direct link
{: #dl-md5}

Learn how to set up Border Gateway Protocol (BGP) Message Digest 5 (MD5) authentication keys to secure the BGP sessions between peers.
{: shortdesc}

Border Gateway Protocol (BGP) authentication is an added layer of security that enables routers to share information only if they can verify that they are communicating with a trusted source, based on a key. TCP MD5 authentication between BGP peers verifies each transmitted message sent through the BGP session.

## BGP authentication requirements
{: #bgp-md5-important-notices}

Adhere to the following BGP MD5 authentication requirements:

 * Create BGP MD5 keys as imported, **type-standard keys** (not root keys). Base64-encode the key material you provide and ensure the original string does not exceed 126 printable ASCII characters in length. For more information, see [Creating base64-encoded encryption keys](/docs/dl?topic=dl-create-encryption-keys).

   The key material must be base64-encoded and can be up to 7,500 bytes. The key name (different from the key material) is a unique, human-readable name for easy identification of your key.
   {: note}

 * During an authenticated BGP session, BGP peers must be configured with the same key to establish a BGP neighbor relationship. Routers that are configured with a different key cannot maintain a BGP neighbor relationship.

## Setting up BGP MD5 authentication keys
{: #setting-up-bgp-md5-keys}

You can store your keys in either Secrets Manager, Hyper Protect Crypto Services (HPCS), or Key Protect. To configure BGP MD5 authentication, follow these steps:

1. Set up a keystore instance with keys. For instructions, choose from the following:

   * [Secrets Manager: Getting started with Secrets Manager](/docs/secrets-manager?topic=secrets-manager-getting-started)
   
   * [HPCS: Creating and importing encryption keys](/docs/hs-crypto?topic=hs-crypto-tutorial-import-keys)
   
   * [Key Protect: Getting started with encryption keys](/docs/key-protect?topic=key-protect-getting-started-tutorial)

   
   If you use HPCS, it is important to note that the `"extractable": <key_type>` value is set to `true` for standard keys.
   {: note}
   

1. After you create encryption keys for Direct Link, use IBM Cloud Identity and Access Management (IAM) to grant authorization between your instance and the Direct Link service. You can grant access at the instance level to allow Direct Link to use all keys within the instance, or on a key-by-key basis. For instructions, see [Using authorizations to grant access between services](/docs/iam?topic=iam-serviceauth&interface=ui).

   If you use Key Protect, select **Resources based on selected attributes** after you select **Direct Link** as the Source service. Then, for Resource type, select either **Direct Link Connect** or **Direct Link Dedicated**, followed by **Key Protect** as the Target service. Do not select **Source resource group** as doing so causes an error when used with a Direct Link resource type.
   {: important}

   You should grant access to all keys in the instance; otherwise, you must grant a new service-to-service authorization each time that you want to use a different key for Direct Link. As long as a key is in use by your gateway, you should never delete it, nor should you revoke the service-to-service authorization.

1. If the Secrets Manager, HPCS, or Key Protect instance has a context-based restriction (CBR) rule, a Direct Link Service Reference must be added to the network zone of that rule. For instructions, see [How Direct Link integrates with context-based restrictions](/docs/dl?topic=dl-cbr&interface=cli#cbr-overview).

## Next step
{: #md5-next-step}

[Activate BGP MD5 authentication](/docs/dl?topic=dl-enable-disable-md5#dl-enable-md5)
