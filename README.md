## @pidginhost/sdk@0.24.0

This generator creates TypeScript/JavaScript client that utilizes [axios](https://github.com/axios/axios). The generated Node module can be used in the following environments:

Environment
* Node.js
* Webpack
* Browserify

Language level
* ES5 - you must have a Promises/A+ library installed
* ES6

Module system
* CommonJS
* ES6 module system

It can be used in both TypeScript and JavaScript. In TypeScript, the definition will be automatically resolved via `package.json`. ([Reference](https://www.typescriptlang.org/docs/handbook/declaration-files/consumption.html))

### Building

To build and compile the typescript sources to javascript use:
```
npm install
npm run build
```

### Publishing

First build the package then run `npm publish`

### Consuming

navigate to the folder of your consuming project and run one of the following commands.

_published:_

```
npm install @pidginhost/sdk@0.24.0 --save
```

_unPublished (not recommended):_

```
npm install PATH_TO_GENERATED_PACKAGE --save
```

## Quickstart

```typescript
import { PidginHost } from "@pidginhost/sdk";

const client = new PidginHost(process.env.PIDGINHOST_API_TOKEN!);

// List all servers (paginated: pass a page number for further pages)
const { data: page } = await client.cloud.cloudServersList();
for (const server of page.results) {
  console.log(server.hostname);
}

// List SSH keys
const { data: keys } = await client.account.accountSshKeysList();
```

The `PidginHost` client exposes these API groups:
- `client.account` -- account, companies, SSH keys
- `client.auth` -- authentication, tokens
- `client.billing` -- invoices, payments, funds
- `client.cloud` -- servers, images, volumes, IPs, firewalls, networks
- `client.dedicated` -- dedicated servers
- `client.domain` -- domains, registrants, TLDs
- `client.email` -- email services, sending domains, credentials, suppressions
- `client.freedns` -- free DNS zones and records
- `client.hosting` -- web hosting
- `client.kubernetes` -- clusters, resource pools, routes
- `client.support` -- support tickets

### Documentation for API Endpoints

All URIs are relative to *https://www.pidginhost.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AccountApi* | [**accountApiTokensCreate**](docs/AccountApi.md#accountapitokenscreate) | **POST** /api/account/api-tokens/ | 
*AccountApi* | [**accountApiTokensDestroy**](docs/AccountApi.md#accountapitokensdestroy) | **DELETE** /api/account/api-tokens/{id}/ | 
*AccountApi* | [**accountApiTokensList**](docs/AccountApi.md#accountapitokenslist) | **GET** /api/account/api-tokens/ | 
*AccountApi* | [**accountCompaniesCreate**](docs/AccountApi.md#accountcompaniescreate) | **POST** /api/account/companies/ | 
*AccountApi* | [**accountCompaniesDestroy**](docs/AccountApi.md#accountcompaniesdestroy) | **DELETE** /api/account/companies/{id}/ | 
*AccountApi* | [**accountCompaniesList**](docs/AccountApi.md#accountcompanieslist) | **GET** /api/account/companies/ | 
*AccountApi* | [**accountCompaniesPartialUpdate**](docs/AccountApi.md#accountcompaniespartialupdate) | **PATCH** /api/account/companies/{id}/ | 
*AccountApi* | [**accountCompaniesRetrieve**](docs/AccountApi.md#accountcompaniesretrieve) | **GET** /api/account/companies/{id}/ | 
*AccountApi* | [**accountCompaniesUpdate**](docs/AccountApi.md#accountcompaniesupdate) | **PUT** /api/account/companies/{id}/ | 
*AccountApi* | [**accountDashboardRetrieve**](docs/AccountApi.md#accountdashboardretrieve) | **GET** /api/account/dashboard/ | 
*AccountApi* | [**accountEmailsList**](docs/AccountApi.md#accountemailslist) | **GET** /api/account/emails/ | 
*AccountApi* | [**accountProfilePartialUpdate**](docs/AccountApi.md#accountprofilepartialupdate) | **PATCH** /api/account/profile | 
*AccountApi* | [**accountProfileRetrieve**](docs/AccountApi.md#accountprofileretrieve) | **GET** /api/account/profile | 
*AccountApi* | [**accountProfileUpdate**](docs/AccountApi.md#accountprofileupdate) | **PUT** /api/account/profile | 
*AccountApi* | [**accountSessionRetrieve**](docs/AccountApi.md#accountsessionretrieve) | **GET** /api/account/session/ | 
*AccountApi* | [**accountSshKeysCreate**](docs/AccountApi.md#accountsshkeyscreate) | **POST** /api/account/ssh-keys/ | 
*AccountApi* | [**accountSshKeysDestroy**](docs/AccountApi.md#accountsshkeysdestroy) | **DELETE** /api/account/ssh-keys/{id}/ | 
*AccountApi* | [**accountSshKeysList**](docs/AccountApi.md#accountsshkeyslist) | **GET** /api/account/ssh-keys/ | 
*AccountApi* | [**accountSshKeysPartialUpdate**](docs/AccountApi.md#accountsshkeyspartialupdate) | **PATCH** /api/account/ssh-keys/{id}/ | 
*AccountApi* | [**accountSshKeysRetrieve**](docs/AccountApi.md#accountsshkeysretrieve) | **GET** /api/account/ssh-keys/{id}/ | 
*AccountApi* | [**accountSshKeysUpdate**](docs/AccountApi.md#accountsshkeysupdate) | **PUT** /api/account/ssh-keys/{id}/ | 
*AuthApi* | [**authCliSessionCreate**](docs/AuthApi.md#authclisessioncreate) | **POST** /api/auth/cli-session/ | 
*AuthApi* | [**authCliSessionRetrieve**](docs/AuthApi.md#authclisessionretrieve) | **GET** /api/auth/cli-session/{session_id}/ | 
*BillingApi* | [**billingDepositsCreate**](docs/BillingApi.md#billingdepositscreate) | **POST** /api/billing/deposits/ | 
*BillingApi* | [**billingDepositsList**](docs/BillingApi.md#billingdepositslist) | **GET** /api/billing/deposits/ | 
*BillingApi* | [**billingDepositsRetrieve**](docs/BillingApi.md#billingdepositsretrieve) | **GET** /api/billing/deposits/{id}/ | 
*BillingApi* | [**billingFundsList**](docs/BillingApi.md#billingfundslist) | **GET** /api/billing/funds/ | 
*BillingApi* | [**billingFundsLogList**](docs/BillingApi.md#billingfundsloglist) | **GET** /api/billing/funds-log/ | 
*BillingApi* | [**billingFundsNotificationSettingsCreate**](docs/BillingApi.md#billingfundsnotificationsettingscreate) | **POST** /api/billing/funds/notification-settings/ | 
*BillingApi* | [**billingInvoicesList**](docs/BillingApi.md#billinginvoiceslist) | **GET** /api/billing/invoices/ | 
*BillingApi* | [**billingInvoicesPayWithFundsCreate**](docs/BillingApi.md#billinginvoicespaywithfundscreate) | **POST** /api/billing/invoices/{id}/pay-with-funds/ | 
*BillingApi* | [**billingInvoicesPdfRetrieve**](docs/BillingApi.md#billinginvoicespdfretrieve) | **GET** /api/billing/invoices/{id}/pdf/ | 
*BillingApi* | [**billingInvoicesRetrieve**](docs/BillingApi.md#billinginvoicesretrieve) | **GET** /api/billing/invoices/{id}/ | 
*BillingApi* | [**billingServicesCancelCreate**](docs/BillingApi.md#billingservicescancelcreate) | **POST** /api/billing/services/{id}/cancel/ | 
*BillingApi* | [**billingServicesChangeBillingCycleCreate**](docs/BillingApi.md#billingserviceschangebillingcyclecreate) | **POST** /api/billing/services/{id}/change-billing-cycle/ | 
*BillingApi* | [**billingServicesChangeCompanyCreate**](docs/BillingApi.md#billingserviceschangecompanycreate) | **POST** /api/billing/services/{id}/change-company/ | 
*BillingApi* | [**billingServicesList**](docs/BillingApi.md#billingserviceslist) | **GET** /api/billing/services/ | 
*BillingApi* | [**billingServicesRetrieve**](docs/BillingApi.md#billingservicesretrieve) | **GET** /api/billing/services/{id}/ | 
*BillingApi* | [**billingServicesToggleAutoPaymentCreate**](docs/BillingApi.md#billingservicestoggleautopaymentcreate) | **POST** /api/billing/services/{id}/toggle-auto-payment/ | 
*BillingApi* | [**billingSubscriptionsList**](docs/BillingApi.md#billingsubscriptionslist) | **GET** /api/billing/subscriptions/ | 
*BillingApi* | [**billingSubscriptionsRetrieve**](docs/BillingApi.md#billingsubscriptionsretrieve) | **GET** /api/billing/subscriptions/{id}/ | 
*CloudApi* | [**cloudBucketsCreate**](docs/CloudApi.md#cloudbucketscreate) | **POST** /api/cloud/buckets/ | 
*CloudApi* | [**cloudBucketsCredentialsRevealCreate**](docs/CloudApi.md#cloudbucketscredentialsrevealcreate) | **POST** /api/cloud/buckets/{id}/credentials/reveal/ | 
*CloudApi* | [**cloudBucketsCredentialsRotateCreate**](docs/CloudApi.md#cloudbucketscredentialsrotatecreate) | **POST** /api/cloud/buckets/{id}/credentials/rotate/ | 
*CloudApi* | [**cloudBucketsDestroy**](docs/CloudApi.md#cloudbucketsdestroy) | **DELETE** /api/cloud/buckets/{id}/ | 
*CloudApi* | [**cloudBucketsDestroyProtectionCreate**](docs/CloudApi.md#cloudbucketsdestroyprotectioncreate) | **POST** /api/cloud/buckets/{id}/destroy-protection/ | 
*CloudApi* | [**cloudBucketsList**](docs/CloudApi.md#cloudbucketslist) | **GET** /api/cloud/buckets/ | 
*CloudApi* | [**cloudBucketsResizeCreate**](docs/CloudApi.md#cloudbucketsresizecreate) | **POST** /api/cloud/buckets/{id}/resize/ | 
*CloudApi* | [**cloudBucketsRetrieve**](docs/CloudApi.md#cloudbucketsretrieve) | **GET** /api/cloud/buckets/{id}/ | 
*CloudApi* | [**cloudBucketsRetryProvisionCreate**](docs/CloudApi.md#cloudbucketsretryprovisioncreate) | **POST** /api/cloud/buckets/{id}/retry-provision/ | 
*CloudApi* | [**cloudBucketsVisibilityCreate**](docs/CloudApi.md#cloudbucketsvisibilitycreate) | **POST** /api/cloud/buckets/{id}/visibility/ | 
*CloudApi* | [**cloudFirewallRulesSetCreate**](docs/CloudApi.md#cloudfirewallrulessetcreate) | **POST** /api/cloud/firewall-rules-set/ | 
*CloudApi* | [**cloudFirewallRulesSetDestroy**](docs/CloudApi.md#cloudfirewallrulessetdestroy) | **DELETE** /api/cloud/firewall-rules-set/{id}/ | 
*CloudApi* | [**cloudFirewallRulesSetList**](docs/CloudApi.md#cloudfirewallrulessetlist) | **GET** /api/cloud/firewall-rules-set/ | 
*CloudApi* | [**cloudFirewallRulesSetPartialUpdate**](docs/CloudApi.md#cloudfirewallrulessetpartialupdate) | **PATCH** /api/cloud/firewall-rules-set/{id}/ | 
*CloudApi* | [**cloudFirewallRulesSetRetrieve**](docs/CloudApi.md#cloudfirewallrulessetretrieve) | **GET** /api/cloud/firewall-rules-set/{id}/ | 
*CloudApi* | [**cloudFirewallRulesSetRulesCreate**](docs/CloudApi.md#cloudfirewallrulessetrulescreate) | **POST** /api/cloud/firewall-rules-set/{rules_set_id}/rules/ | 
*CloudApi* | [**cloudFirewallRulesSetRulesDestroy**](docs/CloudApi.md#cloudfirewallrulessetrulesdestroy) | **DELETE** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
*CloudApi* | [**cloudFirewallRulesSetRulesList**](docs/CloudApi.md#cloudfirewallrulessetruleslist) | **GET** /api/cloud/firewall-rules-set/{rules_set_id}/rules/ | 
*CloudApi* | [**cloudFirewallRulesSetRulesPartialUpdate**](docs/CloudApi.md#cloudfirewallrulessetrulespartialupdate) | **PATCH** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
*CloudApi* | [**cloudFirewallRulesSetRulesRetrieve**](docs/CloudApi.md#cloudfirewallrulessetrulesretrieve) | **GET** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
*CloudApi* | [**cloudFirewallRulesSetRulesUpdate**](docs/CloudApi.md#cloudfirewallrulessetrulesupdate) | **PUT** /api/cloud/firewall-rules-set/{rules_set_id}/rules/{rule_id}/ | 
*CloudApi* | [**cloudFirewallRulesSetUpdate**](docs/CloudApi.md#cloudfirewallrulessetupdate) | **PUT** /api/cloud/firewall-rules-set/{id}/ | 
*CloudApi* | [**cloudFloatingIpv4AuthorizationsList**](docs/CloudApi.md#cloudfloatingipv4authorizationslist) | **GET** /api/cloud/floating-ipv4/{id}/authorizations/ | 
*CloudApi* | [**cloudFloatingIpv4AuthorizeCreate**](docs/CloudApi.md#cloudfloatingipv4authorizecreate) | **POST** /api/cloud/floating-ipv4/{id}/authorize/ | 
*CloudApi* | [**cloudFloatingIpv4Create**](docs/CloudApi.md#cloudfloatingipv4create) | **POST** /api/cloud/floating-ipv4/ | 
*CloudApi* | [**cloudFloatingIpv4Destroy**](docs/CloudApi.md#cloudfloatingipv4destroy) | **DELETE** /api/cloud/floating-ipv4/{id}/ | 
*CloudApi* | [**cloudFloatingIpv4List**](docs/CloudApi.md#cloudfloatingipv4list) | **GET** /api/cloud/floating-ipv4/ | 
*CloudApi* | [**cloudFloatingIpv4RdnsCreate**](docs/CloudApi.md#cloudfloatingipv4rdnscreate) | **POST** /api/cloud/floating-ipv4/{id}/rdns/ | 
*CloudApi* | [**cloudFloatingIpv4RdnsRetrieve**](docs/CloudApi.md#cloudfloatingipv4rdnsretrieve) | **GET** /api/cloud/floating-ipv4/{id}/rdns/ | 
*CloudApi* | [**cloudFloatingIpv4Retrieve**](docs/CloudApi.md#cloudfloatingipv4retrieve) | **GET** /api/cloud/floating-ipv4/{id}/ | 
*CloudApi* | [**cloudFloatingIpv4UnauthorizeCreate**](docs/CloudApi.md#cloudfloatingipv4unauthorizecreate) | **POST** /api/cloud/floating-ipv4/{id}/unauthorize/ | 
*CloudApi* | [**cloudFloatingIpv6AuthorizationsList**](docs/CloudApi.md#cloudfloatingipv6authorizationslist) | **GET** /api/cloud/floating-ipv6/{id}/authorizations/ | 
*CloudApi* | [**cloudFloatingIpv6AuthorizeCreate**](docs/CloudApi.md#cloudfloatingipv6authorizecreate) | **POST** /api/cloud/floating-ipv6/{id}/authorize/ | 
*CloudApi* | [**cloudFloatingIpv6Create**](docs/CloudApi.md#cloudfloatingipv6create) | **POST** /api/cloud/floating-ipv6/ | 
*CloudApi* | [**cloudFloatingIpv6Destroy**](docs/CloudApi.md#cloudfloatingipv6destroy) | **DELETE** /api/cloud/floating-ipv6/{id}/ | 
*CloudApi* | [**cloudFloatingIpv6List**](docs/CloudApi.md#cloudfloatingipv6list) | **GET** /api/cloud/floating-ipv6/ | 
*CloudApi* | [**cloudFloatingIpv6RdnsCreate**](docs/CloudApi.md#cloudfloatingipv6rdnscreate) | **POST** /api/cloud/floating-ipv6/{id}/rdns/ | 
*CloudApi* | [**cloudFloatingIpv6RdnsRetrieve**](docs/CloudApi.md#cloudfloatingipv6rdnsretrieve) | **GET** /api/cloud/floating-ipv6/{id}/rdns/ | 
*CloudApi* | [**cloudFloatingIpv6Retrieve**](docs/CloudApi.md#cloudfloatingipv6retrieve) | **GET** /api/cloud/floating-ipv6/{id}/ | 
*CloudApi* | [**cloudFloatingIpv6UnauthorizeCreate**](docs/CloudApi.md#cloudfloatingipv6unauthorizecreate) | **POST** /api/cloud/floating-ipv6/{id}/unauthorize/ | 
*CloudApi* | [**cloudGatewaysCreate**](docs/CloudApi.md#cloudgatewayscreate) | **POST** /api/cloud/gateways/ | 
*CloudApi* | [**cloudGatewaysDestroy**](docs/CloudApi.md#cloudgatewaysdestroy) | **DELETE** /api/cloud/gateways/{id}/ | 
*CloudApi* | [**cloudGatewaysFirewallRulesCreate**](docs/CloudApi.md#cloudgatewaysfirewallrulescreate) | **POST** /api/cloud/gateways/{gateway_id}/firewall-rules/ | 
*CloudApi* | [**cloudGatewaysFirewallRulesDestroy**](docs/CloudApi.md#cloudgatewaysfirewallrulesdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/ | 
*CloudApi* | [**cloudGatewaysFirewallRulesList**](docs/CloudApi.md#cloudgatewaysfirewallruleslist) | **GET** /api/cloud/gateways/{gateway_id}/firewall-rules/ | 
*CloudApi* | [**cloudGatewaysFirewallRulesMoveCreate**](docs/CloudApi.md#cloudgatewaysfirewallrulesmovecreate) | **POST** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/move/ | 
*CloudApi* | [**cloudGatewaysFirewallRulesPartialUpdate**](docs/CloudApi.md#cloudgatewaysfirewallrulespartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/ | 
*CloudApi* | [**cloudGatewaysFirewallRulesRetrieve**](docs/CloudApi.md#cloudgatewaysfirewallrulesretrieve) | **GET** /api/cloud/gateways/{gateway_id}/firewall-rules/{id}/ | 
*CloudApi* | [**cloudGatewaysList**](docs/CloudApi.md#cloudgatewayslist) | **GET** /api/cloud/gateways/ | 
*CloudApi* | [**cloudGatewaysListenersCreate**](docs/CloudApi.md#cloudgatewayslistenerscreate) | **POST** /api/cloud/gateways/{gateway_id}/listeners/ | 
*CloudApi* | [**cloudGatewaysListenersDestroy**](docs/CloudApi.md#cloudgatewayslistenersdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/listeners/{id}/ | 
*CloudApi* | [**cloudGatewaysListenersList**](docs/CloudApi.md#cloudgatewayslistenerslist) | **GET** /api/cloud/gateways/{gateway_id}/listeners/ | 
*CloudApi* | [**cloudGatewaysListenersPartialUpdate**](docs/CloudApi.md#cloudgatewayslistenerspartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/listeners/{id}/ | 
*CloudApi* | [**cloudGatewaysListenersRetrieve**](docs/CloudApi.md#cloudgatewayslistenersretrieve) | **GET** /api/cloud/gateways/{gateway_id}/listeners/{id}/ | 
*CloudApi* | [**cloudGatewaysListenersRoutesCreate**](docs/CloudApi.md#cloudgatewayslistenersroutescreate) | **POST** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/ | 
*CloudApi* | [**cloudGatewaysListenersRoutesDestroy**](docs/CloudApi.md#cloudgatewayslistenersroutesdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/{id}/ | 
*CloudApi* | [**cloudGatewaysListenersRoutesList**](docs/CloudApi.md#cloudgatewayslistenersrouteslist) | **GET** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/ | 
*CloudApi* | [**cloudGatewaysListenersRoutesPartialUpdate**](docs/CloudApi.md#cloudgatewayslistenersroutespartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/{id}/ | 
*CloudApi* | [**cloudGatewaysListenersRoutesRetrieve**](docs/CloudApi.md#cloudgatewayslistenersroutesretrieve) | **GET** /api/cloud/gateways/{gateway_id}/listeners/{listener_id}/routes/{id}/ | 
*CloudApi* | [**cloudGatewaysNetworksCreate**](docs/CloudApi.md#cloudgatewaysnetworkscreate) | **POST** /api/cloud/gateways/{gateway_id}/networks/ | 
*CloudApi* | [**cloudGatewaysNetworksDestroy**](docs/CloudApi.md#cloudgatewaysnetworksdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/networks/{network_id}/ | 
*CloudApi* | [**cloudGatewaysNetworksList**](docs/CloudApi.md#cloudgatewaysnetworkslist) | **GET** /api/cloud/gateways/{gateway_id}/networks/ | 
*CloudApi* | [**cloudGatewaysNetworksPartialUpdate**](docs/CloudApi.md#cloudgatewaysnetworkspartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/networks/{network_id}/ | 
*CloudApi* | [**cloudGatewaysNetworksRetrieve**](docs/CloudApi.md#cloudgatewaysnetworksretrieve) | **GET** /api/cloud/gateways/{gateway_id}/networks/{network_id}/ | 
*CloudApi* | [**cloudGatewaysOperationsList**](docs/CloudApi.md#cloudgatewaysoperationslist) | **GET** /api/cloud/gateways/{gateway_id}/operations/ | 
*CloudApi* | [**cloudGatewaysOperationsRetrieve**](docs/CloudApi.md#cloudgatewaysoperationsretrieve) | **GET** /api/cloud/gateways/{gateway_id}/operations/{id}/ | 
*CloudApi* | [**cloudGatewaysPartialUpdate**](docs/CloudApi.md#cloudgatewayspartialupdate) | **PATCH** /api/cloud/gateways/{id}/ | 
*CloudApi* | [**cloudGatewaysPoolsBackendsCreate**](docs/CloudApi.md#cloudgatewayspoolsbackendscreate) | **POST** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/ | 
*CloudApi* | [**cloudGatewaysPoolsBackendsDestroy**](docs/CloudApi.md#cloudgatewayspoolsbackendsdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/{id}/ | 
*CloudApi* | [**cloudGatewaysPoolsBackendsList**](docs/CloudApi.md#cloudgatewayspoolsbackendslist) | **GET** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/ | 
*CloudApi* | [**cloudGatewaysPoolsBackendsPartialUpdate**](docs/CloudApi.md#cloudgatewayspoolsbackendspartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/{id}/ | 
*CloudApi* | [**cloudGatewaysPoolsBackendsRetrieve**](docs/CloudApi.md#cloudgatewayspoolsbackendsretrieve) | **GET** /api/cloud/gateways/{gateway_id}/pools/{pool_id}/backends/{id}/ | 
*CloudApi* | [**cloudGatewaysPoolsCreate**](docs/CloudApi.md#cloudgatewayspoolscreate) | **POST** /api/cloud/gateways/{gateway_id}/pools/ | 
*CloudApi* | [**cloudGatewaysPoolsDestroy**](docs/CloudApi.md#cloudgatewayspoolsdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/pools/{id}/ | 
*CloudApi* | [**cloudGatewaysPoolsList**](docs/CloudApi.md#cloudgatewayspoolslist) | **GET** /api/cloud/gateways/{gateway_id}/pools/ | 
*CloudApi* | [**cloudGatewaysPoolsPartialUpdate**](docs/CloudApi.md#cloudgatewayspoolspartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/pools/{id}/ | 
*CloudApi* | [**cloudGatewaysPoolsRetrieve**](docs/CloudApi.md#cloudgatewayspoolsretrieve) | **GET** /api/cloud/gateways/{gateway_id}/pools/{id}/ | 
*CloudApi* | [**cloudGatewaysPortForwardsCreate**](docs/CloudApi.md#cloudgatewaysportforwardscreate) | **POST** /api/cloud/gateways/{gateway_id}/port-forwards/ | 
*CloudApi* | [**cloudGatewaysPortForwardsDestroy**](docs/CloudApi.md#cloudgatewaysportforwardsdestroy) | **DELETE** /api/cloud/gateways/{gateway_id}/port-forwards/{id}/ | 
*CloudApi* | [**cloudGatewaysPortForwardsList**](docs/CloudApi.md#cloudgatewaysportforwardslist) | **GET** /api/cloud/gateways/{gateway_id}/port-forwards/ | 
*CloudApi* | [**cloudGatewaysPortForwardsPartialUpdate**](docs/CloudApi.md#cloudgatewaysportforwardspartialupdate) | **PATCH** /api/cloud/gateways/{gateway_id}/port-forwards/{id}/ | 
*CloudApi* | [**cloudGatewaysPortForwardsRetrieve**](docs/CloudApi.md#cloudgatewaysportforwardsretrieve) | **GET** /api/cloud/gateways/{gateway_id}/port-forwards/{id}/ | 
*CloudApi* | [**cloudGatewaysReenrollCreate**](docs/CloudApi.md#cloudgatewaysreenrollcreate) | **POST** /api/cloud/gateways/{id}/reenroll/ | 
*CloudApi* | [**cloudGatewaysRetrieve**](docs/CloudApi.md#cloudgatewaysretrieve) | **GET** /api/cloud/gateways/{id}/ | 
*CloudApi* | [**cloudGatewaysStatusRetrieve**](docs/CloudApi.md#cloudgatewaysstatusretrieve) | **GET** /api/cloud/gateways/{id}/status/ | 
*CloudApi* | [**cloudGenerationsList**](docs/CloudApi.md#cloudgenerationslist) | **GET** /api/cloud/generations/ | List hardware generations
*CloudApi* | [**cloudGenerationsRetrieve**](docs/CloudApi.md#cloudgenerationsretrieve) | **GET** /api/cloud/generations/{slug}/ | 
*CloudApi* | [**cloudImagesList**](docs/CloudApi.md#cloudimageslist) | **GET** /api/cloud/images/ | 
*CloudApi* | [**cloudImagesRetrieve**](docs/CloudApi.md#cloudimagesretrieve) | **GET** /api/cloud/images/{id}/ | 
*CloudApi* | [**cloudIpv4Create**](docs/CloudApi.md#cloudipv4create) | **POST** /api/cloud/ipv4/ | 
*CloudApi* | [**cloudIpv4Destroy**](docs/CloudApi.md#cloudipv4destroy) | **DELETE** /api/cloud/ipv4/{id}/ | 
*CloudApi* | [**cloudIpv4DetachCreate**](docs/CloudApi.md#cloudipv4detachcreate) | **POST** /api/cloud/ipv4/{id}/detach/ | 
*CloudApi* | [**cloudIpv4List**](docs/CloudApi.md#cloudipv4list) | **GET** /api/cloud/ipv4/ | 
*CloudApi* | [**cloudIpv4RdnsCreate**](docs/CloudApi.md#cloudipv4rdnscreate) | **POST** /api/cloud/ipv4/{id}/rdns/ | 
*CloudApi* | [**cloudIpv4RdnsRetrieve**](docs/CloudApi.md#cloudipv4rdnsretrieve) | **GET** /api/cloud/ipv4/{id}/rdns/ | 
*CloudApi* | [**cloudIpv4Retrieve**](docs/CloudApi.md#cloudipv4retrieve) | **GET** /api/cloud/ipv4/{id}/ | 
*CloudApi* | [**cloudIpv6Create**](docs/CloudApi.md#cloudipv6create) | **POST** /api/cloud/ipv6/ | 
*CloudApi* | [**cloudIpv6Destroy**](docs/CloudApi.md#cloudipv6destroy) | **DELETE** /api/cloud/ipv6/{id}/ | 
*CloudApi* | [**cloudIpv6DetachCreate**](docs/CloudApi.md#cloudipv6detachcreate) | **POST** /api/cloud/ipv6/{id}/detach/ | 
*CloudApi* | [**cloudIpv6List**](docs/CloudApi.md#cloudipv6list) | **GET** /api/cloud/ipv6/ | 
*CloudApi* | [**cloudIpv6RdnsCreate**](docs/CloudApi.md#cloudipv6rdnscreate) | **POST** /api/cloud/ipv6/{id}/rdns/ | 
*CloudApi* | [**cloudIpv6RdnsRetrieve**](docs/CloudApi.md#cloudipv6rdnsretrieve) | **GET** /api/cloud/ipv6/{id}/rdns/ | 
*CloudApi* | [**cloudIpv6Retrieve**](docs/CloudApi.md#cloudipv6retrieve) | **GET** /api/cloud/ipv6/{id}/ | 
*CloudApi* | [**cloudPrivateNetworksAddServerCreate**](docs/CloudApi.md#cloudprivatenetworksaddservercreate) | **POST** /api/cloud/private-networks/{id}/add-server/ | 
*CloudApi* | [**cloudPrivateNetworksApplyRouteCreate**](docs/CloudApi.md#cloudprivatenetworksapplyroutecreate) | **POST** /api/cloud/private-networks/{id}/apply-route/ | 
*CloudApi* | [**cloudPrivateNetworksCreate**](docs/CloudApi.md#cloudprivatenetworkscreate) | **POST** /api/cloud/private-networks/ | 
*CloudApi* | [**cloudPrivateNetworksDestroy**](docs/CloudApi.md#cloudprivatenetworksdestroy) | **DELETE** /api/cloud/private-networks/{id}/ | 
*CloudApi* | [**cloudPrivateNetworksList**](docs/CloudApi.md#cloudprivatenetworkslist) | **GET** /api/cloud/private-networks/ | 
*CloudApi* | [**cloudPrivateNetworksPartialUpdate**](docs/CloudApi.md#cloudprivatenetworkspartialupdate) | **PATCH** /api/cloud/private-networks/{id}/ | 
*CloudApi* | [**cloudPrivateNetworksRemoveServerCreate**](docs/CloudApi.md#cloudprivatenetworksremoveservercreate) | **POST** /api/cloud/private-networks/{id}/remove-server/ | 
*CloudApi* | [**cloudPrivateNetworksRetrieve**](docs/CloudApi.md#cloudprivatenetworksretrieve) | **GET** /api/cloud/private-networks/{id}/ | 
*CloudApi* | [**cloudPrivateNetworksRouteStatusRetrieve**](docs/CloudApi.md#cloudprivatenetworksroutestatusretrieve) | **GET** /api/cloud/private-networks/{id}/route-status/ | 
*CloudApi* | [**cloudPrivateNetworksUpdate**](docs/CloudApi.md#cloudprivatenetworksupdate) | **PUT** /api/cloud/private-networks/{id}/ | 
*CloudApi* | [**cloudServerPackagesByGenerationRetrieve**](docs/CloudApi.md#cloudserverpackagesbygenerationretrieve) | **GET** /api/cloud/server-packages/by-generation/ | 
*CloudApi* | [**cloudServerPackagesList**](docs/CloudApi.md#cloudserverpackageslist) | **GET** /api/cloud/server-packages/ | 
*CloudApi* | [**cloudServerPackagesRetrieve**](docs/CloudApi.md#cloudserverpackagesretrieve) | **GET** /api/cloud/server-packages/{id}/ | 
*CloudApi* | [**cloudServersActivityRetrieve**](docs/CloudApi.md#cloudserversactivityretrieve) | **GET** /api/cloud/servers/{id}/activity/ | 
*CloudApi* | [**cloudServersAttachIpv4Create**](docs/CloudApi.md#cloudserversattachipv4create) | **POST** /api/cloud/servers/{id}/attach-ipv4/ | 
*CloudApi* | [**cloudServersAttachIpv6Create**](docs/CloudApi.md#cloudserversattachipv6create) | **POST** /api/cloud/servers/{id}/attach-ipv6/ | 
*CloudApi* | [**cloudServersBootIsosList**](docs/CloudApi.md#cloudserversbootisoslist) | **GET** /api/cloud/servers/{id}/boot-isos/ | 
*CloudApi* | [**cloudServersConsoleCreate**](docs/CloudApi.md#cloudserversconsolecreate) | **POST** /api/cloud/servers/{id}/console/ | 
*CloudApi* | [**cloudServersCreate**](docs/CloudApi.md#cloudserverscreate) | **POST** /api/cloud/servers/ | 
*CloudApi* | [**cloudServersDestroy**](docs/CloudApi.md#cloudserversdestroy) | **DELETE** /api/cloud/servers/{id}/ | 
*CloudApi* | [**cloudServersDestroyProtectionCreate**](docs/CloudApi.md#cloudserversdestroyprotectioncreate) | **POST** /api/cloud/servers/{id}/destroy-protection/ | 
*CloudApi* | [**cloudServersDetachIpv4Create**](docs/CloudApi.md#cloudserversdetachipv4create) | **POST** /api/cloud/servers/{id}/detach-ipv4/ | 
*CloudApi* | [**cloudServersDetachIpv6Create**](docs/CloudApi.md#cloudserversdetachipv6create) | **POST** /api/cloud/servers/{id}/detach-ipv6/ | 
*CloudApi* | [**cloudServersList**](docs/CloudApi.md#cloudserverslist) | **GET** /api/cloud/servers/ | 
*CloudApi* | [**cloudServersModifyGenerationCreate**](docs/CloudApi.md#cloudserversmodifygenerationcreate) | **POST** /api/cloud/servers/{id}/modify-generation/ | 
*CloudApi* | [**cloudServersModifyPackageCreate**](docs/CloudApi.md#cloudserversmodifypackagecreate) | **POST** /api/cloud/servers/{id}/modify-package/ | 
*CloudApi* | [**cloudServersMonitoringEventsList**](docs/CloudApi.md#cloudserversmonitoringeventslist) | **GET** /api/cloud/servers/{id}/monitoring/events/ | 
*CloudApi* | [**cloudServersMonitoringRetrieve**](docs/CloudApi.md#cloudserversmonitoringretrieve) | **GET** /api/cloud/servers/{id}/monitoring/ | 
*CloudApi* | [**cloudServersMonitoringUpdate**](docs/CloudApi.md#cloudserversmonitoringupdate) | **PUT** /api/cloud/servers/{id}/monitoring/ | 
*CloudApi* | [**cloudServersPartialUpdate**](docs/CloudApi.md#cloudserverspartialupdate) | **PATCH** /api/cloud/servers/{id}/ | 
*CloudApi* | [**cloudServersPowerManagementCreate**](docs/CloudApi.md#cloudserverspowermanagementcreate) | **POST** /api/cloud/servers/{id}/power-management/ | 
*CloudApi* | [**cloudServersPowerManagementRetrieve**](docs/CloudApi.md#cloudserverspowermanagementretrieve) | **GET** /api/cloud/servers/{id}/power-management/ | 
*CloudApi* | [**cloudServersPublicInterfaceCreate**](docs/CloudApi.md#cloudserverspublicinterfacecreate) | **POST** /api/cloud/servers/{id}/public-interface/ | 
*CloudApi* | [**cloudServersPublicInterfaceDestroy**](docs/CloudApi.md#cloudserverspublicinterfacedestroy) | **DELETE** /api/cloud/servers/{id}/public-interface/ | 
*CloudApi* | [**cloudServersPublicInterfaceRetrieve**](docs/CloudApi.md#cloudserverspublicinterfaceretrieve) | **GET** /api/cloud/servers/{id}/public-interface/ | 
*CloudApi* | [**cloudServersRescueEnterCreate**](docs/CloudApi.md#cloudserversrescueentercreate) | **POST** /api/cloud/servers/{id}/rescue/enter/ | 
*CloudApi* | [**cloudServersRescueExitCreate**](docs/CloudApi.md#cloudserversrescueexitcreate) | **POST** /api/cloud/servers/{id}/rescue/exit/ | 
*CloudApi* | [**cloudServersRetrieve**](docs/CloudApi.md#cloudserversretrieve) | **GET** /api/cloud/servers/{id}/ | 
*CloudApi* | [**cloudServersRetryProvisionCreate**](docs/CloudApi.md#cloudserversretryprovisioncreate) | **POST** /api/cloud/servers/{id}/retry-provision/ | 
*CloudApi* | [**cloudServersSnapshotsCreate**](docs/CloudApi.md#cloudserverssnapshotscreate) | **POST** /api/cloud/servers/{id}/snapshots/ | 
*CloudApi* | [**cloudServersSnapshotsDestroy**](docs/CloudApi.md#cloudserverssnapshotsdestroy) | **DELETE** /api/cloud/servers/{id}/snapshots/{snapshot_name}/ | 
*CloudApi* | [**cloudServersSnapshotsList**](docs/CloudApi.md#cloudserverssnapshotslist) | **GET** /api/cloud/servers/{id}/snapshots/ | 
*CloudApi* | [**cloudServersSnapshotsRollbackCreate**](docs/CloudApi.md#cloudserverssnapshotsrollbackcreate) | **POST** /api/cloud/servers/{id}/snapshots/{snapshot_name}/rollback/ | 
*CloudApi* | [**cloudServersTrafficRetrieve**](docs/CloudApi.md#cloudserverstrafficretrieve) | **GET** /api/cloud/servers/{id}/traffic/ | 
*CloudApi* | [**cloudServersUpdate**](docs/CloudApi.md#cloudserversupdate) | **PUT** /api/cloud/servers/{id}/ | 
*CloudApi* | [**cloudServersUsageRetrieve**](docs/CloudApi.md#cloudserversusageretrieve) | **GET** /api/cloud/servers/{id}/usage/ | 
*CloudApi* | [**cloudServersVolumesCreate**](docs/CloudApi.md#cloudserversvolumescreate) | **POST** /api/cloud/servers/{server_id}/volumes/ | 
*CloudApi* | [**cloudServersVolumesDestroy**](docs/CloudApi.md#cloudserversvolumesdestroy) | **DELETE** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
*CloudApi* | [**cloudServersVolumesList**](docs/CloudApi.md#cloudserversvolumeslist) | **GET** /api/cloud/servers/{server_id}/volumes/ | 
*CloudApi* | [**cloudServersVolumesPartialUpdate**](docs/CloudApi.md#cloudserversvolumespartialupdate) | **PATCH** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
*CloudApi* | [**cloudServersVolumesRetrieve**](docs/CloudApi.md#cloudserversvolumesretrieve) | **GET** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
*CloudApi* | [**cloudServersVolumesUpdate**](docs/CloudApi.md#cloudserversvolumesupdate) | **PUT** /api/cloud/servers/{server_id}/volumes/{volume_id}/ | 
*CloudApi* | [**cloudStorageProductsList**](docs/CloudApi.md#cloudstorageproductslist) | **GET** /api/cloud/storage-products/ | 
*CloudApi* | [**cloudStorageProductsRetrieve**](docs/CloudApi.md#cloudstorageproductsretrieve) | **GET** /api/cloud/storage-products/{id}/ | 
*CloudApi* | [**cloudVolumesAttachCreate**](docs/CloudApi.md#cloudvolumesattachcreate) | **POST** /api/cloud/volumes/{id}/attach/ | 
*CloudApi* | [**cloudVolumesDestroy**](docs/CloudApi.md#cloudvolumesdestroy) | **DELETE** /api/cloud/volumes/{id}/ | 
*CloudApi* | [**cloudVolumesDetachCreate**](docs/CloudApi.md#cloudvolumesdetachcreate) | **POST** /api/cloud/volumes/{id}/detach/ | 
*CloudApi* | [**cloudVolumesList**](docs/CloudApi.md#cloudvolumeslist) | **GET** /api/cloud/volumes/ | 
*CloudApi* | [**cloudVolumesPartialUpdate**](docs/CloudApi.md#cloudvolumespartialupdate) | **PATCH** /api/cloud/volumes/{id}/ | 
*CloudApi* | [**cloudVolumesRetrieve**](docs/CloudApi.md#cloudvolumesretrieve) | **GET** /api/cloud/volumes/{id}/ | 
*CloudApi* | [**cloudVolumesUpdate**](docs/CloudApi.md#cloudvolumesupdate) | **PUT** /api/cloud/volumes/{id}/ | 
*DedicatedApi* | [**dedicatedServersList**](docs/DedicatedApi.md#dedicatedserverslist) | **GET** /api/dedicated/servers/ | 
*DedicatedApi* | [**dedicatedServersPowerCreate**](docs/DedicatedApi.md#dedicatedserverspowercreate) | **POST** /api/dedicated/servers/{id}/power/ | 
*DedicatedApi* | [**dedicatedServersRdnsCreate**](docs/DedicatedApi.md#dedicatedserversrdnscreate) | **POST** /api/dedicated/servers/{id}/rdns/ | 
*DedicatedApi* | [**dedicatedServersReinstallCreate**](docs/DedicatedApi.md#dedicatedserversreinstallcreate) | **POST** /api/dedicated/servers/{id}/reinstall/ | 
*DedicatedApi* | [**dedicatedServersRetrieve**](docs/DedicatedApi.md#dedicatedserversretrieve) | **GET** /api/dedicated/servers/{id}/ | 
*DomainApi* | [**domainDomainCancelCreate**](docs/DomainApi.md#domaindomaincancelcreate) | **POST** /api/domain/domain/{domain}/cancel/ | 
*DomainApi* | [**domainDomainCheckAvailabilityCreate**](docs/DomainApi.md#domaindomaincheckavailabilitycreate) | **POST** /api/domain/domain/check-availability/ | 
*DomainApi* | [**domainDomainCheckAvailabilityRetrieve**](docs/DomainApi.md#domaindomaincheckavailabilityretrieve) | **GET** /api/domain/domain/check-availability/ | 
*DomainApi* | [**domainDomainContactsCreate**](docs/DomainApi.md#domaindomaincontactscreate) | **POST** /api/domain/domain/{domain}/contacts/ | 
*DomainApi* | [**domainDomainCreate**](docs/DomainApi.md#domaindomaincreate) | **POST** /api/domain/domain/ | 
*DomainApi* | [**domainDomainDnsCreate**](docs/DomainApi.md#domaindomaindnscreate) | **POST** /api/domain/domain/{domain}/dns/ | 
*DomainApi* | [**domainDomainDnsDestroy**](docs/DomainApi.md#domaindomaindnsdestroy) | **DELETE** /api/domain/domain/{domain}/dns/{name}/ | 
*DomainApi* | [**domainDomainDnsList**](docs/DomainApi.md#domaindomaindnslist) | **GET** /api/domain/domain/{domain}/dns/ | 
*DomainApi* | [**domainDomainList**](docs/DomainApi.md#domaindomainlist) | **GET** /api/domain/domain/ | 
*DomainApi* | [**domainDomainNameserversCreate**](docs/DomainApi.md#domaindomainnameserverscreate) | **POST** /api/domain/domain/{domain}/nameservers/ | 
*DomainApi* | [**domainDomainPartialUpdate**](docs/DomainApi.md#domaindomainpartialupdate) | **PATCH** /api/domain/domain/{domain}/ | 
*DomainApi* | [**domainDomainRenewCreate**](docs/DomainApi.md#domaindomainrenewcreate) | **POST** /api/domain/domain/{domain}/renew/ | 
*DomainApi* | [**domainDomainRetrieve**](docs/DomainApi.md#domaindomainretrieve) | **GET** /api/domain/domain/{domain}/ | 
*DomainApi* | [**domainDomainTransferRoDomainCreate**](docs/DomainApi.md#domaindomaintransferrodomaincreate) | **POST** /api/domain/domain/transfer-ro-domain/ | 
*DomainApi* | [**domainDomainUpdate**](docs/DomainApi.md#domaindomainupdate) | **PUT** /api/domain/domain/{domain}/ | 
*DomainApi* | [**domainRegistrantsCreate**](docs/DomainApi.md#domainregistrantscreate) | **POST** /api/domain/registrants/ | 
*DomainApi* | [**domainRegistrantsDestroy**](docs/DomainApi.md#domainregistrantsdestroy) | **DELETE** /api/domain/registrants/{id}/ | 
*DomainApi* | [**domainRegistrantsList**](docs/DomainApi.md#domainregistrantslist) | **GET** /api/domain/registrants/ | 
*DomainApi* | [**domainRegistrantsPartialUpdate**](docs/DomainApi.md#domainregistrantspartialupdate) | **PATCH** /api/domain/registrants/{id}/ | 
*DomainApi* | [**domainRegistrantsRetrieve**](docs/DomainApi.md#domainregistrantsretrieve) | **GET** /api/domain/registrants/{id}/ | 
*DomainApi* | [**domainRegistrantsUpdate**](docs/DomainApi.md#domainregistrantsupdate) | **PUT** /api/domain/registrants/{id}/ | 
*DomainApi* | [**domainTldCatalogRetrieve**](docs/DomainApi.md#domaintldcatalogretrieve) | **GET** /api/domain/tld/catalog/ | 
*DomainApi* | [**domainTldList**](docs/DomainApi.md#domaintldlist) | **GET** /api/domain/tld/ | 
*DomainApi* | [**domainTldRetrieve**](docs/DomainApi.md#domaintldretrieve) | **GET** /api/domain/tld/{id}/ | 
*EmailApi* | [**emailApiCredentialsCreate**](docs/EmailApi.md#emailapicredentialscreate) | **POST** /api/email/api_credentials/ | 
*EmailApi* | [**emailApiCredentialsDestroy**](docs/EmailApi.md#emailapicredentialsdestroy) | **DELETE** /api/email/api_credentials/{id}/ | 
*EmailApi* | [**emailApiCredentialsList**](docs/EmailApi.md#emailapicredentialslist) | **GET** /api/email/api_credentials/ | 
*EmailApi* | [**emailApiCredentialsRetrieve**](docs/EmailApi.md#emailapicredentialsretrieve) | **GET** /api/email/api_credentials/{id}/ | 
*EmailApi* | [**emailDomainsCreate**](docs/EmailApi.md#emaildomainscreate) | **POST** /api/email/domains/ | 
*EmailApi* | [**emailDomainsDestroy**](docs/EmailApi.md#emaildomainsdestroy) | **DELETE** /api/email/domains/{id}/ | 
*EmailApi* | [**emailDomainsInboundRoutesList**](docs/EmailApi.md#emaildomainsinboundrouteslist) | **GET** /api/email/domains/{domain_pk}/inbound_routes/ | 
*EmailApi* | [**emailDomainsList**](docs/EmailApi.md#emaildomainslist) | **GET** /api/email/domains/ | 
*EmailApi* | [**emailDomainsRetrieve**](docs/EmailApi.md#emaildomainsretrieve) | **GET** /api/email/domains/{id}/ | 
*EmailApi* | [**emailDomainsRotateDkimCreate**](docs/EmailApi.md#emaildomainsrotatedkimcreate) | **POST** /api/email/domains/{id}/rotate_dkim/ | 
*EmailApi* | [**emailDomainsVerifyCreate**](docs/EmailApi.md#emaildomainsverifycreate) | **POST** /api/email/domains/{id}/verify/ | 
*EmailApi* | [**emailInboundRoutesList**](docs/EmailApi.md#emailinboundrouteslist) | **GET** /api/email/inbound_routes/ | 
*EmailApi* | [**emailInboundRoutesRetrieve**](docs/EmailApi.md#emailinboundroutesretrieve) | **GET** /api/email/inbound_routes/{id}/ | 
*EmailApi* | [**emailMessagesRetrieve**](docs/EmailApi.md#emailmessagesretrieve) | **GET** /api/email/messages/{message_id}/ | 
*EmailApi* | [**emailSandboxAddressesCreate**](docs/EmailApi.md#emailsandboxaddressescreate) | **POST** /api/email/sandbox_addresses/ | 
*EmailApi* | [**emailSandboxAddressesDestroy**](docs/EmailApi.md#emailsandboxaddressesdestroy) | **DELETE** /api/email/sandbox_addresses/{id}/ | 
*EmailApi* | [**emailSandboxAddressesList**](docs/EmailApi.md#emailsandboxaddresseslist) | **GET** /api/email/sandbox_addresses/ | 
*EmailApi* | [**emailSandboxAddressesRetrieve**](docs/EmailApi.md#emailsandboxaddressesretrieve) | **GET** /api/email/sandbox_addresses/{id}/ | 
*EmailApi* | [**emailSendCreate**](docs/EmailApi.md#emailsendcreate) | **POST** /api/email/send/ | 
*EmailApi* | [**emailServicesApiCredentialsCreate**](docs/EmailApi.md#emailservicesapicredentialscreate) | **POST** /api/email/services/{service_pk}/api_credentials/ | 
*EmailApi* | [**emailServicesApiCredentialsList**](docs/EmailApi.md#emailservicesapicredentialslist) | **GET** /api/email/services/{service_pk}/api_credentials/ | 
*EmailApi* | [**emailServicesCancelCreate**](docs/EmailApi.md#emailservicescancelcreate) | **POST** /api/email/services/{id}/cancel/ | 
*EmailApi* | [**emailServicesChangeTierPartialUpdate**](docs/EmailApi.md#emailserviceschangetierpartialupdate) | **PATCH** /api/email/services/{id}/change_tier/ | 
*EmailApi* | [**emailServicesCreate**](docs/EmailApi.md#emailservicescreate) | **POST** /api/email/services/ | 
*EmailApi* | [**emailServicesDomainsCreate**](docs/EmailApi.md#emailservicesdomainscreate) | **POST** /api/email/services/{service_pk}/domains/ | 
*EmailApi* | [**emailServicesDomainsList**](docs/EmailApi.md#emailservicesdomainslist) | **GET** /api/email/services/{service_pk}/domains/ | 
*EmailApi* | [**emailServicesList**](docs/EmailApi.md#emailserviceslist) | **GET** /api/email/services/ | 
*EmailApi* | [**emailServicesMessagesRetrieve**](docs/EmailApi.md#emailservicesmessagesretrieve) | **GET** /api/email/services/{service_pk}/messages/ | 
*EmailApi* | [**emailServicesPartialUpdate**](docs/EmailApi.md#emailservicespartialupdate) | **PATCH** /api/email/services/{id}/ | 
*EmailApi* | [**emailServicesRetrieve**](docs/EmailApi.md#emailservicesretrieve) | **GET** /api/email/services/{id}/ | 
*EmailApi* | [**emailServicesSandboxAddressesCreate**](docs/EmailApi.md#emailservicessandboxaddressescreate) | **POST** /api/email/services/{service_pk}/sandbox_addresses/ | 
*EmailApi* | [**emailServicesSandboxAddressesList**](docs/EmailApi.md#emailservicessandboxaddresseslist) | **GET** /api/email/services/{service_pk}/sandbox_addresses/ | 
*EmailApi* | [**emailServicesSmtpCredentialsCreate**](docs/EmailApi.md#emailservicessmtpcredentialscreate) | **POST** /api/email/services/{service_pk}/smtp_credentials/ | 
*EmailApi* | [**emailServicesSmtpCredentialsList**](docs/EmailApi.md#emailservicessmtpcredentialslist) | **GET** /api/email/services/{service_pk}/smtp_credentials/ | 
*EmailApi* | [**emailServicesStatsRetrieve**](docs/EmailApi.md#emailservicesstatsretrieve) | **GET** /api/email/services/{service_pk}/stats/ | 
*EmailApi* | [**emailServicesSuppressionsCreate**](docs/EmailApi.md#emailservicessuppressionscreate) | **POST** /api/email/services/{service_pk}/suppressions/ | 
*EmailApi* | [**emailServicesSuppressionsList**](docs/EmailApi.md#emailservicessuppressionslist) | **GET** /api/email/services/{service_pk}/suppressions/ | 
*EmailApi* | [**emailSmtpCredentialsCreate**](docs/EmailApi.md#emailsmtpcredentialscreate) | **POST** /api/email/smtp_credentials/ | 
*EmailApi* | [**emailSmtpCredentialsDestroy**](docs/EmailApi.md#emailsmtpcredentialsdestroy) | **DELETE** /api/email/smtp_credentials/{id}/ | 
*EmailApi* | [**emailSmtpCredentialsList**](docs/EmailApi.md#emailsmtpcredentialslist) | **GET** /api/email/smtp_credentials/ | 
*EmailApi* | [**emailSmtpCredentialsRetrieve**](docs/EmailApi.md#emailsmtpcredentialsretrieve) | **GET** /api/email/smtp_credentials/{id}/ | 
*EmailApi* | [**emailSuppressionsCreate**](docs/EmailApi.md#emailsuppressionscreate) | **POST** /api/email/suppressions/ | 
*EmailApi* | [**emailSuppressionsDestroy**](docs/EmailApi.md#emailsuppressionsdestroy) | **DELETE** /api/email/suppressions/{id}/ | 
*EmailApi* | [**emailSuppressionsList**](docs/EmailApi.md#emailsuppressionslist) | **GET** /api/email/suppressions/ | 
*EmailApi* | [**emailSuppressionsRetrieve**](docs/EmailApi.md#emailsuppressionsretrieve) | **GET** /api/email/suppressions/{id}/ | 
*FreednsApi* | [**freednsDnsActivateCreate**](docs/FreednsApi.md#freednsdnsactivatecreate) | **POST** /api/freedns/dns/activate/ | 
*FreednsApi* | [**freednsDnsAddDomainCreate**](docs/FreednsApi.md#freednsdnsadddomaincreate) | **POST** /api/freedns/dns/add-domain/ | 
*FreednsApi* | [**freednsDnsAddRecordCreate**](docs/FreednsApi.md#freednsdnsaddrecordcreate) | **POST** /api/freedns/dns/add-record/ | 
*FreednsApi* | [**freednsDnsDeactivateCreate**](docs/FreednsApi.md#freednsdnsdeactivatecreate) | **POST** /api/freedns/dns/deactivate/ | 
*FreednsApi* | [**freednsDnsDeleteRecordCreate**](docs/FreednsApi.md#freednsdnsdeleterecordcreate) | **POST** /api/freedns/dns/delete-record/ | 
*FreednsApi* | [**freednsDnsExternalDomainsList**](docs/FreednsApi.md#freednsdnsexternaldomainslist) | **GET** /api/freedns/dns/external-domains/ | 
*FreednsApi* | [**freednsDnsList**](docs/FreednsApi.md#freednsdnslist) | **GET** /api/freedns/dns/ | 
*FreednsApi* | [**freednsDnsRecordsList**](docs/FreednsApi.md#freednsdnsrecordslist) | **GET** /api/freedns/dns/records/ | 
*FreednsApi* | [**freednsDnsRemoveDomainCreate**](docs/FreednsApi.md#freednsdnsremovedomaincreate) | **POST** /api/freedns/dns/remove-domain/ | 
*HostingApi* | [**hostingHostingChangePasswordCreate**](docs/HostingApi.md#hostinghostingchangepasswordcreate) | **POST** /api/hosting/hosting/{id}/change-password/ | 
*HostingApi* | [**hostingHostingList**](docs/HostingApi.md#hostinghostinglist) | **GET** /api/hosting/hosting/ | 
*HostingApi* | [**hostingHostingRetrieve**](docs/HostingApi.md#hostinghostingretrieve) | **GET** /api/hosting/hosting/{id}/ | 
*HostingApi* | [**hostingHostingRevisionsRetrieve**](docs/HostingApi.md#hostinghostingrevisionsretrieve) | **GET** /api/hosting/hosting/{id}/revisions/ | 
*HostingApi* | [**hostingHostingRevisionsUpdate**](docs/HostingApi.md#hostinghostingrevisionsupdate) | **PUT** /api/hosting/hosting/{id}/revisions/ | 
*HostingApi* | [**hostingHostingSitesCreate**](docs/HostingApi.md#hostinghostingsitescreate) | **POST** /api/hosting/hosting/{id}/sites/ | 
*HostingApi* | [**hostingHostingSitesDeploysCreate**](docs/HostingApi.md#hostinghostingsitesdeployscreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/deploys/ | 
*HostingApi* | [**hostingHostingSitesDeploysRetrieve**](docs/HostingApi.md#hostinghostingsitesdeploysretrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/deploys/{deploy_id}/ | 
*HostingApi* | [**hostingHostingSitesDestroy**](docs/HostingApi.md#hostinghostingsitesdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/ | 
*HostingApi* | [**hostingHostingSitesInventoryCreate**](docs/HostingApi.md#hostinghostingsitesinventorycreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/inventory/ | 
*HostingApi* | [**hostingHostingSitesList**](docs/HostingApi.md#hostinghostingsiteslist) | **GET** /api/hosting/hosting/{id}/sites/ | 
*HostingApi* | [**hostingHostingSitesNamesCreate**](docs/HostingApi.md#hostinghostingsitesnamescreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
*HostingApi* | [**hostingHostingSitesNamesDestroy**](docs/HostingApi.md#hostinghostingsitesnamesdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/ | 
*HostingApi* | [**hostingHostingSitesNamesList**](docs/HostingApi.md#hostinghostingsitesnameslist) | **GET** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
*HostingApi* | [**hostingHostingSitesNamesProveCreate**](docs/HostingApi.md#hostinghostingsitesnamesprovecreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/prove/ | 
*HostingApi* | [**hostingHostingSitesPartialUpdate**](docs/HostingApi.md#hostinghostingsitespartialupdate) | **PATCH** /api/hosting/hosting/{id}/sites/{domain}/ | 
*HostingApi* | [**hostingHostingSitesReleasesActivateCreate**](docs/HostingApi.md#hostinghostingsitesreleasesactivatecreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/activate/ | 
*HostingApi* | [**hostingHostingSitesReleasesDestroy**](docs/HostingApi.md#hostinghostingsitesreleasesdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/ | 
*HostingApi* | [**hostingHostingSitesReleasesList**](docs/HostingApi.md#hostinghostingsitesreleaseslist) | **GET** /api/hosting/hosting/{id}/sites/{domain}/releases/ | 
*HostingApi* | [**hostingHostingSitesRetrieve**](docs/HostingApi.md#hostinghostingsitesretrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/ | 
*HostingApi* | [**hostingHostingSitesTokensCreate**](docs/HostingApi.md#hostinghostingsitestokenscreate) | **POST** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
*HostingApi* | [**hostingHostingSitesTokensDestroy**](docs/HostingApi.md#hostinghostingsitestokensdestroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/tokens/{token_id}/ | 
*HostingApi* | [**hostingHostingSitesTokensList**](docs/HostingApi.md#hostinghostingsitestokenslist) | **GET** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
*HostingApi* | [**hostingHostingUpgradeOptionsRetrieve**](docs/HostingApi.md#hostinghostingupgradeoptionsretrieve) | **GET** /api/hosting/hosting/{id}/upgrade-options/ | 
*HostingApi* | [**hostingHostingUsageRetrieve**](docs/HostingApi.md#hostinghostingusageretrieve) | **GET** /api/hosting/hosting/{id}/usage/ | 
*KubernetesApi* | [**kubernetesClusterTypesList**](docs/KubernetesApi.md#kubernetesclustertypeslist) | **GET** /api/kubernetes/cluster-types/ | 
*KubernetesApi* | [**kubernetesClustersConnectVmCreate**](docs/KubernetesApi.md#kubernetesclustersconnectvmcreate) | **POST** /api/kubernetes/clusters/{id}/connect-vm/ | 
*KubernetesApi* | [**kubernetesClustersConnectedVmsRetrieve**](docs/KubernetesApi.md#kubernetesclustersconnectedvmsretrieve) | **GET** /api/kubernetes/clusters/{id}/connected-vms/ | 
*KubernetesApi* | [**kubernetesClustersCreate**](docs/KubernetesApi.md#kubernetesclusterscreate) | **POST** /api/kubernetes/clusters/ | 
*KubernetesApi* | [**kubernetesClustersDestroy**](docs/KubernetesApi.md#kubernetesclustersdestroy) | **DELETE** /api/kubernetes/clusters/{id}/ | 
*KubernetesApi* | [**kubernetesClustersDisconnectVmCreate**](docs/KubernetesApi.md#kubernetesclustersdisconnectvmcreate) | **POST** /api/kubernetes/clusters/{id}/disconnect-vm/ | 
*KubernetesApi* | [**kubernetesClustersEligibleVmsRetrieve**](docs/KubernetesApi.md#kubernetesclusterseligiblevmsretrieve) | **GET** /api/kubernetes/clusters/{id}/eligible-vms/ | 
*KubernetesApi* | [**kubernetesClustersEncryptionCreate**](docs/KubernetesApi.md#kubernetesclustersencryptioncreate) | **POST** /api/kubernetes/clusters/{id}/encryption/ | 
*KubernetesApi* | [**kubernetesClustersEncryptionRecheckCreate**](docs/KubernetesApi.md#kubernetesclustersencryptionrecheckcreate) | **POST** /api/kubernetes/clusters/{id}/encryption/recheck/ | 
*KubernetesApi* | [**kubernetesClustersEncryptionRetrieve**](docs/KubernetesApi.md#kubernetesclustersencryptionretrieve) | **GET** /api/kubernetes/clusters/{id}/encryption/ | 
*KubernetesApi* | [**kubernetesClustersHttproutesCreate**](docs/KubernetesApi.md#kubernetesclustershttproutescreate) | **POST** /api/kubernetes/clusters/{cluster_id}/httproutes/ | 
*KubernetesApi* | [**kubernetesClustersHttproutesDestroy**](docs/KubernetesApi.md#kubernetesclustershttproutesdestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/httproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersHttproutesList**](docs/KubernetesApi.md#kubernetesclustershttprouteslist) | **GET** /api/kubernetes/clusters/{cluster_id}/httproutes/ | 
*KubernetesApi* | [**kubernetesClustersHttproutesPartialUpdate**](docs/KubernetesApi.md#kubernetesclustershttproutespartialupdate) | **PATCH** /api/kubernetes/clusters/{cluster_id}/httproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersHttproutesRetrieve**](docs/KubernetesApi.md#kubernetesclustershttproutesretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/httproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersHttproutesUpdate**](docs/KubernetesApi.md#kubernetesclustershttproutesupdate) | **PUT** /api/kubernetes/clusters/{cluster_id}/httproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersKubeVersionUpgradeCreate**](docs/KubernetesApi.md#kubernetesclusterskubeversionupgradecreate) | **POST** /api/kubernetes/clusters/{id}/kube-version-upgrade/ | 
*KubernetesApi* | [**kubernetesClustersKubeconfigCreate**](docs/KubernetesApi.md#kubernetesclusterskubeconfigcreate) | **POST** /api/kubernetes/clusters/{id}/kubeconfig/ | 
*KubernetesApi* | [**kubernetesClustersKubeconfigRetrieve**](docs/KubernetesApi.md#kubernetesclusterskubeconfigretrieve) | **GET** /api/kubernetes/clusters/{id}/kubeconfig/ | 
*KubernetesApi* | [**kubernetesClustersLbFirewallCreate**](docs/KubernetesApi.md#kubernetesclusterslbfirewallcreate) | **POST** /api/kubernetes/clusters/{cluster_id}/lb-firewall/ | 
*KubernetesApi* | [**kubernetesClustersLbFirewallDestroy**](docs/KubernetesApi.md#kubernetesclusterslbfirewalldestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/lb-firewall/{id}/ | 
*KubernetesApi* | [**kubernetesClustersLbFirewallList**](docs/KubernetesApi.md#kubernetesclusterslbfirewalllist) | **GET** /api/kubernetes/clusters/{cluster_id}/lb-firewall/ | 
*KubernetesApi* | [**kubernetesClustersLbFirewallPartialUpdate**](docs/KubernetesApi.md#kubernetesclusterslbfirewallpartialupdate) | **PATCH** /api/kubernetes/clusters/{cluster_id}/lb-firewall/{id}/ | 
*KubernetesApi* | [**kubernetesClustersLbFirewallRetrieve**](docs/KubernetesApi.md#kubernetesclusterslbfirewallretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/lb-firewall/{id}/ | 
*KubernetesApi* | [**kubernetesClustersLbFirewallUpdate**](docs/KubernetesApi.md#kubernetesclusterslbfirewallupdate) | **PUT** /api/kubernetes/clusters/{cluster_id}/lb-firewall/{id}/ | 
*KubernetesApi* | [**kubernetesClustersLbReimageCreate**](docs/KubernetesApi.md#kubernetesclusterslbreimagecreate) | **POST** /api/kubernetes/clusters/{id}/lb-reimage/ | 
*KubernetesApi* | [**kubernetesClustersLbReimageRetrieve**](docs/KubernetesApi.md#kubernetesclusterslbreimageretrieve) | **GET** /api/kubernetes/clusters/{id}/lb-reimage/ | 
*KubernetesApi* | [**kubernetesClustersList**](docs/KubernetesApi.md#kubernetesclusterslist) | **GET** /api/kubernetes/clusters/ | 
*KubernetesApi* | [**kubernetesClustersNodeOperationsCancelCreate**](docs/KubernetesApi.md#kubernetesclustersnodeoperationscancelcreate) | **POST** /api/kubernetes/clusters/{cluster_id}/node-operations/{id}/cancel/ | 
*KubernetesApi* | [**kubernetesClustersNodeOperationsList**](docs/KubernetesApi.md#kubernetesclustersnodeoperationslist) | **GET** /api/kubernetes/clusters/{cluster_id}/node-operations/ | 
*KubernetesApi* | [**kubernetesClustersNodeOperationsRetrieve**](docs/KubernetesApi.md#kubernetesclustersnodeoperationsretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/node-operations/{id}/ | 
*KubernetesApi* | [**kubernetesClustersNodeOperationsRetryCreate**](docs/KubernetesApi.md#kubernetesclustersnodeoperationsretrycreate) | **POST** /api/kubernetes/clusters/{cluster_id}/node-operations/{id}/retry/ | 
*KubernetesApi* | [**kubernetesClustersPartialUpdate**](docs/KubernetesApi.md#kubernetesclusterspartialupdate) | **PATCH** /api/kubernetes/clusters/{id}/ | 
*KubernetesApi* | [**kubernetesClustersPoolRemovalJournalsList**](docs/KubernetesApi.md#kubernetesclusterspoolremovaljournalslist) | **GET** /api/kubernetes/clusters/{cluster_id}/pool-removal-journals/ | 
*KubernetesApi* | [**kubernetesClustersPoolRemovalJournalsRetrieve**](docs/KubernetesApi.md#kubernetesclusterspoolremovaljournalsretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/pool-removal-journals/{id}/ | 
*KubernetesApi* | [**kubernetesClustersPortForwardsCreate**](docs/KubernetesApi.md#kubernetesclustersportforwardscreate) | **POST** /api/kubernetes/clusters/{cluster_id}/port-forwards/ | 
*KubernetesApi* | [**kubernetesClustersPortForwardsDestroy**](docs/KubernetesApi.md#kubernetesclustersportforwardsdestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/port-forwards/{id}/ | 
*KubernetesApi* | [**kubernetesClustersPortForwardsList**](docs/KubernetesApi.md#kubernetesclustersportforwardslist) | **GET** /api/kubernetes/clusters/{cluster_id}/port-forwards/ | 
*KubernetesApi* | [**kubernetesClustersPortForwardsPartialUpdate**](docs/KubernetesApi.md#kubernetesclustersportforwardspartialupdate) | **PATCH** /api/kubernetes/clusters/{cluster_id}/port-forwards/{id}/ | 
*KubernetesApi* | [**kubernetesClustersPortForwardsRetrieve**](docs/KubernetesApi.md#kubernetesclustersportforwardsretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/port-forwards/{id}/ | 
*KubernetesApi* | [**kubernetesClustersPortForwardsUpdate**](docs/KubernetesApi.md#kubernetesclustersportforwardsupdate) | **PUT** /api/kubernetes/clusters/{cluster_id}/port-forwards/{id}/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsCreate**](docs/KubernetesApi.md#kubernetesclustersresourcepoolscreate) | **POST** /api/kubernetes/clusters/{cluster_id}/resource-pools/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsDestroy**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsdestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/resource-pools/{id}/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsList**](docs/KubernetesApi.md#kubernetesclustersresourcepoolslist) | **GET** /api/kubernetes/clusters/{cluster_id}/resource-pools/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsNodesDestroy**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsnodesdestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/resource-pools/{pool_id}/nodes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsNodesList**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsnodeslist) | **GET** /api/kubernetes/clusters/{cluster_id}/resource-pools/{pool_id}/nodes/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsNodesMetricsRetrieve**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsnodesmetricsretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/resource-pools/{pool_id}/nodes/{id}/metrics/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsNodesRebootCreate**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsnodesrebootcreate) | **POST** /api/kubernetes/clusters/{cluster_id}/resource-pools/{pool_id}/nodes/{id}/reboot/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsNodesRetrieve**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsnodesretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/resource-pools/{pool_id}/nodes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsNodesRrdRetrieve**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsnodesrrdretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/resource-pools/{pool_id}/nodes/{id}/rrd/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsPartialUpdate**](docs/KubernetesApi.md#kubernetesclustersresourcepoolspartialupdate) | **PATCH** /api/kubernetes/clusters/{cluster_id}/resource-pools/{id}/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsRetrieve**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/resource-pools/{id}/ | 
*KubernetesApi* | [**kubernetesClustersResourcePoolsUpdate**](docs/KubernetesApi.md#kubernetesclustersresourcepoolsupdate) | **PUT** /api/kubernetes/clusters/{cluster_id}/resource-pools/{id}/ | 
*KubernetesApi* | [**kubernetesClustersRetrieve**](docs/KubernetesApi.md#kubernetesclustersretrieve) | **GET** /api/kubernetes/clusters/{id}/ | 
*KubernetesApi* | [**kubernetesClustersTalosVersionUpgradeCreate**](docs/KubernetesApi.md#kubernetesclusterstalosversionupgradecreate) | **POST** /api/kubernetes/clusters/{id}/talos-version-upgrade/ | 
*KubernetesApi* | [**kubernetesClustersTcproutesCreate**](docs/KubernetesApi.md#kubernetesclusterstcproutescreate) | **POST** /api/kubernetes/clusters/{cluster_id}/tcproutes/ | 
*KubernetesApi* | [**kubernetesClustersTcproutesDestroy**](docs/KubernetesApi.md#kubernetesclusterstcproutesdestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/tcproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersTcproutesList**](docs/KubernetesApi.md#kubernetesclusterstcprouteslist) | **GET** /api/kubernetes/clusters/{cluster_id}/tcproutes/ | 
*KubernetesApi* | [**kubernetesClustersTcproutesPartialUpdate**](docs/KubernetesApi.md#kubernetesclusterstcproutespartialupdate) | **PATCH** /api/kubernetes/clusters/{cluster_id}/tcproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersTcproutesRetrieve**](docs/KubernetesApi.md#kubernetesclusterstcproutesretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/tcproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersTcproutesUpdate**](docs/KubernetesApi.md#kubernetesclusterstcproutesupdate) | **PUT** /api/kubernetes/clusters/{cluster_id}/tcproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersToggleCloudVmAccessCreate**](docs/KubernetesApi.md#kubernetesclusterstogglecloudvmaccesscreate) | **POST** /api/kubernetes/clusters/{id}/toggle-cloud-vm-access/ | 
*KubernetesApi* | [**kubernetesClustersUdproutesCreate**](docs/KubernetesApi.md#kubernetesclustersudproutescreate) | **POST** /api/kubernetes/clusters/{cluster_id}/udproutes/ | 
*KubernetesApi* | [**kubernetesClustersUdproutesDestroy**](docs/KubernetesApi.md#kubernetesclustersudproutesdestroy) | **DELETE** /api/kubernetes/clusters/{cluster_id}/udproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersUdproutesList**](docs/KubernetesApi.md#kubernetesclustersudprouteslist) | **GET** /api/kubernetes/clusters/{cluster_id}/udproutes/ | 
*KubernetesApi* | [**kubernetesClustersUdproutesPartialUpdate**](docs/KubernetesApi.md#kubernetesclustersudproutespartialupdate) | **PATCH** /api/kubernetes/clusters/{cluster_id}/udproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersUdproutesRetrieve**](docs/KubernetesApi.md#kubernetesclustersudproutesretrieve) | **GET** /api/kubernetes/clusters/{cluster_id}/udproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersUdproutesUpdate**](docs/KubernetesApi.md#kubernetesclustersudproutesupdate) | **PUT** /api/kubernetes/clusters/{cluster_id}/udproutes/{id}/ | 
*KubernetesApi* | [**kubernetesClustersUpdate**](docs/KubernetesApi.md#kubernetesclustersupdate) | **PUT** /api/kubernetes/clusters/{id}/ | 
*KubernetesApi* | [**kubernetesClustersUpgradeFeatureCreate**](docs/KubernetesApi.md#kubernetesclustersupgradefeaturecreate) | **POST** /api/kubernetes/clusters/{id}/upgrade-feature/ | 
*KubernetesApi* | [**kubernetesClustersUpgradeLbCreate**](docs/KubernetesApi.md#kubernetesclustersupgradelbcreate) | **POST** /api/kubernetes/clusters/{id}/upgrade-lb/ | 
*SchemaApi* | [**schemaRetrieve**](docs/SchemaApi.md#schemaretrieve) | **GET** /api/schema/ | 
*SupportApi* | [**supportDepartmentsList**](docs/SupportApi.md#supportdepartmentslist) | **GET** /api/support/departments/ | 
*SupportApi* | [**supportTicketsCloseCreate**](docs/SupportApi.md#supportticketsclosecreate) | **POST** /api/support/tickets/{id}/close/ | 
*SupportApi* | [**supportTicketsCreate**](docs/SupportApi.md#supportticketscreate) | **POST** /api/support/tickets/ | 
*SupportApi* | [**supportTicketsList**](docs/SupportApi.md#supportticketslist) | **GET** /api/support/tickets/ | 
*SupportApi* | [**supportTicketsMessagesAttachmentRetrieve**](docs/SupportApi.md#supportticketsmessagesattachmentretrieve) | **GET** /api/support/tickets/{id}/messages/{message_id}/attachment/ | 
*SupportApi* | [**supportTicketsReopenCreate**](docs/SupportApi.md#supportticketsreopencreate) | **POST** /api/support/tickets/{id}/reopen/ | 
*SupportApi* | [**supportTicketsReplyCreate**](docs/SupportApi.md#supportticketsreplycreate) | **POST** /api/support/tickets/{id}/reply/ | 
*SupportApi* | [**supportTicketsRetrieve**](docs/SupportApi.md#supportticketsretrieve) | **GET** /api/support/tickets/{id}/ | 


### Documentation For Models

 - [APITokenCreate](docs/APITokenCreate.md)
 - [APITokenCreateRequest](docs/APITokenCreateRequest.md)
 - [APITokenList](docs/APITokenList.md)
 - [AccountSessionResponse](docs/AccountSessionResponse.md)
 - [ActivateFreeDNSRequest](docs/ActivateFreeDNSRequest.md)
 - [ActivateFreeDNSResponse](docs/ActivateFreeDNSResponse.md)
 - [ActivateStaticReleaseRequest](docs/ActivateStaticReleaseRequest.md)
 - [ActivityLogEntry](docs/ActivityLogEntry.md)
 - [ActivityLogResponse](docs/ActivityLogResponse.md)
 - [AddExternalDomainRequest](docs/AddExternalDomainRequest.md)
 - [AddServerResponse](docs/AddServerResponse.md)
 - [AddStaticNameRequest](docs/AddStaticNameRequest.md)
 - [AddStaticSiteRequest](docs/AddStaticSiteRequest.md)
 - [Address](docs/Address.md)
 - [AddressRequest](docs/AddressRequest.md)
 - [ApiCredential](docs/ApiCredential.md)
 - [ApiCredentialCreated](docs/ApiCredentialCreated.md)
 - [ApplyRouteRequest](docs/ApplyRouteRequest.md)
 - [AttachIPv4Request](docs/AttachIPv4Request.md)
 - [AttachIPv4Response](docs/AttachIPv4Response.md)
 - [AttachIPv6Request](docs/AttachIPv6Request.md)
 - [AttachIPv6Response](docs/AttachIPv6Response.md)
 - [AttachVolume](docs/AttachVolume.md)
 - [AttachVolumeRequest](docs/AttachVolumeRequest.md)
 - [AttachmentRequest](docs/AttachmentRequest.md)
 - [BlankEnum](docs/BlankEnum.md)
 - [BootISO](docs/BootISO.md)
 - [BounceTypeEnum](docs/BounceTypeEnum.md)
 - [Bucket](docs/Bucket.md)
 - [BucketBusy](docs/BucketBusy.md)
 - [BucketCancelResponse](docs/BucketCancelResponse.md)
 - [BucketCreateRequest](docs/BucketCreateRequest.md)
 - [BucketCredentials](docs/BucketCredentials.md)
 - [BucketError](docs/BucketError.md)
 - [BucketResizeRequest](docs/BucketResizeRequest.md)
 - [BucketVisibilityRequest](docs/BucketVisibilityRequest.md)
 - [CLISessionCreateResponse](docs/CLISessionCreateResponse.md)
 - [CLISessionPollResponse](docs/CLISessionPollResponse.md)
 - [CLISessionPollResponseStatusEnum](docs/CLISessionPollResponseStatusEnum.md)
 - [CancelServiceResponse](docs/CancelServiceResponse.md)
 - [CategoryEnum](docs/CategoryEnum.md)
 - [ChangeBillingCycleRequest](docs/ChangeBillingCycleRequest.md)
 - [ChangeBillingCycleResponse](docs/ChangeBillingCycleResponse.md)
 - [ChangeCompanyRequest](docs/ChangeCompanyRequest.md)
 - [ChangeCompanyResponse](docs/ChangeCompanyResponse.md)
 - [ChangePasswordRequest](docs/ChangePasswordRequest.md)
 - [ChangeStaticRevisionsRequest](docs/ChangeStaticRevisionsRequest.md)
 - [CheckAvailabilityRequest](docs/CheckAvailabilityRequest.md)
 - [ClusterAddRequest](docs/ClusterAddRequest.md)
 - [ClusterAddResponse](docs/ClusterAddResponse.md)
 - [ClusterDetail](docs/ClusterDetail.md)
 - [ClusterDetailRequest](docs/ClusterDetailRequest.md)
 - [ClusterEncryption](docs/ClusterEncryption.md)
 - [ClusterEncryptionError](docs/ClusterEncryptionError.md)
 - [ClusterEncryptionOperation](docs/ClusterEncryptionOperation.md)
 - [ClusterEncryptionRefusal](docs/ClusterEncryptionRefusal.md)
 - [ClusterEncryptionRequest](docs/ClusterEncryptionRequest.md)
 - [ClusterEncryptionStatusEnum](docs/ClusterEncryptionStatusEnum.md)
 - [ClusterPackage](docs/ClusterPackage.md)
 - [ClusterType](docs/ClusterType.md)
 - [ClusterTypeEnum](docs/ClusterTypeEnum.md)
 - [Company](docs/Company.md)
 - [CompanyRequest](docs/CompanyRequest.md)
 - [ConnectVMRequest](docs/ConnectVMRequest.md)
 - [ConnectVMResponse](docs/ConnectVMResponse.md)
 - [ConnectedVM](docs/ConnectedVM.md)
 - [ConnectedVMsResponse](docs/ConnectedVMsResponse.md)
 - [ConsoleToken](docs/ConsoleToken.md)
 - [ContactTypeEnum](docs/ContactTypeEnum.md)
 - [ContactsUpdateRequest](docs/ContactsUpdateRequest.md)
 - [ContactsUpdateResponse](docs/ContactsUpdateResponse.md)
 - [CountryEnum](docs/CountryEnum.md)
 - [CreateStaticTokenRequest](docs/CreateStaticTokenRequest.md)
 - [CreatedStaticToken](docs/CreatedStaticToken.md)
 - [CredentialCreateRequest](docs/CredentialCreateRequest.md)
 - [CurrencyEnum](docs/CurrencyEnum.md)
 - [DNSGlue](docs/DNSGlue.md)
 - [DNSGlueRequest](docs/DNSGlueRequest.md)
 - [DNSRecord](docs/DNSRecord.md)
 - [DNSRecordCreateRequest](docs/DNSRecordCreateRequest.md)
 - [DNSRecordCreateTypeEnum](docs/DNSRecordCreateTypeEnum.md)
 - [DNSRecordMutateResponse](docs/DNSRecordMutateResponse.md)
 - [Dashboard](docs/Dashboard.md)
 - [DashboardBilling](docs/DashboardBilling.md)
 - [DashboardResources](docs/DashboardResources.md)
 - [DashboardServer](docs/DashboardServer.md)
 - [DeactivateFreeDNSRequest](docs/DeactivateFreeDNSRequest.md)
 - [DeactivateFreeDNSResponse](docs/DeactivateFreeDNSResponse.md)
 - [DedicatedBusy](docs/DedicatedBusy.md)
 - [DedicatedHardware](docs/DedicatedHardware.md)
 - [DedicatedRDNSRequest](docs/DedicatedRDNSRequest.md)
 - [DedicatedServer](docs/DedicatedServer.md)
 - [DedicatedServerIP](docs/DedicatedServerIP.md)
 - [DedicatedServerStatus](docs/DedicatedServerStatus.md)
 - [DeleteRecordRequest](docs/DeleteRecordRequest.md)
 - [DeleteRecordResponse](docs/DeleteRecordResponse.md)
 - [Department](docs/Department.md)
 - [Deposit](docs/Deposit.md)
 - [DepositCreateRequest](docs/DepositCreateRequest.md)
 - [DepositStatusEnum](docs/DepositStatusEnum.md)
 - [DestroyProtection](docs/DestroyProtection.md)
 - [DestroyProtectionRequest](docs/DestroyProtectionRequest.md)
 - [DestroyProtectionResponse](docs/DestroyProtectionResponse.md)
 - [DetachIPv4Response](docs/DetachIPv4Response.md)
 - [DetachIPv6](docs/DetachIPv6.md)
 - [DetachIPv6Response](docs/DetachIPv6Response.md)
 - [DetachVolume](docs/DetachVolume.md)
 - [DisconnectVMRequest](docs/DisconnectVMRequest.md)
 - [DisconnectVMResponse](docs/DisconnectVMResponse.md)
 - [DnsSourceEnum](docs/DnsSourceEnum.md)
 - [Domain](docs/Domain.md)
 - [DomainAddRequest](docs/DomainAddRequest.md)
 - [DomainAvailability](docs/DomainAvailability.md)
 - [DomainCancelResponse](docs/DomainCancelResponse.md)
 - [DomainCreate](docs/DomainCreate.md)
 - [DomainCreateRequest](docs/DomainCreateRequest.md)
 - [DomainRegistrant](docs/DomainRegistrant.md)
 - [DomainRegistrantRequest](docs/DomainRegistrantRequest.md)
 - [DomainRequest](docs/DomainRequest.md)
 - [EligibleVM](docs/EligibleVM.md)
 - [EligibleVMsResponse](docs/EligibleVMsResponse.md)
 - [EmailHistory](docs/EmailHistory.md)
 - [EmailMessageDetail](docs/EmailMessageDetail.md)
 - [EmailMessageEvent](docs/EmailMessageEvent.md)
 - [EmailMessageList](docs/EmailMessageList.md)
 - [EmailMessageStatusEnum](docs/EmailMessageStatusEnum.md)
 - [EmailMessageSummary](docs/EmailMessageSummary.md)
 - [EmailReputation](docs/EmailReputation.md)
 - [EmailSendFailure](docs/EmailSendFailure.md)
 - [EmailSendResponse](docs/EmailSendResponse.md)
 - [EmailSendResponseStatusEnum](docs/EmailSendResponseStatusEnum.md)
 - [EmailService](docs/EmailService.md)
 - [EmailStats](docs/EmailStats.md)
 - [EncryptionModeEnum](docs/EncryptionModeEnum.md)
 - [EncryptionReasonCodeEnum](docs/EncryptionReasonCodeEnum.md)
 - [ExpiringDomain](docs/ExpiringDomain.md)
 - [ExternalDomain](docs/ExternalDomain.md)
 - [ExternalDomainStatusEnum](docs/ExternalDomainStatusEnum.md)
 - [FeatureUpgradeRequest](docs/FeatureUpgradeRequest.md)
 - [FeatureUpgradeResponse](docs/FeatureUpgradeResponse.md)
 - [FeaturesEnum](docs/FeaturesEnum.md)
 - [FirewallRule](docs/FirewallRule.md)
 - [FirewallRuleDirectionEnum](docs/FirewallRuleDirectionEnum.md)
 - [FirewallRuleRequest](docs/FirewallRuleRequest.md)
 - [FirewallRulesSet](docs/FirewallRulesSet.md)
 - [FirewallRulesSetRequest](docs/FirewallRulesSetRequest.md)
 - [FirewallRulesSetStatusEnum](docs/FirewallRulesSetStatusEnum.md)
 - [FloatingIPAuthorization](docs/FloatingIPAuthorization.md)
 - [FloatingIPAuthorizeRequest](docs/FloatingIPAuthorizeRequest.md)
 - [FloatingIPSummary](docs/FloatingIPSummary.md)
 - [FloatingIPv4](docs/FloatingIPv4.md)
 - [FloatingIPv4AuthorizeResponse](docs/FloatingIPv4AuthorizeResponse.md)
 - [FloatingIPv4CreateRequest](docs/FloatingIPv4CreateRequest.md)
 - [FloatingIPv4UnauthorizeResponse](docs/FloatingIPv4UnauthorizeResponse.md)
 - [FloatingIPv6](docs/FloatingIPv6.md)
 - [FloatingIPv6AuthorizeResponse](docs/FloatingIPv6AuthorizeResponse.md)
 - [FloatingIPv6CreateRequest](docs/FloatingIPv6CreateRequest.md)
 - [FloatingIPv6UnauthorizeResponse](docs/FloatingIPv6UnauthorizeResponse.md)
 - [FormatEnum](docs/FormatEnum.md)
 - [FreeDNSDomain](docs/FreeDNSDomain.md)
 - [FundsBalanceResponse](docs/FundsBalanceResponse.md)
 - [FundsLog](docs/FundsLog.md)
 - [FwPolicyOutEnum](docs/FwPolicyOutEnum.md)
 - [Gateway](docs/Gateway.md)
 - [GatewayApplyError](docs/GatewayApplyError.md)
 - [GatewayBackend](docs/GatewayBackend.md)
 - [GatewayBackendHealthEnum](docs/GatewayBackendHealthEnum.md)
 - [GatewayBackendPool](docs/GatewayBackendPool.md)
 - [GatewayBackendPoolPolicyEnum](docs/GatewayBackendPoolPolicyEnum.md)
 - [GatewayBackendPoolWriteRequest](docs/GatewayBackendPoolWriteRequest.md)
 - [GatewayBackendWriteRequest](docs/GatewayBackendWriteRequest.md)
 - [GatewayConflict](docs/GatewayConflict.md)
 - [GatewayConflictExtra](docs/GatewayConflictExtra.md)
 - [GatewayConntrack](docs/GatewayConntrack.md)
 - [GatewayCreateRequest](docs/GatewayCreateRequest.md)
 - [GatewayDeleteConflict](docs/GatewayDeleteConflict.md)
 - [GatewayDeleteConflictExtra](docs/GatewayDeleteConflictExtra.md)
 - [GatewayDeletePreview](docs/GatewayDeletePreview.md)
 - [GatewayEgressProbe](docs/GatewayEgressProbe.md)
 - [GatewayFirewallDestination](docs/GatewayFirewallDestination.md)
 - [GatewayFirewallDestinationRequest](docs/GatewayFirewallDestinationRequest.md)
 - [GatewayFirewallMoveRequest](docs/GatewayFirewallMoveRequest.md)
 - [GatewayFirewallProtocolEnum](docs/GatewayFirewallProtocolEnum.md)
 - [GatewayFirewallRule](docs/GatewayFirewallRule.md)
 - [GatewayFirewallRuleWriteRequest](docs/GatewayFirewallRuleWriteRequest.md)
 - [GatewayFirewallSource](docs/GatewayFirewallSource.md)
 - [GatewayFirewallSourceRequest](docs/GatewayFirewallSourceRequest.md)
 - [GatewayForward](docs/GatewayForward.md)
 - [GatewayForwardProtocolEnum](docs/GatewayForwardProtocolEnum.md)
 - [GatewayForwardTarget](docs/GatewayForwardTarget.md)
 - [GatewayForwardTargetRequest](docs/GatewayForwardTargetRequest.md)
 - [GatewayForwardWriteRequest](docs/GatewayForwardWriteRequest.md)
 - [GatewayHealthCheck](docs/GatewayHealthCheck.md)
 - [GatewayHealthCheckTypeEnum](docs/GatewayHealthCheckTypeEnum.md)
 - [GatewayHealthCheckWriteRequest](docs/GatewayHealthCheckWriteRequest.md)
 - [GatewayInterface](docs/GatewayInterface.md)
 - [GatewayLBListener](docs/GatewayLBListener.md)
 - [GatewayLBListenerModeEnum](docs/GatewayLBListenerModeEnum.md)
 - [GatewayLBListenerWriteRequest](docs/GatewayLBListenerWriteRequest.md)
 - [GatewayNetwork](docs/GatewayNetwork.md)
 - [GatewayNetworkCreateRequest](docs/GatewayNetworkCreateRequest.md)
 - [GatewayNetworkRoleEnum](docs/GatewayNetworkRoleEnum.md)
 - [GatewayNetworkStateEnum](docs/GatewayNetworkStateEnum.md)
 - [GatewayOperation](docs/GatewayOperation.md)
 - [GatewayOperationKindEnum](docs/GatewayOperationKindEnum.md)
 - [GatewayOperationStatusEnum](docs/GatewayOperationStatusEnum.md)
 - [GatewayPortRange](docs/GatewayPortRange.md)
 - [GatewayPortRangeRequest](docs/GatewayPortRangeRequest.md)
 - [GatewayPreview](docs/GatewayPreview.md)
 - [GatewayPreviewNetwork](docs/GatewayPreviewNetwork.md)
 - [GatewayPreviewServer](docs/GatewayPreviewServer.md)
 - [GatewayReenrollConflict](docs/GatewayReenrollConflict.md)
 - [GatewayReenrollRequest](docs/GatewayReenrollRequest.md)
 - [GatewayRoute](docs/GatewayRoute.md)
 - [GatewayRouteOutcome](docs/GatewayRouteOutcome.md)
 - [GatewayRouteWriteRequest](docs/GatewayRouteWriteRequest.md)
 - [GatewayStateEnum](docs/GatewayStateEnum.md)
 - [GatewayStatus](docs/GatewayStatus.md)
 - [GenerationPackage](docs/GenerationPackage.md)
 - [HTTPRoute](docs/HTTPRoute.md)
 - [HTTPRouteRequest](docs/HTTPRouteRequest.md)
 - [HardwareGeneration](docs/HardwareGeneration.md)
 - [HostingChangePasswordResponse](docs/HostingChangePasswordResponse.md)
 - [HostingChangePasswordUnavailable](docs/HostingChangePasswordUnavailable.md)
 - [HostingLVEPeriod](docs/HostingLVEPeriod.md)
 - [HostingPlanChangeProcessing](docs/HostingPlanChangeProcessing.md)
 - [HostingService](docs/HostingService.md)
 - [HostingUpgradeOption](docs/HostingUpgradeOption.md)
 - [HostingUpgradeOptions](docs/HostingUpgradeOptions.md)
 - [HostingUsage](docs/HostingUsage.md)
 - [HostingUsageMetric](docs/HostingUsageMetric.md)
 - [InboundRoute](docs/InboundRoute.md)
 - [InvoiceDetail](docs/InvoiceDetail.md)
 - [InvoiceList](docs/InvoiceList.md)
 - [InvoiceLocalAmounts](docs/InvoiceLocalAmounts.md)
 - [InvoiceService](docs/InvoiceService.md)
 - [InvoiceStatusEnum](docs/InvoiceStatusEnum.md)
 - [InvoiceTypeEnum](docs/InvoiceTypeEnum.md)
 - [IsoBootRequest](docs/IsoBootRequest.md)
 - [K8sPortForward](docs/K8sPortForward.md)
 - [K8sPortForwardRequest](docs/K8sPortForwardRequest.md)
 - [KubeUpgradeResponse](docs/KubeUpgradeResponse.md)
 - [KubeVersionEnum](docs/KubeVersionEnum.md)
 - [LBFirewallRule](docs/LBFirewallRule.md)
 - [LBFirewallRuleActionEnum](docs/LBFirewallRuleActionEnum.md)
 - [LBFirewallRuleDirectionEnum](docs/LBFirewallRuleDirectionEnum.md)
 - [LBFirewallRuleRequest](docs/LBFirewallRuleRequest.md)
 - [LBReimageAvailabilityEnum](docs/LBReimageAvailabilityEnum.md)
 - [LBReimageOperation](docs/LBReimageOperation.md)
 - [LBReimageOperationStateEnum](docs/LBReimageOperationStateEnum.md)
 - [LBReimageRefused](docs/LBReimageRefused.md)
 - [LBReimageRequest](docs/LBReimageRequest.md)
 - [LBReimageStart](docs/LBReimageStart.md)
 - [LBReimageStarted](docs/LBReimageStarted.md)
 - [LBReimageStatus](docs/LBReimageStatus.md)
 - [LBUpgradeConflictResponse](docs/LBUpgradeConflictResponse.md)
 - [LBUpgradeDispatchResponse](docs/LBUpgradeDispatchResponse.md)
 - [LBUpgradePlanResponse](docs/LBUpgradePlanResponse.md)
 - [LBUpgradeRequest](docs/LBUpgradeRequest.md)
 - [LowBalanceSettingsRequest](docs/LowBalanceSettingsRequest.md)
 - [ModeEnum](docs/ModeEnum.md)
 - [MonitoringEvent](docs/MonitoringEvent.md)
 - [MonitoringEventKindEnum](docs/MonitoringEventKindEnum.md)
 - [MonitoringEventStateEnum](docs/MonitoringEventStateEnum.md)
 - [NameserversUpdateRequest](docs/NameserversUpdateRequest.md)
 - [NameserversUpdateResponse](docs/NameserversUpdateResponse.md)
 - [NodeMetricsResponse](docs/NodeMetricsResponse.md)
 - [NodeOperation](docs/NodeOperation.md)
 - [NodeOperationDeleteRequest](docs/NodeOperationDeleteRequest.md)
 - [NodeOperationKindEnum](docs/NodeOperationKindEnum.md)
 - [NodeOperationRebootRequest](docs/NodeOperationRebootRequest.md)
 - [NodeOperationRetryRequest](docs/NodeOperationRetryRequest.md)
 - [NodeOperationSourceEnum](docs/NodeOperationSourceEnum.md)
 - [NodeOperationStatusEnum](docs/NodeOperationStatusEnum.md)
 - [NodeRRDResponse](docs/NodeRRDResponse.md)
 - [NotificationSettingsResponse](docs/NotificationSettingsResponse.md)
 - [OSImage](docs/OSImage.md)
 - [OpenStaticDeployRequest](docs/OpenStaticDeployRequest.md)
 - [OperationEnum](docs/OperationEnum.md)
 - [PaginatedAPITokenListList](docs/PaginatedAPITokenListList.md)
 - [PaginatedApiCredentialList](docs/PaginatedApiCredentialList.md)
 - [PaginatedClusterDetailList](docs/PaginatedClusterDetailList.md)
 - [PaginatedClusterTypeList](docs/PaginatedClusterTypeList.md)
 - [PaginatedCompanyList](docs/PaginatedCompanyList.md)
 - [PaginatedDNSGlueList](docs/PaginatedDNSGlueList.md)
 - [PaginatedDedicatedServerList](docs/PaginatedDedicatedServerList.md)
 - [PaginatedDepositList](docs/PaginatedDepositList.md)
 - [PaginatedDomainList](docs/PaginatedDomainList.md)
 - [PaginatedDomainRegistrantList](docs/PaginatedDomainRegistrantList.md)
 - [PaginatedEmailHistoryList](docs/PaginatedEmailHistoryList.md)
 - [PaginatedEmailServiceList](docs/PaginatedEmailServiceList.md)
 - [PaginatedFloatingIPAuthorizationList](docs/PaginatedFloatingIPAuthorizationList.md)
 - [PaginatedFloatingIPv4List](docs/PaginatedFloatingIPv4List.md)
 - [PaginatedFloatingIPv6List](docs/PaginatedFloatingIPv6List.md)
 - [PaginatedFundsLogList](docs/PaginatedFundsLogList.md)
 - [PaginatedGatewayBackendList](docs/PaginatedGatewayBackendList.md)
 - [PaginatedGatewayBackendPoolList](docs/PaginatedGatewayBackendPoolList.md)
 - [PaginatedGatewayFirewallRuleList](docs/PaginatedGatewayFirewallRuleList.md)
 - [PaginatedGatewayForwardList](docs/PaginatedGatewayForwardList.md)
 - [PaginatedGatewayLBListenerList](docs/PaginatedGatewayLBListenerList.md)
 - [PaginatedGatewayList](docs/PaginatedGatewayList.md)
 - [PaginatedGatewayNetworkList](docs/PaginatedGatewayNetworkList.md)
 - [PaginatedGatewayOperationList](docs/PaginatedGatewayOperationList.md)
 - [PaginatedGatewayRouteList](docs/PaginatedGatewayRouteList.md)
 - [PaginatedHTTPRouteList](docs/PaginatedHTTPRouteList.md)
 - [PaginatedHostingServiceList](docs/PaginatedHostingServiceList.md)
 - [PaginatedInboundRouteList](docs/PaginatedInboundRouteList.md)
 - [PaginatedInvoiceListList](docs/PaginatedInvoiceListList.md)
 - [PaginatedK8sPortForwardList](docs/PaginatedK8sPortForwardList.md)
 - [PaginatedLBFirewallRuleList](docs/PaginatedLBFirewallRuleList.md)
 - [PaginatedMonitoringEventList](docs/PaginatedMonitoringEventList.md)
 - [PaginatedNodeOperationList](docs/PaginatedNodeOperationList.md)
 - [PaginatedOSImageList](docs/PaginatedOSImageList.md)
 - [PaginatedPoolRemovalJournalList](docs/PaginatedPoolRemovalJournalList.md)
 - [PaginatedPrivateNetworkList](docs/PaginatedPrivateNetworkList.md)
 - [PaginatedPublicIPv4List](docs/PaginatedPublicIPv4List.md)
 - [PaginatedPublicIPv6List](docs/PaginatedPublicIPv6List.md)
 - [PaginatedResourcePoolList](docs/PaginatedResourcePoolList.md)
 - [PaginatedResourcePoolNodeList](docs/PaginatedResourcePoolNodeList.md)
 - [PaginatedSSHKeyList](docs/PaginatedSSHKeyList.md)
 - [PaginatedSandboxAddressList](docs/PaginatedSandboxAddressList.md)
 - [PaginatedSendingDomainList](docs/PaginatedSendingDomainList.md)
 - [PaginatedServerList](docs/PaginatedServerList.md)
 - [PaginatedServerProductList](docs/PaginatedServerProductList.md)
 - [PaginatedServiceListList](docs/PaginatedServiceListList.md)
 - [PaginatedSmtpCredentialList](docs/PaginatedSmtpCredentialList.md)
 - [PaginatedStorageProductList](docs/PaginatedStorageProductList.md)
 - [PaginatedSubscriptionList](docs/PaginatedSubscriptionList.md)
 - [PaginatedSuppressionEntryList](docs/PaginatedSuppressionEntryList.md)
 - [PaginatedTCPRouteList](docs/PaginatedTCPRouteList.md)
 - [PaginatedTLDList](docs/PaginatedTLDList.md)
 - [PaginatedTicketListList](docs/PaginatedTicketListList.md)
 - [PaginatedUDPRouteList](docs/PaginatedUDPRouteList.md)
 - [PatchedClusterDetailRequest](docs/PatchedClusterDetailRequest.md)
 - [PatchedCompanyRequest](docs/PatchedCompanyRequest.md)
 - [PatchedDomainRegistrantRequest](docs/PatchedDomainRegistrantRequest.md)
 - [PatchedDomainRequest](docs/PatchedDomainRequest.md)
 - [PatchedFirewallRuleRequest](docs/PatchedFirewallRuleRequest.md)
 - [PatchedFirewallRulesSetRequest](docs/PatchedFirewallRulesSetRequest.md)
 - [PatchedGatewayBackendPoolWriteRequest](docs/PatchedGatewayBackendPoolWriteRequest.md)
 - [PatchedGatewayBackendWriteRequest](docs/PatchedGatewayBackendWriteRequest.md)
 - [PatchedGatewayFirewallRuleWriteRequest](docs/PatchedGatewayFirewallRuleWriteRequest.md)
 - [PatchedGatewayForwardWriteRequest](docs/PatchedGatewayForwardWriteRequest.md)
 - [PatchedGatewayLBListenerWriteRequest](docs/PatchedGatewayLBListenerWriteRequest.md)
 - [PatchedGatewayNetworkUpdateRequest](docs/PatchedGatewayNetworkUpdateRequest.md)
 - [PatchedGatewayRouteWriteRequest](docs/PatchedGatewayRouteWriteRequest.md)
 - [PatchedGatewayUpdateRequest](docs/PatchedGatewayUpdateRequest.md)
 - [PatchedHTTPRouteRequest](docs/PatchedHTTPRouteRequest.md)
 - [PatchedK8sPortForwardRequest](docs/PatchedK8sPortForwardRequest.md)
 - [PatchedLBFirewallRuleRequest](docs/PatchedLBFirewallRuleRequest.md)
 - [PatchedPrivateNetworkUpdateRequest](docs/PatchedPrivateNetworkUpdateRequest.md)
 - [PatchedProfileRequest](docs/PatchedProfileRequest.md)
 - [PatchedResourcePoolRequest](docs/PatchedResourcePoolRequest.md)
 - [PatchedSSHKeyUpdateRequest](docs/PatchedSSHKeyUpdateRequest.md)
 - [PatchedServerDetailRequest](docs/PatchedServerDetailRequest.md)
 - [PatchedTCPRouteRequest](docs/PatchedTCPRouteRequest.md)
 - [PatchedUDPRouteRequest](docs/PatchedUDPRouteRequest.md)
 - [PatchedUpdateStaticSiteRequest](docs/PatchedUpdateStaticSiteRequest.md)
 - [PatchedVolumeUpdateRequest](docs/PatchedVolumeUpdateRequest.md)
 - [PayWithFundsResponse](docs/PayWithFundsResponse.md)
 - [PoolRemovalItem](docs/PoolRemovalItem.md)
 - [PoolRemovalJournal](docs/PoolRemovalJournal.md)
 - [PoolRemovalJournalKindEnum](docs/PoolRemovalJournalKindEnum.md)
 - [PoolRemovalJournalStatusEnum](docs/PoolRemovalJournalStatusEnum.md)
 - [PowerActionActionEnum](docs/PowerActionActionEnum.md)
 - [PowerActionRequest](docs/PowerActionRequest.md)
 - [PowerActionResponse](docs/PowerActionResponse.md)
 - [PowerManagement](docs/PowerManagement.md)
 - [PowerManagementHostUnavailable](docs/PowerManagementHostUnavailable.md)
 - [PowerManagementRequest](docs/PowerManagementRequest.md)
 - [PowerManagementRequestActionEnum](docs/PowerManagementRequestActionEnum.md)
 - [PrivateNetwork](docs/PrivateNetwork.md)
 - [PrivateNetworkAddHostRequest](docs/PrivateNetworkAddHostRequest.md)
 - [PrivateNetworkRemoveHostRequest](docs/PrivateNetworkRemoveHostRequest.md)
 - [PrivateNetworkRequest](docs/PrivateNetworkRequest.md)
 - [PrivateNetworkUpdateRequest](docs/PrivateNetworkUpdateRequest.md)
 - [Profile](docs/Profile.md)
 - [ProfileRequest](docs/ProfileRequest.md)
 - [ProtocolEnum](docs/ProtocolEnum.md)
 - [PublicIPv4](docs/PublicIPv4.md)
 - [PublicIPv6](docs/PublicIPv6.md)
 - [PublicInterface](docs/PublicInterface.md)
 - [PublicInterfaceRequest](docs/PublicInterfaceRequest.md)
 - [RDNSUpdateResponse](docs/RDNSUpdateResponse.md)
 - [ReasonEnum](docs/ReasonEnum.md)
 - [RefusalEnum](docs/RefusalEnum.md)
 - [ReinstallRequest](docs/ReinstallRequest.md)
 - [ReinstallResponse](docs/ReinstallResponse.md)
 - [RemoveExternalDomainRequest](docs/RemoveExternalDomainRequest.md)
 - [RemoveExternalDomainResponse](docs/RemoveExternalDomainResponse.md)
 - [RemoveServerResponse](docs/RemoveServerResponse.md)
 - [RenewDomainRequest](docs/RenewDomainRequest.md)
 - [RenewDomainResponse](docs/RenewDomainResponse.md)
 - [RescueEnterQueued](docs/RescueEnterQueued.md)
 - [RescueExitQueued](docs/RescueExitQueued.md)
 - [ResourceBilling](docs/ResourceBilling.md)
 - [ResourceBillingProfile](docs/ResourceBillingProfile.md)
 - [ResourcePool](docs/ResourcePool.md)
 - [ResourcePoolAddRequest](docs/ResourcePoolAddRequest.md)
 - [ResourcePoolAddResponse](docs/ResourcePoolAddResponse.md)
 - [ResourcePoolDeleteRequest](docs/ResourcePoolDeleteRequest.md)
 - [ResourcePoolNode](docs/ResourcePoolNode.md)
 - [ResourcePoolRequest](docs/ResourcePoolRequest.md)
 - [ResourceStatusEnum](docs/ResourceStatusEnum.md)
 - [RetryProvision](docs/RetryProvision.md)
 - [ReverseDNS](docs/ReverseDNS.md)
 - [ReverseDNSRequest](docs/ReverseDNSRequest.md)
 - [RouteConfigEnum](docs/RouteConfigEnum.md)
 - [RoutePowerEnum](docs/RoutePowerEnum.md)
 - [RouteStatus](docs/RouteStatus.md)
 - [SSHKey](docs/SSHKey.md)
 - [SSHKeyRequest](docs/SSHKeyRequest.md)
 - [SSHKeyUpdateRequest](docs/SSHKeyUpdateRequest.md)
 - [SandboxAddress](docs/SandboxAddress.md)
 - [SandboxAddressRequest](docs/SandboxAddressRequest.md)
 - [ScopeEnum](docs/ScopeEnum.md)
 - [SendRequest](docs/SendRequest.md)
 - [SendingDomain](docs/SendingDomain.md)
 - [SendingDomainStatusEnum](docs/SendingDomainStatusEnum.md)
 - [SentMessage](docs/SentMessage.md)
 - [SentMessageStatusEnum](docs/SentMessageStatusEnum.md)
 - [Server](docs/Server.md)
 - [ServerAddRequest](docs/ServerAddRequest.md)
 - [ServerAddResponse](docs/ServerAddResponse.md)
 - [ServerDetachIPv4Response](docs/ServerDetachIPv4Response.md)
 - [ServerDetail](docs/ServerDetail.md)
 - [ServerDetailRequest](docs/ServerDetailRequest.md)
 - [ServerGenerationResponse](docs/ServerGenerationResponse.md)
 - [ServerGenerationUpgradeRequest](docs/ServerGenerationUpgradeRequest.md)
 - [ServerMonitoring](docs/ServerMonitoring.md)
 - [ServerMonitoringRequest](docs/ServerMonitoringRequest.md)
 - [ServerNetworks](docs/ServerNetworks.md)
 - [ServerPrivateInterface](docs/ServerPrivateInterface.md)
 - [ServerProduct](docs/ServerProduct.md)
 - [ServerProductUpgradeRequest](docs/ServerProductUpgradeRequest.md)
 - [ServerPublicInterface](docs/ServerPublicInterface.md)
 - [ServerPublicNetwork](docs/ServerPublicNetwork.md)
 - [ServerRoute](docs/ServerRoute.md)
 - [ServerTrafficResponse](docs/ServerTrafficResponse.md)
 - [ServerUpgradeResponse](docs/ServerUpgradeResponse.md)
 - [ServerUsageResponse](docs/ServerUsageResponse.md)
 - [Service](docs/Service.md)
 - [ServiceCompany](docs/ServiceCompany.md)
 - [ServiceHostingStatus](docs/ServiceHostingStatus.md)
 - [ServiceList](docs/ServiceList.md)
 - [ServiceStatusEnum](docs/ServiceStatusEnum.md)
 - [SmtpCredential](docs/SmtpCredential.md)
 - [SmtpCredentialCreated](docs/SmtpCredentialCreated.md)
 - [Snapshot](docs/Snapshot.md)
 - [SnapshotCreateQueued](docs/SnapshotCreateQueued.md)
 - [SnapshotCreateRequest](docs/SnapshotCreateRequest.md)
 - [SnapshotDeleteQueued](docs/SnapshotDeleteQueued.md)
 - [SnapshotRollbackQueued](docs/SnapshotRollbackQueued.md)
 - [SourceEnum](docs/SourceEnum.md)
 - [SpaEnum](docs/SpaEnum.md)
 - [StaticAPIError](docs/StaticAPIError.md)
 - [StaticBadRequest](docs/StaticBadRequest.md)
 - [StaticDeploy](docs/StaticDeploy.md)
 - [StaticDeployError](docs/StaticDeployError.md)
 - [StaticHostingStatus](docs/StaticHostingStatus.md)
 - [StaticInventory](docs/StaticInventory.md)
 - [StaticName](docs/StaticName.md)
 - [StaticNameList](docs/StaticNameList.md)
 - [StaticRelease](docs/StaticRelease.md)
 - [StaticReleaseList](docs/StaticReleaseList.md)
 - [StaticRevisions](docs/StaticRevisions.md)
 - [StaticSite](docs/StaticSite.md)
 - [StaticSiteList](docs/StaticSiteList.md)
 - [StaticTicket](docs/StaticTicket.md)
 - [StaticToken](docs/StaticToken.md)
 - [StaticTokenList](docs/StaticTokenList.md)
 - [StatsDay](docs/StatsDay.md)
 - [StatsTotals](docs/StatsTotals.md)
 - [StorageProduct](docs/StorageProduct.md)
 - [SubscribeRequest](docs/SubscribeRequest.md)
 - [Subscription](docs/Subscription.md)
 - [SubscriptionStatusEnum](docs/SubscriptionStatusEnum.md)
 - [SuppressionAddRequest](docs/SuppressionAddRequest.md)
 - [SuppressionEntry](docs/SuppressionEntry.md)
 - [TCPRoute](docs/TCPRoute.md)
 - [TCPRouteRequest](docs/TCPRouteRequest.md)
 - [TLD](docs/TLD.md)
 - [TLDCatalog](docs/TLDCatalog.md)
 - [TalosUpgradeResponse](docs/TalosUpgradeResponse.md)
 - [ThresholdTypeEnum](docs/ThresholdTypeEnum.md)
 - [TicketCloseResponse](docs/TicketCloseResponse.md)
 - [TicketCreatePriorityEnum](docs/TicketCreatePriorityEnum.md)
 - [TicketCreateRequest](docs/TicketCreateRequest.md)
 - [TicketDetail](docs/TicketDetail.md)
 - [TicketList](docs/TicketList.md)
 - [TicketMessage](docs/TicketMessage.md)
 - [TicketPriorityEnum](docs/TicketPriorityEnum.md)
 - [TicketReopenResponse](docs/TicketReopenResponse.md)
 - [TicketReplyRequest](docs/TicketReplyRequest.md)
 - [TicketReplyResponse](docs/TicketReplyResponse.md)
 - [TicketStatusEnum](docs/TicketStatusEnum.md)
 - [TierEnum](docs/TierEnum.md)
 - [ToggleAutoPaymentResponse](docs/ToggleAutoPaymentResponse.md)
 - [ToggleCloudVMAccessRequest](docs/ToggleCloudVMAccessRequest.md)
 - [ToggleCloudVMAccessResponse](docs/ToggleCloudVMAccessResponse.md)
 - [TransferRoDomainRequest](docs/TransferRoDomainRequest.md)
 - [TransferRoDomainResponse](docs/TransferRoDomainResponse.md)
 - [UDPRoute](docs/UDPRoute.md)
 - [UDPRouteRequest](docs/UDPRouteRequest.md)
 - [VersionEnum](docs/VersionEnum.md)
 - [Volume](docs/Volume.md)
 - [VolumeBusy](docs/VolumeBusy.md)
 - [VolumeRequest](docs/VolumeRequest.md)
 - [VolumeUpdateRequest](docs/VolumeUpdateRequest.md)


<a id="documentation-for-authorization"></a>
## Documentation For Authorization


Authentication schemes defined for the API:
<a id="cookieAuth"></a>
### cookieAuth

- **Type**: API key
- **API key parameter name**: sessionid
- **Location**: 

<a id="emailApiKey"></a>
### emailApiKey

- **Type**: Bearer authentication (phme_<key>)

<a id="tokenAuth"></a>
### tokenAuth

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header

