---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

keywords: direct link, direct link dedicated, direct link connect

subcollection: dl

---

{{site.data.keyword.attribute-definition-list}}

# Getting started with {{site.data.keyword.dl_short}} to connect on-premises resources
{: #get-started-with-ibm-cloud-dl}

Learn how to use {{site.data.keyword.dl_short}} to connect your on-premises resources to your {{site.data.keyword.cloud_notm}} resources, including the Connect and Dedicated offerings.
{: shortdesc}

Use {{site.data.keyword.dl_short}} to seamlessly connect your on-premises resources to your cloud resources. The speed and reliability of {{site.data.keyword.dl_short}} extends your organization’s data center network and offers more consistent, higher-throughput connectivity, keeping traffic within the IBM Cloud network.

{{site.data.keyword.dl_short}} highlights include:

* Free global routing with bring your own IP (BYIOP) support
* Flexible bandwidth options (1, 2, 5, and 10 Gbps)
* Integrated support for virtual routing, dynamic path selection, and VPC connectivity
* Metered billing with no price increase compared to Direct Link on Classic
* Automated ordering experience through API integration with partners

## {{site.data.keyword.dl_short}} Connect
{: #get-started-with-direct-link-connect}

Use a service provider to quickly establish and deliver connectivity to IBM Cloud locations. These service providers are already connected to the IBM Cloud network that uses multi-tenant, high capacity links (also known as network-to-network interfaces, or NNI).

To get started using {{site.data.keyword.dl_full_notm}} Connect, follow these [instructions](/docs/dl?topic=dl-how-to-order-ibm-cloud-dl-connect) for ordering the service.

## {{site.data.keyword.dl_short}} Dedicated
{: #get-started-with-direct-link-dedicated}

Terminate a single-tenant, fiber-based, cross-connect into your own IBM Cloud Private network connection. This offering is also used by colocation facilities that are next to IBM Cloud PoPs and data centers. To get started with {{site.data.keyword.dl_full_notm}} Dedicated, follow these [instructions](/docs/dl?topic=dl-how-to-order-ibm-cloud-dl-dedicated) for ordering the service.

When ordering Direct Link Dedicated, you can enable MACsec to secure Ethernet connections between your on-premises network and IBM Cloud. Direct Link now supports MACsec encryption and BGP MD5 authentication using IBM Cloud Secrets Manager for key management. Secrets Manager is the recommended alternative to Hyper Protect Crypto Services (HPCS) and Key Protect, providing centralized secret management with built-in versioning, rotation, and access control. For more information, see [Planning for the Direct Link MACsec feature](/docs/dl?topic=dl-dl-planning-considerations#macsec-feature-dedicated).

## Learn more
{: #learn-more}

* IBM Cloud highly recommends that you establish a second, diverse direct link to prevent outages, whether unplanned, or planned due to maintenance. For more information, see [Models for diversity and redundancy in Direct Link](/docs/dl?topic=dl-models-for-diversity-and-redundancy-in-direct-link).

* If you require a diverse, redundant, or multi-cloud deployment for Direct Link Connect, see [Alternatives for your Direct Link Connect deployment](/docs/dl?topic=dl-alternatives-for-your-ibm-cloud-direct-link-deployment).

* For more information about {{site.data.keyword.dl_short}} offerings, see the [FAQs](/docs/dl?topic=dl-faqs).

Currently, a migration path does not exist from {{site.data.keyword.dlc_short}} offerings to {{site.data.keyword.dl_short}}. You must order a new {{site.data.keyword.dl_short}} Dedicated or {{site.data.keyword.dl_short}} Connect connection.
{: note}
