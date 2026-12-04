---

copyright:
  years: 2023, 2026
lastupdated: "2026-12-04"

keywords: direct link

subcollection: dl

---

{{site.data.keyword.attribute-definition-list}}

# Why can't I reach my VPC virtual server instance over a direct link?
{: #troubleshoot-unable-connect-vsi}
{: troubleshoot}
{: support}

Your direct link connection is established and the route report shows on-premises and VPC routes, but you can't reach your VPC virtual server instance.
{: shortdesc}

Because Direct Link BGP is in an established state, on-prem and VPC routes are shown in the route report; however, on-prem customers cannot reach the VPC virtual server instance.
{: tsSymptoms}

The virtual server instance is powered off because the VPC is in suspended state.
{: tsCauses}

Verify that both your virtual server instance and VPC are not in suspended state. If they are in suspended state, you are unable to connect to them regardless of the BGP status and routes.
{: tsResolve}
