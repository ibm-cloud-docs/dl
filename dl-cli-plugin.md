---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-04"

subcollection: dl

keywords: command line interface, commands, CLI, cli plug-in, ibmcloud dl, dl-cli, direct link gateway, virtual connection, route filter, route report, MACsec, CAK, BGP, AS prepend

content-type: cli-docs

---

{{site.data.keyword.attribute-definition-list}}

# {{site.data.keyword.dl_short}} CLI plug-in command reference for {{site.data.keyword.cloud_notm}}
{: #dl-cli}

Use the {{site.data.keyword.dl_short}} CLI plug-in to manage direct link gateways, virtual connections, route filters, and MACsec keys from the {{site.data.keyword.cloud_notm}} CLI.
{: shortdesc}

The {{site.data.keyword.dl_short}} CLI plug-in adds the `ibmcloud dl` commands to the {{site.data.keyword.cloud_notm}} CLI. Each command section in this reference shows the syntax, describes every option, and gives examples. Most commands require a gateway ID, which you can list by running `ibmcloud dl gateways`.

## Before you begin
{: #cli-ref-prereqs}

Complete these steps to install and use the {{site.data.keyword.dl_short}} CLI plug-in. The plug-in runs inside the {{site.data.keyword.cloud_notm}} CLI and manages your direct link gateways and their associated resources.

1. Install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-install-ibmcloud-cli).
1. Install the `dl-cli` plug-in to the {{site.data.keyword.cloud_notm}} CLI.

   To install the plug-in, enter the following command.

   ```sh
   ibmcloud plugin install dl-cli
   ```
   {: pre}

1. Log in to {{site.data.keyword.cloud_notm}} by running `ibmcloud login`. Your IAM access determines which commands you can run. For more information, see [Managing access to {{site.data.keyword.dl_short}} with IAM](/docs/dl?topic=dl-iam).

---

## `ibmcloud plugin show dl-cli`
{: #show-plugin-info}

Display the installed version and commands of the {{site.data.keyword.dl_short}} CLI plug-in (`dl-cli`). Run this command to confirm that the plug-in is installed before you manage direct links.

```sh
ibmcloud plugin show dl-cli
```
{: pre}

## `ibmcloud dl asprepends`
{: #list-all-asprepends}

Alias: `asps`

List the AS path prepends that are configured on a direct link gateway. Run this command to review the prepends that influence route priority and to get the ETag value that you need to replace them.

```sh
ibmcloud dl asprepends GATEWAY_ID
```
{: pre}

### Command options
{: #command-options-list-all-asprepends}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`. Required.


### Examples
{: #example-list-all-asprepends}

- `ibmcloud dl asprepends 5cc19d0a-792c-4595-adfc-f90fc650de01`
- `ibmcloud dl asps 22f799e8-b4ab-44ca-856b-897be9b0e53d`

## `ibmcloud dl asprepends-replace`
{: #replace-all-asprepends}

Alias: `aspsr`

Replace all AS path prepends on a direct link gateway with the prepends in a JSON file. Use this command to change how the gateway advertises routes, which influences route priority for the connection.

```sh
ibmcloud dl asprepends-replace GATEWAY_ID --file JSON_FILE --etag ETAG
```
{: pre}

### Command options
{: #command-options-replace-all-asprepends}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`. Required.

`--file JSON_FILE`
:   JSON file for input data. This file contains the AS prepends to be applied to the gateway.

`--etag ETAG`
:   Etag value for the currently defined AS prepends. This value is returned on `ibmcloud dl asprepends` and the response of the command after you apply the update.

### Examples
{: #example-replace-all-asprepends}

- `ibmcloud dl asprepends-replace 5cc19d0a-792c-4595-adfc-f90fc650de01 --file update.json --etag 'W/\"20-3e8f21374fef9e548af910e4ad4322abe25bfb41\"'`
- `ibmcloud dl aspsr 22f799e8-b4ab-44ca-856b-897be9b0e53d --file update.json --etag 'W/\"20-3e8f21374fef9e5477770e4ad4322abe25bfb41\"'`

## `ibmcloud dl cak`
{: #cak}

Display the details of one MACsec connectivity association key (CAK) on a Dedicated gateway, including its name, key CRN, and session type. Use this command to check how a CAK is configured.

```sh
ibmcloud dl cak GATEWAY_ID CAK_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-cak-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`CAK_ID`
:   Specify the ID of the CAK that you want to list.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-cak}

- `ibmcloud dl cak beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6`

## `ibmcloud dl caks`
{: #caks}

List all MACsec connectivity association keys (CAKs) on a Dedicated gateway. Run this command to find the CAK ID that the other CAK commands require.

```sh
ibmcloud dl caks GATEWAY_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-caks-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-caks}

- `ibmcloud dl caks beec5de0-a1c0-4730-8888-2ce4a3020ec8`

## `ibmcloud dl cak-create`
{: #cak-create}

Alias: `cakc`

Create a MACsec connectivity association key (CAK) on a Dedicated gateway by referencing a key that you store in your key management service. Specify whether the CAK is for the `primary` or the `fallback` session.

```sh
ibmcloud dl cak-create GATEWAY_ID --name NAME --crn CRN --session primary|fallback [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-cak-create}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--name NAME`
:   Specify the name of the CAK.

`--crn CRN`
:   Specify the Cloud Resource Name (CRN) of the key that provides the CAK value. Store the key in {{site.data.keyword.secrets-manager_full}}. Existing keys in Hyper Protect Crypto Services (HPCS) remain supported until 28 March 2027. For more information, see [HPCS end of service for Direct Link keys](/docs/dl?topic=dl-hpcs-eom-eos).

`--session`
:   Specify the session type of the CAK (`primary` or `fallback`).

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-cak-create}

- `ibmcloud dl cakc dc206f57-5693-442f-8888-6d43b6c82d73 --name 1000 --crn $crn --session primary`

In this example, `$crn` is a shell variable that holds the CRN of your key.

## `ibmcloud dl cak-delete`
{: #cak-delete}

Alias: `cakd`

Delete a MACsec connectivity association key (CAK) from a Dedicated gateway. Use this command to remove a CAK that you no longer need, for example after you rotate keys.

```sh
ibmcloud dl cak-delete GATEWAY_ID CAK_ID [--force]
```
{: pre}

### Command options
{: #command-options-cak-delete}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`CAK_ID`
:   Specify the ID of the CAK that you want to delete.

`--force, -f`
:   Force the operation without confirmation.

### Examples
{: #example-cak-delete}

- `ibmcloud dl cakd beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6`

## `ibmcloud dl cak-update`
{: #cak-update}

Alias: `caku`

Update the name and key CRN of a MACsec connectivity association key (CAK) on a Dedicated gateway. Use this command to point a CAK at a different key when you rotate keys. You must update the name and CRN values together.

```sh
ibmcloud dl cak-update GATEWAY_ID CAK_ID --name NAME --crn CRN [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-cak-update}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`CAK_ID`
:   Specify the ID of the CAK that you want to update.

`--name NAME`
:   Specify the name of the CAK.

`--crn CRN`
:   Specify the Cloud Resource Name (CRN) of the key that provides the CAK value. Store the key in {{site.data.keyword.secrets-manager_full}}. Existing keys in Hyper Protect Crypto Services (HPCS) remain supported until 28 March 2027. For more information, see [HPCS end of service for Direct Link keys](/docs/dl?topic=dl-hpcs-eom-eos).

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-cak-update}

- `ibmcloud dl caku beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6 --name 2000 --crn $crn2`

In this example, `$crn2` is a shell variable that holds the CRN of the new key.

## `ibmcloud dl completion-notice`
{: #completion-notice-download}

Alias: `cn`

Download the completion notice for a Dedicated gateway to the current working directory or to an output directory that you specify. The completion notice is the carrier document that confirms that the cross connect is complete.

```sh
ibmcloud dl completion-notice GATEWAY_ID [--file OUTPUT_DIRECTORY_PATH][--help|-h]
```
{: pre}

### Command options
{: #command-options-completion-notice-download}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`. Required.

`--file OUTPUT_DIRECTORY_PATH`
:   Specify the output directory path where you want to download the completion notice. For example, specify to download the completion notice in the `/tmp` directory.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-completion-notice-download}

- `ibmcloud dl completion-notice 0e28b9bc-06df-44f1-b5d7-08085b9fc935`
- `ibmcloud dl cn 0e28b9bc-06df-44f1-b5d7-08085b9fc935 --file /tmp`

## `ibmcloud dl completion-notice-update`
{: #completion-notice-upload}

Alias: `cnu`

Upload the completion notice from your carrier for a Dedicated gateway, from the current working directory or from a directory that you specify. The file must be a PDF named `completion_notice.pdf`. IBM Cloud reviews the notice before it completes the connection.

```sh
ibmcloud dl completion-notice-update GATEWAY_ID [-i INPUT_DIRECTORY_PATH]
```
{: pre}

### Command options
{: #command-options-completion-notice-upload}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`. Required.

`-i INPUT_DIRECTORY_PATH`
:   Specify the directory in which you want to upload the completion notice.

### Examples
{: #example-completion-notice-upload}

- `ibmcloud dl completion-notice-update 5cc19d0a-792c-4595-adfc-f90fc650de01`
- `ibmcloud dl cnu 22f799e8-b4ab-44ca-856b-897be9b0e53d -i /tmp/`

## `ibmcloud dl connect-gateway-create`
{: #create-connect-gateway}

Alias: `conn-gwc`

Create a Connect gateway that links your network to {{site.data.keyword.cloud_notm}} through a service provider port. Specify the options on the command line, or use a JSON file to also set MD5 authentication or AS prepends.

The `BGP_BASE_CIDR` option is deprecated. Remove this option as it is ignored. See `BGP_CER_CIDR` and `BGP_IBM_CIDR` to create a gateway by using either automatic or explicit IP assignment.
{: deprecated}

```sh
ibmcloud dl connect-gateway-create {--file JSON_FILE | GATEWAY_NAME --billing BILLING --bgp-asn BGP_ASN --port-id PORT_ID --routing ROUTING --speed-mbps SPEED_MBPS [--bfd-interval interval] [--bfd-multiplier multiplier] [--bgp-base-cidr BGP_BASE_CIDR] [--bgp-cer-cidr BGP_CER_CIDR] [--bgp-ibm-cidr BGP_IBM_CIDR] [--connection CONNECTION_TYPE] [--default-export-route-filter VALUE] [--default-import-route-filter VALUE] [--resource-group-id RESOURCE_GROUP_ID]} [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-connect-gateway-create}

`--file JSON_FILE`
:   JSON file for input data. Input method for AS Prepend and Route Filter values. Required or specify `GATEWAY_NAME`.

`GATEWAY_NAME`
:   Specify a name for the new gateway. Required or specify `--file JSON_FILE`.

`--billing BILLING`
:   Billing of resources (`metered` | `non-metered`). Select `metered` to charge per GB and `non-metered` for a flat rate. Required.

`--bgp-asn BGP_ASN`
:   Specify either the default value of `64999`, or select an ASN from allowed ranges. Required.

:   The router supports public and private ASNs, including both 2-byte and 4-byte values (`1` to `4,294,967,294`), except for the following excluded ASNs: `0`, `13884`, `36351`, `64512`, `64513`, `65100`, `65201`–`65234`, `65402`–`65433`, `65500`, `65516`, `65519`, `65521`, `65531`, and `4201065000`–`4201065999`.

`--port-id PORT_ID`
:   Specify the ID of the port for the gateway. To list port IDs, run `ibmcloud dl ports`. Required.

`--routing ROUTING`
:   Gateway routing of resources (global | local). Select global to connect resources across regions. Required.

`--speed-mbps SPEED_MBPS`
:   Specify the speed of the gateway in Mbps. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`. Required.

`--bfd-interval VALUE`
:   Configures the minimum interval (in milliseconds) between the transmitted and received BFD packets. Range [300 - 255000]

`--bfd-multiplier VALUE`
:   The number of BFD packets not received by a neighbor that causes the originating interface to be declared down. Range [1 - 255]

`--bgp-base-cidr BGP_BASE_CIDR`
:   Deprecated. The command ignores this option. Use `--bgp-cer-cidr` and `--bgp-ibm-cidr` instead.

`--bgp-cer-cidr BGP_CER_CIDR`
:   Specify the BGP customer edge router CIDR.

`--bgp-ibm-cidr BGP_IBM_CIDR`
:   Specify the BGP IBM CIDR.

`--connection CONNECTION_TYPE`
:   Type of network connection that you want to bind to your direct link. One of: `direct`, `transit`.

`--default-export-route-filter VALUE`
:   Default export route filter. One of `permit`, `deny`.

`--default-import-route-filter VALUE`
:   Default import route filter. One of `permit`, `deny`.

`--resource-group-id RESOURCE_GROUP_ID`
:   Resource group ID for this resource. If unspecified, the account's default resource group is used.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

To enable [MD5 authentication for BGP peers](/docs/dl?topic=dl-dl-md5), or create [BGP AS prepends](/docs/dl?topic=dl-models-for-diversity-and-redundancy-in-direct-link&interface=ui#dl-bgp-path-selection), use the `--file` option to create the gateway as shown in the request body of the [create gateway method in the Direct Link API reference](/docs/apis/direct_link#create-gateway).
{: note}

### Examples
{: #example-create-connect-gateway}

- `ibmcloud dl connect-gateway-create dl-gw --billing metered --bgp-asn 64999 --bgp-base-cidr 169.254.0.51/30 --port-id 2f41cf65-e72a-4522-9526-e156e4ca02b5 --routing local --speed-mbps 1000 --bgp-cer-cidr 169.254.0.53/30 --bgp-ibm-cidr 169.254.0.52/30 --connection direct`
- `ibmcloud dl connect-gateway-create dl-gw --billing metered --bgp-asn 64999 --bgp-base-cidr 169.254.0.51/30 --port-id 2f41cf65-e72a-4522-9526-e156e4ca02b5 --routing local --speed-mbps 1000 --bgp-cer-cidr 169.254.0.53/30 --bgp-ibm-cidr 169.254.0.52/30 --output json`
- `ibmcloud dl connect-gateway-create --file ~/gateway.json`

## `ibmcloud dl dedicated-gateway-create`
{: #create-dedicated-gateway}

Alias: `ded-gwc`

Create a Dedicated gateway for a physical connection between your network and an {{site.data.keyword.cloud_notm}} data center. Specify the options on the command line, or use a JSON file to also set MACsec, MD5 authentication, or AS prepends.

The `BGP_BASE_CIDR` option is deprecated. Remove this option as it is ignored. See `BGP_CER_CIDR` and `BGP_IBM_CIDR` to create a gateway by using either automatic or explicit IP assignment.
{: deprecated}

```sh
ibmcloud dl dedicated-gateway-create {--file JSON_FILE | GATEWAY_NAME --billing BILLING --bgp-asn BGP_ASN --carrier-name CARRIER_NAME --ccr XCR --customer-name CUSTOMER_NAME --location-name LOCATION_NAME --routing ROUTING --speed-mbps SPEED_MBPS [--bfd-interval interval] [--bfd-multiplier multiplier] [--bgp-base-cidr BGP_BASE_CIDR] [--bgp-cer-cidr BGP_CER_CIDR] [--bgp-ibm-cidr BGP_IBM_CIDR] [--vlan VLAN] [--connection CONNECTION_TYPE] [--default-export-route-filter VALUE] [--default-import-route-filter VALUE] [--resource-group-id RESOURCE_GROUP_ID]} [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-dedicated-gateway-create}

`GATEWAY_NAME`
:   Specify a name for the new gateway.

`--file VALUE`
:   JSON file for input data. Input method for AS Prepend and Route Filter values.

`--bfd-interval VALUE`
:   Configures the minimum interval (in milliseconds) between the transmitted and received BFD packets. Range [300 - 255000]

`--bfd-multiplier VALUE`
:   The number of BFD packets not received by a neighbor that causes the originating interface to be declared down. Range [1 - 255]

`--bgp-asn VALUE`
:   Specify either the default value of `64999`, or select an ASN from allowed ranges.

:   The router supports public and private ASNs, including both 2-byte and 4-byte values (`1` to `4,294,967,294`), except for the following excluded ASNs: `0`, `13884`, `36351`, `64512`, `64513`, `65100`, `65201`–`65234`, `65402`–`65433`, `65500`, `65516`, `65519`, `65521`, `65531`, and `4201065000`–`4201065999`.

`--bgp-base-cidr BGP_BASE_CIDR`
:   Deprecated. The command ignores this option. Use `--bgp-cer-cidr` and `--bgp-ibm-cidr` instead.

`--bgp-cer-cidr BGP_CER_CIDR`
:   Specify the BGP customer edge router CIDR.

`--bgp-ibm-cidr BGP_IBM_CIDR`
:   Specify the BGP IBM CIDR.

`--billing VALUE`
:   Billing of resources (`metered` | `non-metered`). Select `metered` to charge per GB and `non-metered` for a flat rate.

`--carrier-name VALUE`
:   Specify the name of the carrier that provides the connection to {{site.data.keyword.cloud_notm}}.

`--connection VALUE`
:   Type of network connection that you want to bind to your direct link. One of: `direct`, `transit`.

`--ccr XCR`
:   Specify the name of the IBM cross-connect router (XCR) for the Direct Link connection.

`--customer-name VALUE`
:   Specify the name of the customer that owns the gateway.

`--default-export-route-filter VALUE`
:   Default export route filter. One of `permit`, `deny`.

`--default-import-route-filter VALUE`
:   Default import route filter. One of `permit`, `deny`.

`--location-name LOCATION`
:   Specify the location name; for example, `dal10`.

`--resource-group-id VALUE`
:   Resource group ID for this resource. If unspecified, the account's default resource group is used.

`--routing VALUE`
:   Gateway routing of resources (`global` | `local`). Select `global` to connect resources across regions.

`--speed-mbps SPEED_MBPS`
:   Specify the speed of the gateway in Mbps. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`.

`--vlan VLAN`
:   Specify the VLAN number. Range [`2`-`3967`]. Use `null` to reset.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

To create a MACsec-enabled gateway, enable [MD5 authentication for BGP peers](/docs/dl?topic=dl-dl-md5), or create [BGP AS prepends](/docs/dl?topic=dl-models-for-diversity-and-redundancy-in-direct-link&interface=ui#dl-bgp-path-selection), use the `--file` option to create the gateway as shown in the request body of the [create gateway method in the Direct Link API reference](/docs/apis/direct_link#create-gateway).
{: note}

### Examples
{: #example-create-dedicated-gateway}

- `ibmcloud dl dedicated-gateway-create dl-gw --billing metered --bgp-asn 64999 --bgp-base-cidr 169.254.0.51/30 --carrier-name carrier --ccr LAB-xcr01.dal09 --customer-name customer --location-name dal09 --routing local --speed-mbps 1000 --bgp-ibm-cidr 169.254.0.52/30 --bgp-cer-cidr 169.254.0.53/30 --vlan 10 --connection direct`
- `ibmcloud dl dedicated-gateway-create dl-gw --billing metered --bgp-asn 64999 --bgp-base-cidr 169.254.0.51/30 --carrier-name carrier --ccr LAB-xcr01.dal09 --customer-name customer --location-name dal09 --routing local --speed-mbps 1000 --bgp-ibm-cidr 169.254.0.52/30 --bgp-cer-cidr 169.254.0.53/30 --output json`
- `ibmcloud dl dedicated-gateway-create --file ~/gateway.json`

## `ibmcloud dl export-route-filter`
{: #export-route-filter}

Alias: `erf`

Display the details of one export route filter on a gateway, including its action, prefix, and GE and LE matching lengths. Export route filters control which routes the direct link advertises to your on-premises network.

```sh
ibmcloud dl export-route-filter GATEWAY_ID FILTER_ID [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-export-route-filter-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`FILTER_ID`
:   Specify the ID of the export route filter that you want to list.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-exportroutefilter}

- `ibmcloud dl erf beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6`

## `ibmcloud dl export-route-filters`
{: #export-route-filters}

Alias: `erfs`

List all export route filters on a gateway in the order that the direct link evaluates them. Run this command to review the filter order and to find the filter IDs that other commands require.

```sh
ibmcloud dl export-route-filters GATEWAY_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-export-route-filters-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-exportroutefilters}

- `ibmcloud dl erfs beec5de0-a1c0-4730-8888-2ce4a3020ec8`

## `ibmcloud dl export-route-filter-create`
{: #export-route-filter-create}

Alias: `erfc`

Create an export route filter that permits or denies the advertisement of routes that match a prefix to your on-premises network. Use `--before` to place the filter ahead of an existing filter, because the direct link evaluates filters in list order.

```sh
ibmcloud dl export-route-filter-create GATEWAY_ID --action ACTION --prefix PREFIX [--before BEFORE] [--ge GE] [--le LE] [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-export-route-filter-create}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--action ACTION`
:   Specify the action for the export route filter. One of `permit`, `deny`.

`--prefix PREFIX`
:   Specify an IPv4 subnet CIDR indicating both the address and mask length.

`--before BEFORE`
:   To prioritize this filter in the export route filter list, specify the ID of the route filter that comes before this filter.

`--ge GE`
:   Specify a minimum matching length (GE, greater than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--le LE`
:   Specify a maximum matching length (LE, less than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-exportroutefilter-create}

- `ibmcloud dl erfc dc206f57-5693-442f-8888-6d43b6c82d73 --action permit --prefix 10.10.0.0/24`
- `ibmcloud dl erfc dc206f57-5693-442f-8888-6d43b6c82d73 --action deny --prefix 10.10.0.0/24 --le 29`

## `ibmcloud dl export-route-filter-delete`
{: #export-route-filter-delete}

Alias: `erfd`

Delete an export route filter from a gateway. After you delete the filter, the next matching filter or the default export route filter handles the routes that it matched.

```sh
ibmcloud dl export-route-filter-delete GATEWAY_ID FILTER_ID [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-export-route-filter-delete}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`FILTER_ID`
:   Specify the ID of the export route filter that you want to delete.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-exportroutefilter-delete}

- `ibmcloud dl erfd beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6`

## `ibmcloud dl export-route-filter-replace`
{: #export-route-filter-replace}

Alias: `erfr`

Replace all export route filters on a gateway with the filters in a JSON file. Use this command to change the entire filter list in one operation. The ETag value identifies the version of the list that you replace.

```sh
ibmcloud dl export-route-filter-replace GATEWAY_ID --file JSON_FILE --etag ETAG [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-export-route-filter-replace}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--file JSON_FILE`
:   Specify the path to a JSON file that contains the complete list of export route filters. This list replaces the existing filters.

`--etag ETAG`
:   Specify the ETag value of the current export route filter list. To get the value, run `ibmcloud dl export-route-filters`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-exportroutefilter-replace}

- `ibmcloud dl erfr 58e4f46f-0dab-4025-9999-3df974db0618 --etag 'W/"182-9c1ba4f4ab697f4080f662c18e664d5763ae4b8dcb0542b4b473d661"' --file ~/export.json`

## `ibmcloud dl export-route-filter-update`
{: #export-route-filter-update}

Alias: `erfu`

Update the action, prefix, GE and LE matching lengths, or position of an export route filter. Specify only the options that you want to change.

```sh
ibmcloud dl export-route-filter-update GATEWAY_ID FILTER_ID [--action ACTION] [--before BEFORE] [--ge GE] [--le LE] [--prefix PREFIX] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-export-route-filter-update}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`FILTER_ID`
:   Specify the ID of the export route filter that you want to update.

`--action ACTION`
:   Specify the action of the export route filter. One of `permit`, `deny`.

`--prefix PREFIX`
:   Specify an IPv4 subnet CIDR indicating both the address and mask length.

`--before BEFORE`
:   To prioritize this filter in the export route filter list, specify the ID of the route filter that comes before this filter.

`--ge GE`
:   Specify a minimum matching length (GE, greater than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--le LE`
:   Specify a maximum matching length (LE, less than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-exportroutefilter-update}

- `ibmcloud dl erfu beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6 --action permit`
- `ibmcloud dl erfu beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6 --le 28`

## `ibmcloud dl gateway`
{: #get-help-specific-gateway}

Alias: `gw`

Display the details of a direct link gateway, including its name, type, speed, routing option, and operational status. Use this command to check the configuration and state of a single gateway.

```sh
ibmcloud dl gateway GATEWAY_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-gateway-view-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-get-gateway}

- `ibmcloud dl gateway a771366f-2c8c-49f6-a23b-9d49fad035a3`
- `ibmcloud dl gw a771366f-2c8c-49f6-a23b-9d49fad035a3 --output json`

## `ibmcloud dl gateway-change-approve`
{: #gateway-change-approve-cmd}

Alias: `gwca`

Approve a pending gateway change request, such as the creation of a gateway that a service provider ordered for you. Use the `--action` option to select the type of request to approve.

```sh
ibmcloud dl gateway-change-approve GATEWAY_ID {--file JSON_FILE | [--action Action] [--bfd-interval interval] [--bfd-multiplier multiplier] [--bgp-asn BGP_ASN] [--bgp-cer-cidr BGP_CER_CIDR] [--bgp-ibm-cidr BGP_IBM_CIDR] [--billing BILLING] [--connection CONNECTION_TYPE] [--resource-group-id RESOURCE_GROUP_ID] [--routing ROUTING] [--speed-mbps SPEED_MBPS] [--vlan VLAN]} [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-gateway-change-approval}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--file VALUE`
:   JSON file for input data. Input method for AS Prepend values.

`--action ACTION`
:   Action request. One of: `gateway-create`, `gateway-delete`, `gateway-attribute-update`.

`--bfd-interval VALUE`
:   Configures the minimum interval (in milliseconds) between the transmitted and received BFD packets. Range [300 - 255000]

`--bfd-multiplier VALUE`
:   The number of BFD packets not received by a neighbor that causes the originating interface to be declared down. Range [1 - 255]

`--bgp-asn BGP_ASN`
:   Specify either the default value of `64999`, or select an ASN from allowed ranges.

:   The router supports public and private ASNs, including both 2-byte and 4-byte values (`1` to `4,294,967,294`), except for the following excluded ASNs: `0`, `13884`, `36351`, `64512`, `64513`, `65100`, `65201`–`65234`, `65402`–`65433`, `65500`, `65516`, `65519`, `65521`, `65531`, and `4201065000`–`4201065999`.

`--bgp-cer-cidr VALUE`
:   BGP customer edge router CIDR

`--bgp-ibm-cidr VALUE`
:   BGP IBM CIDR

`--billing VALUE`
:   Billing (`metered` | `non-metered`). Select `metered` to charge per GB and `non-metered` for a flat rate. Set for gateway-create requests to select the gateway's metered billing option.

`--connection VALUE`
:   Type of network connection that you want to bind to your direct link. One of: `direct`, `transit`.

`--resource-group-id VALUE`
:   Resource group ID for this resource. Set for gateway-create requests to select the gateway's resource group.

`--routing ROUTING`
:   Gateway routing (`global` | `local`). Select `global` to connect resources across regions. Set for gateway-create requests to select the gateway's routing option.

`--speed-mbps SPEED_MBPS`
:   Specify the speed of the gateway in Mbps. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`.

`--vlan VALUE`
:   Gateway VLAN ID

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

To approve the provider-created gateways with [MD5 authentication for BGP peers](/docs/dl?topic=dl-dl-md5), or create [BGP AS prepends](/docs/dl?topic=dl-models-for-diversity-and-redundancy-in-direct-link&interface=ui#dl-bgp-path-selection), use the `--file` option to approve the gateway as shown in the request body of the [gateway change request method in the Direct Link API reference](/docs/apis/direct_link#create-gateway-action).
{: note}

### Examples
{: #example-gateway-change-approve-ex}

- `ibmcloud dl gateway-change-approve a771366f-2c8c-49f6-a23b-9d49fad035a3 --action gateway-create --routing global --billing metered`
- `ibmcloud dl gateway-change-approve a771366f-2c8c-49f6-a23b-9d49fad035a3 --action gateway-create --routing global --billing metered --connection direct --output json`

## `ibmcloud dl gateway-change-reject`
{: #gateway-change-reject}

Alias: `gwcr`

Reject a pending gateway change request, such as a provider-created gateway that you do not want to accept. Use the `--action` option to select the type of request to reject.

```sh
ibmcloud dl gateway-change-reject GATEWAY_ID [--action Action] [--bgp-asn BGP_ASN] [--bgp-cer-cidr BGP_CER_CIDR] [--bgp-ibm-cidr BGP_IBM_CIDR] [--speed-mbps SPEED_MBPS] [--vlan VLAN] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-gateway-change-approve-parms}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--action ACTION`
:   Action request. One of: `gateway-create`, `gateway-delete`, `gateway-attribute-update`.

`--bgp-asn VALUE`
:   Gateway BGP-ASN. Excluded ASNs: 4-byte `4201065000` – `4201065999`

`--bgp-cer-cidr VALUE`
:   BGP customer edge router CIDR

`--bgp-ibm-cidr VALUE`
:   BGP IBM CIDR

`--speed-mbps SPEED_MBPS`
:   Specify the speed of the gateway in Mbps. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`.

`--vlan VLAN`
:   Gateway VLAN ID

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-gateway-change-reject}

- `ibmcloud dl gateway-change-reject a771366f-2c8c-49f6-a23b-9d49fad035a3 --action gateway-create`
- `ibmcloud dl gateway-change-reject a771366f-2c8c-49f6-a23b-9d49fad035a3 --action gateway-create --output json`

## `ibmcloud dl gateway-create`
{: #create-gateway}

Alias: `gwc`

Create a gateway of type `dedicated` or `connect` with a single command.

This command is deprecated. See [connect-gateway-create](/docs/dl?topic=dl-dl-cli&interface=ui#create-connect-gateway) and [dedicated-gateway-create](/docs/dl?topic=dl-dl-cli&interface=ui#create-dedicated-gateway) for creating Connect and Dedicated gateways.
{: deprecated}

The `BGP_BASE_CIDR` option is deprecated. Remove this option as it is ignored. See `BGP_CER_CIDR` and `BGP_IBM_CIDR` to create a gateway by using either automatic or explicit IP assignment.
{: deprecated}

```sh
ibmcloud dl gateway-create GATEWAY_NAME --billing BILLING --bgp-asn BGP_ASN  --bgp-base-cidr BGP_BASE_CIDR --routing ROUTING --speed-mbps SPEED_MBPS --type TYPE [--bgp-cer-cidr BGP_CER_CIDR] [--bgp-ibm-cidr BGP_IBM_CIDR] [--carrier-name CARRIER_NAME] [--cross-connect-router CROSS_CONNECT_ROUTER] [--customer-name CUSTOMER_NAME] [--location-name LOCATION_NAME] [--port-id PORT_ID] [--resource-group-id RESOURCE_GROUP_ID] [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-gateway-create}

`GATEWAY_NAME`
:   Specify a name for the new gateway.

`--billing VALUE`
:   Billing of resources (metered | nonmetered). Select metered to charge per gigabyte and nonmetered for flat rate.

`--bgp-asn BGP_ASN`
:   Specify either the default value of `64999`, or select an ASN from allowed ranges. Required.

:   The router supports public and private ASNs, including both 2-byte and 4-byte values (`1` to `4,294,967,294`), except for the following excluded ASNs: `0`, `13884`, `36351`, `64512`, `64513`, `65100`, `65201`–`65234`, `65402`–`65433`, `65500`, `65516`, `65519`, `65521`, `65531`, and `4201065000`–`4201065999`.

`--bgp-base-cidr BGP_BASE_CIDR`
:   Deprecated. The command ignores this option. Use `--bgp-cer-cidr` and `--bgp-ibm-cidr` instead.

`--bgp-cer-cidr BGP_CER_CIDR`
:   Specify the BGP customer edge router CIDR.

`--bgp-ibm-cidr BGP_IBM_CIDR`
:   Specify the BGP IBM CIDR.

`--carrier-name VALUE`
:   Specify the name of the carrier that provides the connection to {{site.data.keyword.cloud_notm}}.

`--cross-connect-router XCR`
:   Specify the name of the IBM cross-connect router (XCR) for the Direct Link connection.

`--customer-name VALUE`
:   Specify the name of the customer that owns the gateway.

`--location-name LOCATION`
:   Specify the location name; for example, `dal10`.

`--port-id`
:   Specify the ID of the port for the gateway. Required when the type is `connect`. To list port IDs, run `ibmcloud dl ports`.

`--resource-group-id VALUE`
:   Resource group ID for this resource. If unspecified, the account's default resource group is used.

`--routing VALUE`
:   Gateway routing of resources (`global | local`). Select global to connect resources across regions.

`--speed-mbps SPEED_MBPS`
:   Specify the speed of the gateway in Mbps. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`.

`--type TYPE`
:   Specify the Direct Link offering type. One of: `dedicated`, `connect`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-create-gateway}

- `ibmcloud dl gateway-create dl-gw --bgp-asn 64999 --cross-connect-router LAB-xcr01.dal09 --routing local --billing metered --location-name dal09 --speed-mbps 1000 --type dedicated --bgp-base-cidr 169.254.0.51/30 --bgp-ibm-cidr 169.254.0.52/30 --bgp-cer-cidr 169.254.0.53/30`
- `ibmcloud dl gateway-create dl-gw --bgp-asn 64999 --cross-connect-router LAB-xcr01.dal09 --routing local --billing metered --location-name dal09 --speed-mbps 1000 --type dedicated --bgp-base-cidr 169.254.0.51/30 --bgp-ibm-cidr 169.254.0.52/30 --bgp-cer-cidr 169.254.0.53/30 --output json`

## `ibmcloud dl gateway-delete`
{: #delete-gateway}

Alias: `gwd`

Delete a direct link gateway and its attached virtual connections so that resources are cleaned up and billing stops. You cannot delete a gateway while it is in the `In review` state or in some `In progress` states.

```sh
ibmcloud dl gateway-delete GATEWAY_ID [--help|-h] [--force|-f]
```
{: pre}

### Command options
{: #command-options-gateway-delete}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--force|-f`
:   Force the delete operation without confirmation.

### Examples
{: #example-delete-gateway1}

- `ibmcloud dl gateway-delete e281b18b-0dba-49ee-9c64-aea588b7f1fd`
- `ibmcloud dl gateway-delete 8ba9e7b0-dded-400e-ad7e-6481dad0b157 -f`

## `ibmcloud dl gateway-statistics`
{: #gateway-statistics}

Alias: `gw-stats`

Fetch MACsec and BFD statistics for a gateway. Use `--type` to select which statistics to return. Run this command to troubleshoot MACsec or BFD sessions.

```sh
ibmcloud dl gateway-statistics GATEWAY_ID --type STATISTIC_TYPE [--help|-h]
```
{: pre}

### Command options
{: #command-options-gateway-stats}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--type VALUE`
:   Type of the statistics to retrieve. One of: `macsec_mka_session`, `macsec_policy`, `macsec_mka_statistics`, `bfd_session`.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-gateway1-stats}

- `ibmcloud dl gateway-statistics e281b18b-0dba-49ee-9c64-aea588b7f1fd --type macsec_mka_session`

## `ibmcloud dl gateway-status`
{: #gateway-status}

Retrieve the BGP, BFD, or link status of a gateway. Use `--type` to select which status to return. Run this command to troubleshoot a connection that does not come up.

```sh
ibmcloud dl gateway-status GATEWAY_ID --type STATUS_TYPE [--output FORMAT] [--help|-h]
```
{: pre}

### Command options
{: #command-options-gateway-statistics}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--type VALUE`
:   Specify the status to retrieve. One of `bgp`|`bfd`|`link`.

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-gateway1-statistics}

- `ibmcloud dl gateway-status e281b18b-0dba-49ee-9c64-aea588b7f1fd --type bgp`

## `ibmcloud dl gateway-update`
{: #update-gateway}

Update the attributes of a gateway, such as its name, speed, VLAN, routing option, BGP ASN, or default route filters. Use a JSON file to also update MD5 authentication.

```sh
ibmcloud dl gateway-update GATEWAY_ID {--file JSON_FILE | [--bfd-interval interval] [--bfd-multiplier multiplier] [--bgp-asn BGP_ASN] [--bgp-cer-cidr BGP_CER_CIDR] [--bgp-ibm-cidr BGP_IBM_CIDR] [--billing BILLING] [--connection CONNECTION_TYPE]  [--default-export-route-filter DEFAULT_ACTION] [--default-import-route-filter DEFAULT_ACTION] [--loa-reject-reason LOA_REJECT_REASON] [--name NAME] [--operational-status OPERATIONAL_STATUS] [--routing ROUTING] [--speed-mbps SPEED_MBPS]} [--vlan VLAN] [--clear-vlan] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-specific-gateway}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--file VALUE`
:   JSON file for input data.

`--bfd-interval VALUE`
:   Configures the minimum interval (in milliseconds) between the transmitted and received BFD packets. Range [300 - 255000]

`--bfd-multiplier VALUE`
:   The number of BFD packets not received by a neighbor that causes the originating interface to be declared down. Range [1 - 255]

`--bgp-asn BGP_ASN`
:   Specify either the default value of `64999`, or select an ASN from allowed ranges.

:   The router supports public and private ASNs, including both 2-byte and 4-byte values (`1` to `4,294,967,294`), except for the following excluded ASNs: `0`, `13884`, `36351`, `64512`, `64513`, `65100`, `65201`–`65234`, `65402`–`65433`, `65500`, `65516`, `65519`, `65521`, `65531`, and `4201065000`–`4201065999`.

`--bgp-cer-cidr VALUE`
:   BGP customer edge router CIDR.

`--bgp-ibm-cidr VALUE`
:   BGP IBM CIDR.

`--billing VALUE`
:   Billing of resources (`metered` | `non-metered`). Select `metered` to charge per GB and `non-metered` for a flat rate.

`--connection VALUE`
:   Type of network connection that you want to bind to your direct link. One of: `direct`, `transit`.

`--default-export-route-filter VALUE`
:   Default export route filter. One of `permit`, `deny`.

`--default-import-route-filter VALUE`
:   Default import route filter. One of `permit`, `deny`.

`--loa-reject-reason LOA_REJECT_REASON`
:   Specify the reason for the Letter of Authorization (LOA) rejection.

`--name NAME`
:   Name of the gateway.

`--operational-status OPERATIONAL_STATUS`
:   Specify the gateway's operational status. Values are `loa_accepted` or `loa_rejected`.

`--routing VALUE`
:   Gateway routing of resources (`global` | `local`). Select `global` to connect resources across regions.

`--speed-mbps SPEED_MBPS`
:   Specify the speed of the gateway in Mbps. To list valid speeds for an offering type, run `ibmcloud dl offering-speeds`.

`--vlan VALUE`
:   Specify the VLAN number. Range [`2`-`3967`]. Use `null` to reset. The gateway must have a `type` of `dedicated`. Optional.

`--clear-vlan`
:   Clear the mapped VLAN from the Dedicated gateway.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

To clear/update the [MD5 authentication for BGP peers](/docs/dl?topic=dl-dl-md5), use the `--file` option to update the gateway as shown in the request body of the [update gateway method in the Direct Link API reference](/docs/apis/direct_link#update-gateway).
{: note}

### Examples
{: #example-update-gateway1}

- `ibmcloud dl gateway-update 8ba9e7b0-dded-400e-ad7e-6481dad0b157 --speed-mbps 5000 --vlan 99 --name dl-gw-updated`
- `ibmcloud dl gateway-update 8ba9e7b0-dded-400e-ad7e-6481dad0b157 --speed-mbps 5000 --vlan null --name dl-gw-updated --output json`
- `ibmcloud dl gateway-update 8ba9e7b0-dded-400e-ad7e-6481dad0b157 --connection transit --output json`
- `ibmcloud dl gateway-update 8ba9e7b0-dded-400e-ad7e-6481dad0b157 --file ~/gateway-update.json`

## `ibmcloud dl gateways`
{: #list-all-gateways}

Alias: `gws`

List all direct link gateways in your account. Run this command to find the gateway ID that most other `ibmcloud dl` commands require.

```sh
ibmcloud dl gateways [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-help-list-gateways}

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-list-gateways}

- `ibmcloud dl gateways`
- `ibmcloud dl gws --output json`

## `ibmcloud dl import-route-filter`
{: #import-route-filter}

Alias: `irf`

Display the details of one import route filter on a gateway, including its action, prefix, and GE and LE matching lengths. Import route filters control which routes the direct link learns from your on-premises network.

```sh
ibmcloud dl import-route-filter GATEWAY_ID FILTER_ID [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-import-route-filter-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`FILTER_ID`
:   Specify the ID of the import route filter that you want to list.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-importroutefilter}

- `ibmcloud dl irf beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6`

## `ibmcloud dl import-route-filters`
{: #import-route-filters}

Alias: `irfs`

List all import route filters on a gateway in the order that the direct link evaluates them. Run this command to review the filter order and to find the filter IDs that other commands require.

```sh
ibmcloud dl import-route-filters GATEWAY_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-import-route-filters-details}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-importroutefilters}

- `ibmcloud dl irfs beec5de0-a1c0-4730-8888-2ce4a3020ec8`

## `ibmcloud dl import-route-filter-create`
{: #import-route-filter-create}

Alias: `irfc`

Create an import route filter that permits or denies the routes that match a prefix from your on-premises network. Use `--before` to place the filter ahead of an existing filter, because the direct link evaluates filters in list order.

```sh
ibmcloud dl import-route-filter-create GATEWAY_ID --action ACTION --prefix PREFIX [--before BEFORE] [--ge GE] [--le LE] [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-import-route-filter-create}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--action ACTION`
:   Specify the action of the import route filter. One of `permit`, `deny`.

`--prefix PREFIX`
:   Specify an IPv4 subnet CIDR indicating both the address and mask length.

`--before BEFORE`
:   To prioritize this filter in the import route filter list, specify the ID of the route filter that comes before this filter.

`--ge GE`
:   Specify a minimum matching length (GE, greater than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--le LE`
:   Specify a maximum matching length (LE, less than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-importroutefilter-create}

- `ibmcloud dl irfc dc206f57-5693-442f-8888-6d43b6c82d73 --action permit --prefix 10.10.0.0/24`
- `ibmcloud dl irfc dc206f57-5693-442f-8888-6d43b6c82d73 --action deny --prefix 10.10.0.0/24 --le 29`

## `ibmcloud dl import-route-filter-delete`
{: #import-route-filter-delete}

Alias: `irfd`

Delete an import route filter from a gateway. After you delete the filter, the next matching filter or the default import route filter handles the routes that it matched.

```sh
ibmcloud dl import-route-filter-delete GATEWAY_ID FILTER_ID [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-import-route-filter-delete}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`FILTER_ID`
:   Specify the ID of the import route filter that you want to delete.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-importroutefilter-delete}

- `ibmcloud dl irfd beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6`

## `ibmcloud dl import-route-filter-replace`
{: #import-route-filter-replace}

Alias: `irfr`

Replace all import route filters on a gateway with the filters in a JSON file. Use this command to change the entire filter list in one operation. The ETag value identifies the version of the list that you replace.

```sh
ibmcloud dl import-route-filter-replace GATEWAY_ID --file JSON_FILE --etag ETAG [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-import-route-filter-replace}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--file JSON_FILE`
:   Specify the path to a JSON file that contains the complete list of import route filters. This list replaces the existing filters.

`--etag ETAG`
:   Specify the ETag value of the current import route filter list. To get the value, run `ibmcloud dl import-route-filters`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-importroutefilter-replace}

- `ibmcloud dl irfr 58e4f46f-0dab-4025-9999-3df974db0618 --etag 'W/"182-9c1ba4f4ab697f4080f662c18e664d5763ae4b8dcb0542b4b473d661"' --file ~/import.json`

## `ibmcloud dl import-route-filter-update`
{: #import-route-filter-update}

Alias: `irfu`

Update the action, prefix, GE and LE matching lengths, or position of an import route filter. Specify only the options that you want to change.

```sh
ibmcloud dl import-route-filter-update GATEWAY_ID FILTER_ID [--action ACTION] [--before BEFORE] [--ge GE] [--le LE] [--prefix PREFIX] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-import-route-filter-update}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`FILTER_ID`
:   Specify the ID of the import route filter that you want to update.

`--action ACTION`
:   Specify the action of the import route filter. One of `permit`, `deny`.

`--prefix PREFIX`
:   Specify an IPv4 subnet CIDR indicating both the address and mask length.

`--before BEFORE`
:   To prioritize this filter in the import route filter list, specify the ID of the route filter that comes before this filter.

`--ge GE`
:   Specify a minimum matching length (GE, greater than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--le LE`
:   Specify a maximum matching length (LE, less than or equal to). For more information, see [About route filtering](/docs/dl?topic=dl-filter-routes&interface=ui).

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-importroutefilter-update}

- `ibmcloud dl irfu beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6 --action permit`
- `ibmcloud dl irfu beec5de0-a1c0-4730-8888-2ce4a3020ec8 c3df351b-ff64-4444-ba64-92cb7622dfd6 --le 28`

## `ibmcloud dl loa`
{: #loa-download}

Download the Letter of Authorization (LOA) for a Dedicated gateway to the current working directory or to a directory that you specify. Give the LOA to your carrier to complete the cross connect.

```sh
ibmcloud dl loa GATEWAY_ID [--file OUTPUT_DIRECTORY_PATH] [--help|-h]
```
{: pre}

### Command options
{: #command-options-loa-download}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--file OUTPUT_DIRECTORY_PATH`
:   Specify the output directory path. For example, specify to download the LOA in the `/tmp` directory.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-loa-download}

- `ibmcloud dl loa 5cc19d0a-792c-4595-adfc-f90fc650de01`
- `ibmcloud dl loa 5cc19d0a-792c-4595-adfc-f90fc650de01 --file /tmp`

## `ibmcloud dl location`
{: #location-retrieve}

Alias: `loc`

Retrieve information about one Direct Link location for an offering type. Use this command to check an offering in a location before you order.

```sh
ibmcloud dl location NAME OFFERING_TYPE [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-location}

`location NAME`
:   Specify the name of the location.

`OFFERING_TYPE`
:   Specify the Direct Link offering type. Currently only `dedicated` is supported.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-update-location}

- `ibmcloud dl location "Washington 2" dedicated`
- `ibmcloud dl loc "Washington 2" dedicated --output json`

## `ibmcloud dl locations`
{: #list-locations-offering-type-json}

Alias: `locs`

List the locations where a Direct Link offering type is available. Run this command to find the location name that gateway creation requires.

```sh
ibmcloud dl locations OFFERING_TYPE [--output FORMAT] [--help|-h]
```
{: pre}

### Command options
{: #command-options-locations-offering_type}

`OFFERING_TYPE`
:   Specify the Direct Link offering type. Values are `dedicated` or `connect`.

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-locations-offering-type}

- `ibmcloud dl locations dedicated`
- `ibmcloud dl locs dedicated --output json`

## `ibmcloud dl macsec`
{: #macsec}

Alias: `mac`

Display the MACsec configuration of a Dedicated gateway, including whether MACsec is active, the security policy, the SAK rekey settings, and the window size.

```sh
ibmcloud dl macsec GATEWAY_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-masec}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-macsec}

- `ibmcloud dl mac beec5de0-a1c0-4730-8888-2ce4a3020ec8`

## `ibmcloud dl macsec-set`
{: #macsec-set}

Alias: `macst`

Set the MACsec configuration on a Dedicated gateway from a JSON file. If the gateway already has a MACsec configuration, the command replaces it and requires the ETag value of the existing configuration.

```sh
ibmcloud dl macsec-set GATEWAY_ID --file JSON_FILE [--etag ETAG] [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-macsec-set}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--file JSON_FILE`
:   Specify the path to a JSON file that contains the MACsec configuration.

`--etag ETAG`
:   Specify the ETag value of the existing MACsec configuration. The ETag is required when you replace an existing MACsec configuration. To get the value, run `ibmcloud dl macsec`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-macsec-set}

- `ibmcloud dl macsec-set 58e4f46f-0dab-4025-9999-3df974db0618 --etag 'W/"182-9c1ba4f4ab697f4080f662c18e664d5763ae4b8dcb0542b4b473d661"' --file ~/macsec.json`

## `ibmcloud dl macsec-unset`
{: #macsec-unset}

Alias: `macun`

Remove the MACsec configuration from a Dedicated gateway. The command asks for confirmation unless you specify `--force`.

```sh
ibmcloud dl macsec-unset GATEWAY_ID [--force] [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-macsec-unset}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--force`
:   Force removal without confirmation dialog.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-macsec-unset}

- `ibmcloud dl macsec-unset beec5de0-a1c0-4730-8888-2ce4a3020ec8`

## `ibmcloud dl macsec-update`
{: #macsec-update}

Alias: `macu`

Update individual MACsec settings on a Dedicated gateway, such as whether MACsec is active, the security policy, the SAK rekey mode and interval, and the window size. Specify only the settings that you want to change.

```sh
ibmcloud dl macsec-update GATEWAY_ID [--active true|false] [--sakrekey-mode MODE] [--sakrekey-interval INTERVAL] [--security-policy POLICY] [--window-size SIZE] [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-macsec-update}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--active ACTIVE`
:   Specify whether MACsec is active. [`true`|`false`]

`--sakrekey-mode MODE`
:   Specify SAK rekey mode to be used. [`timer`|`packet_number_rollover`]

`--sakrekey-interval INTERVAL`
:   When SAK rekey mode is timer, interval value is used.

`--security-policy POLICY`
:   Specify MACsec security policy. [`must_secure`|`should_secure`]

`--window-size SIZE`
:   Specify window size to be used.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-macsec-update}

- `ibmcloud dl macu beec5de0-a1c0-4730-8888-2ce4a3020ec8 --window-size 128`
- `ibmcloud dl macu beec5de0-a1c0-4730-8888-2ce4a3020ec8 --active false`

## `ibmcloud dl offering-speeds`
{: #offering-speeds-list}

Alias: `ospeeds`

List the speeds that are available for a Direct Link offering type. Run this command to find valid values for the `--speed-mbps` option when you create or update a gateway.

```sh
ibmcloud dl offering-speeds OFFERING_TYPE [--output FORMAT] [--help|-h]
```
{: pre}

### Command options
{: #command-options-offering-speeds-type}

`OFFERING_TYPE`
:   Specify the Direct Link offering type. Values are `dedicated` or `dedicated_hosting`.

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-offering-type}

- `ibmcloud dl offering-speeds dedicated`
- `ibmcloud dl ospeeds dedicated_hosting --output json`

## `ibmcloud dl port`
{: #port-retrieve}

Display the details of one port that is available for Connect gateways. Use this command to check a port before you create a Connect gateway on it.

```sh
ibmcloud dl port PORT_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-port}

`PORT_ID`
:   Specify the ID of the port.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-get-port}

- `ibmcloud dl port a771366f-2c8c-49f6-a23b-9d49fad035a3`
- `ibmcloud dl port a771366f-2c8c-49f6-a23b-9d49fad035a3 --output json`

## `ibmcloud dl ports`
{: #list-all-ports}

List the ports that are available for Connect gateways. Run this command to find the port ID that `connect-gateway-create` requires.

```sh
ibmcloud dl ports [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-ports}

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-list-ports}

- `ibmcloud dl ports`
- `ibmcloud dl ports --output json`

## `ibmcloud dl route-report`
{: #route-report-view}

Alias: `rr`

Display a route report for a gateway, which lists the routes that the direct link and its connections know. Use this command to verify the expected routes after the report is generated.

```sh
ibmcloud dl route-report GATEWAY_ID REPORT_ID [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-view-details-route-report}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`REPORT_ID`
:   Specify the ID of the route report ID.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-show-details-route-report}

- `ibmcloud dl route-report a771366f-2c8c-49f6-a23b-9d49fad035a3 dea35ba0-7323-4d8d-9c8d-d7ecda55e23d`
- `ibmcloud dl rr a771366f-2c8c-49f6-a23b-9d49fad035a3 dea35ba0-7323-4d8d-9c8d-d7ecda55e23d --output json`

## `ibmcloud dl route-report-create`
{: #route-report-create-view}

Alias: `rrc`

Request a new route report for a gateway. Wait for the report to become active, then run `ibmcloud dl route-report` to view it.

```sh
ibmcloud dl route-report-create GATEWAY_ID [--output FORMAT] [--help|-h]
```
{: pre}

### Command options
{: #command-options-create-route-report}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-create-route-report}

- `ibmcloud dl route-report-create a771366f-2c8c-49f6-a23b-9d49fad035a3`
- `ibmcloud dl rrc a771366f-2c8c-49f6-a23b-9d49fad035a3 --output json`

## `ibmcloud dl route-report-delete`
{: #route-report-delete-view}

Alias: `rrd`

Delete a route report that you no longer need from a gateway.

```sh
ibmcloud dl route-report-delete GATEWAY_ID REPORT_ID [-f, --force]
```
{: pre}

### Command options
{: #command-options-delete-route-report}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`REPORT_ID`
:   Specify the ID of the route report ID.

`-f, --force`
:   Force the operation without confirmation.

### Examples
{: #example-delete-route-report}

- `ibmcloud dl route-report-delete a771366f-2c8c-49f6-a23b-9d49fad035a3 dea35ba0-7323-4d8d-9c8d-d7ecda55e23d`

## `ibmcloud dl route-reports`
{: #route-report-list-view}

Alias: `rrs`

List the route reports for a gateway. Run this command to find the report ID that `route-report` and `route-report-delete` require.

```sh
ibmcloud dl route-reports GATEWAY_ID [--output FORMAT] [--help|-h]
```
{: pre}

### Command options
{: #command-options-list-route-report}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-list-route-report}

- `ibmcloud dl route-reports a771366f-2c8c-49f6-a23b-9d49fad035a3`
- `ibmcloud dl rrs a771366f-2c8c-49f6-a23b-9d49fad035a3 --output json`

## `ibmcloud dl virtual-connection`
{: #virtual-connection-view}

Alias: `vc`

Display the details of one virtual connection on a gateway, including its type, network, and status. Use this command to check how a network is attached to a gateway.

```sh
ibmcloud dl virtual-connection GATEWAY_ID VIRTUAL_CONNECTION_ID [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-view-details-virtual-connection}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`VIRTUAL_CONNECTION_ID`
:   Specify the ID of the virtual connection.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-show-details-virtual-connection}

- `ibmcloud dl virtual-connection a771366f-2c8c-49f6-a23b-9d49fad035a3 dea35ba0-7323-4d8d-9c8d-d7ecda55e23d`
- `ibmcloud dl vc a771366f-2c8c-49f6-a23b-9d49fad035a3 dea35ba0-7323-4d8d-9c8d-d7ecda55e23d --output json`

## `ibmcloud dl virtual-connection-create`
{: #virtual-connection-create}

Alias: `vcc`

Create a virtual connection that attaches a classic infrastructure network or a VPC to a gateway.

```sh
ibmcloud dl virtual-connection-create GATEWAY_ID --type TYPE [--network-id NETWORK_ID] --name NAME [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-create-virtual-connection}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--type TYPE`
:   Specify the type of virtual connection. Values are `classic` or `vpc`.

`--network-id NETWORK_ID`
:   Specify the CRN of the VPC network to attach to the gateway. Not required when you use the `classic` type.

`--name NAME`
:   Specify the name of the virtual connection.

`--output`
:   The output format. Currently, `json` is the only supported value.

`--help|-h`
:   Show the help for this command.

### Examples
{: #example-create-virtual-connection}

- `ibmcloud dl virtual-connection-create fb0df64a-ef8d-4b3c-b473-dc0230593529 --type vpc --network-id crn:v1:bluemix:public:is:us-south:a/ACCOUNT_ID::vpc:r134-b8b62f60-f152-471f-971a-376da52721e0 --name newVC`
- `ibmcloud dl vcc fb0df64a-ef8d-4b3c-b473-dc0230593529 --type vpc --network-id crn:v1:bluemix:public:is:us-south:a/ACCOUNT_ID::vpc:r134-b8b62f60-f152-471f-971a-376da52721e0 --name newVC --output json`

## `ibmcloud dl virtual-connection-delete`
{: #delete-virtual-connection}

Alias: `vcd`

Delete a virtual connection from a gateway to detach the network that it connects.

```sh
ibmcloud dl virtual-connection-delete GATEWAY_ID VIRTUAL_CONNECTION_ID [--force, -f]
```
{: pre}

### Command options
{: #command-options-delete-virtual-connection}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`VIRTUAL_CONNECTION_ID`
:   Specify the ID of the virtual connection.

`--force, -f`
:   Force the delete operation without confirmation.

### Examples
{: #example-delete-virtual-connection}

- `ibmcloud dl virtual-connection-delete fb0df64a-ef8d-4b3c-b473-dc0230593529 0b1e165c-a89c-4682-9771-dbe062e3acf7`
- `ibmcloud dl vcd fb0df64a-ef8d-4b3c-b473-dc0230593529 26284b6e-78a9-416c-ba5e-2b6ec085f18b -f`

## `ibmcloud dl virtual-connection-update`
{: #example-update-virtual-connection}

Alias: `vcu`

Update the name or status of a virtual connection. Set the status to `attached` or `rejected` to accept or reject a virtual connection request.

```sh
ibmcloud dl virtual-connection-update GATEWAY_ID VIRTUAL_CONNECTION_ID [--name NAME] [--status STATUS] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-update-virtual-connection}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`VIRTUAL_CONNECTION_ID`
:   Specify the ID of the virtual connection.

`--name NAME`
:   Specify the name of the virtual connection.

`--status STATUS`
:   Specify the virtual connection status. Values are `attached` or `rejected`.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-update-virtual}

- `ibmcloud dl virtual-connection-update fb0df64a-ef8d-4b3c-b473-dc0230593529 3d577350-9450-4fd0-94b6-2f6da21b828e --name newVCUpdated`
- `ibmcloud dl vcu adaa0879-3509-4e71-b02b-0c7587ccbcfa 9b11fa61-6e74-4a8f-b978-bca1bead097f --name newVCUpdated --output json`

## `ibmcloud dl virtual-connections`
{: #virtual-connections-list}

Alias: `vcs`

List the virtual connections on a gateway. Run this command to find the virtual connection ID that other commands require.

```sh
ibmcloud dl virtual-connections GATEWAY_ID [--help|-h] [--output FORMAT]
```
{: pre}

### Command options
{: #command-options-offering-speeds}

`GATEWAY_ID`
:   Specify the ID of the direct link gateway. To list gateway IDs, run `ibmcloud dl gateways`.

`--help|-h`
:   Show the help for this command.

`--output`
:   The output format. Currently, `json` is the only supported value.

### Examples
{: #example-list-details-virtual-connection}

- `ibmcloud dl virtual-connections a771366f-2c8c-49f6-a23b-9d49fad035a3`
- `ibmcloud dl vcs a771366f-2c8c-49f6-a23b-9d49fad035a3 --output json`
