---

copyright:
  years: 2026
lastupdated: "2026-12-08"

keywords:

subcollection: dl

---

{{site.data.keyword.attribute-definition-list}}

# Ordering {{site.data.keyword.dl_short}} Dedicated Hosting
{: #how-to-order-ibm-cloud-direct-link-dedicated-hosting}
{: help}
{: support}

Learn how to order {{site.data.keyword.dl_short}} Dedicated Hosting (DLDH), a colocation solution for deploying supported infrastructure adjacent to an {{site.data.keyword.cloud_notm}} data center.
{: shortdesc}

Direct Link Dedicated Hosting (DLDH) provides a colocation solution that allows clients to deploy supported infrastructure adjacent to an {{site.data.keyword.cloud_notm}} data center. From this colocation environment, clients can use Direct Link Dedicated to establish private, dedicated connectivity to {{site.data.keyword.cloud_notm}}. This solution supports hybrid cloud architectures that require low latency, high bandwidth, and reliable network connectivity.

## Contact the Direct Link Dedicated Hosting team
{: #contact-dldh-team}

Submit your colocation requirements by sending an email to the {{site.data.keyword.cloud_notm}} Direct Link Dedicated Hosting team at **[IBM-DLDHTeam@wwpdl.vnet.ibm.com](mailto:IBM-DLDHTeam@wwpdl.vnet.ibm.com)**.

When contacting the team, provide as much of the following information as possible. Use the following format:

* Customer Name
* Preferred Data Center Location
* Required Start Date
* Contract Term (for example, 12, 24, 36 months)
* Rack/Cabinets Requirement (No. of racks or cabinets)
* Do you need a dedicated cage? Y/N
* Power Requirement (kW per rack or total kW)
* Cross-Connect Requirement (Quantity and Fiber/Copper)
* Cloud Connectivity Requirements (Number of Direct Links to IBM Cloud)
* Colo to Outside Connectivity Requirements (number of ISP/DIA links to connect from Colo environment to Outside World)
* Additional Services Required (Remote Hands, Smart Hands, etc.)
* Any Special Requirements or Comments
* IBM Tech Account Lead/Account Representative

## How long does the process take?
{: #dldh-process-timeline}

The colocation and the connectivity portion typically include the following timeframes:

* **Requirement qualification:** up to **3 business days** from receipt of complete requirements.
* **Formal pricing proposal:** up to **10 business days** from the feasibility and opportunity/requirement qualification.
* **Colocation build:** Deployment typically takes **30–180 days** after {{site.data.keyword.cloud_notm}} places the build order with the colocation provider, depending on the agreed solution and timeline during contracting. This can vary depending on scale and complexity of the build-out and will be communicated and agreed upon before moving forward.
* **Cross-connect:** After {{site.data.keyword.cloud_notm}} provides the Letter of Authorization/Connecting Facility Assignment (LOA/CFA), the colocation or facility provider typically takes **2–10 business days** to complete the cross-connect, depending on the facility provider and order priority.
* **IP assignment:** {{site.data.keyword.cloud_notm}} completes the IP assignment within **3 business days** after the cross-connect is complete.

These timeframes are estimates. The overall process can take longer if additional colocation, contracting, facility, or connectivity work is required. The timelines for Direct Link orders placed through the IBM Cloud console are separate from the DLDH team's scope of work.

## What to consider before you get started
{: #dldh-before-you-start}

Before you contact the Direct Link Dedicated Hosting team, review the following considerations to help you prepare.

### Colocation and connectivity
{: #dldh-colocation-connectivity}

Determine where you want to deploy the Direct Link Dedicated Hosting service and confirm that the required colocation and connectivity services are available at that location. To see the {{site.data.keyword.cloud_notm}} regions where Direct Link Dedicated Hosting is available, see [IBM Cloud region and data center locations for resource deployment](/docs/overview?topic=overview-locations).

You are responsible for getting the orders placed for ISP links from Colo to Outside world connectivity. Direct Links from Colo to {{site.data.keyword.cloud_notm}} can be ordered through the {{site.data.keyword.cloud_notm}} console.

### Redundant connectivity
{: #dldh-redundant-connectivity}

Direct Link Dedicated Hosting requires **dual uplinks** for redundant connectivity. The uplinks connect to separate {{site.data.keyword.cloud_notm}} cross-connect routers. Your network must use BGP with ECMP or appropriate routing preferences to provide redundancy and traffic distribution.

{{site.data.keyword.cloud_notm}} highly recommends establishing a second, diverse Direct Link to help protect against planned and unplanned outages.

### Cross-connect
{: #dldh-cross-connect}

After the Direct Link order is established, {{site.data.keyword.cloud_notm}} provides an LOA/CFA with the information required to order the cross-connect. Provide the LOA/CFA to the DLDH team or your connectivity provider so the cross-connect can be ordered and completed.

After the cross-connect is completed, provide the completion notice to {{site.data.keyword.cloud_notm}} as instructed by the Direct Link Dedicated Hosting team.

## Next steps
{: #dldh-next-steps}

To get started with Direct Link Dedicated Hosting, complete the following steps.

1. Review the [Direct Link prerequisites](/docs/dl?topic=dl-ibm-cloud-dl-prerequisites). In particular, consider your colocation provider, cross-connect requirements, connectivity requirements, and redundancy needs.
1. Contact the Direct Link Dedicated Hosting team at **[IBM-DLDHTeam@wwpdl.vnet.ibm.com](mailto:IBM-DLDHTeam@wwpdl.vnet.ibm.com)** to discuss your requirements and get started.

## Related link
{: #related-links-dldh}

[Direct Link Dedicated Hosting locations](/docs/dl?topic=dl-locations#dedicated-hosting-locations)
