# SDK UI Flows

### Description
With Ballerine's Web & Mobile SDK Flows you can generate custom-made, branded flows to collect KYC/KYB documents and user information.
The SDK UI is embeddable inside existing apps or deployed as a web app.

<img src="https://blrn-staging-assets.s3.eu-central-1.amazonaws.com/phones.png">

**Web SDK Benefits:**
* Pre-made KYC/KYB **Templates and UI Packs**.
* **Customizable UI** and flow to fit your desired experience and brand.
* **Vendor agnostic**, use different vendors in the backend.
* **Multi-platform support** (Desktop, mobile web, mobile native).
* Edges cases and **long-tail devices covered and tested**.
* Lightweight and performant, built with Svelte (**less than 50kb gzipped**).

Live examples:
[KYC 1](https://simple-kyc-demo.ballerine.app/), [KYC 2](https://simple-kyc-demo.ballerine.app/), [KYB](https://simple-kyc-demo.ballerine.app/)

Playground:
[jsfiddle](https://jsfiddle.net/ballerine/7d0g53xn)

Getting started
[Click here](#getting-started-with-sdks-flows)

___

<details><summary>Some examples of what you can do with it</summary>
	
-  Create a custom flow you can use with any identity verification vendor.
-  Create a custom flow that your customers can receive in an SMS.
-  Create different types of flows for different types of customers.
- And more...

</details>


# Case management (soon Open Source)


### Description
Give your operating team Ballerine’s case management dashboard so they can approve or reject users, initiate workflows for document re-upload or escalate cases to others in the company. 

* A case management dashboard to approve, reject or classify users manually.
* Create workflows operators can trigger from the interface.
* Optimize manual work by customizing the layouts and information presented.
* Use as a standalone tool or embed in your existing dashboard.

<br/>

> *We are working on releasing our case management dashboard as Open-Source. Join our mailing list in the button below to get an update once it's out.*	
> <a href="https://www.ballerine.io/mailing-list" title="Ballerine - Request Access">
> <br/>
> <br/>
 >   <img width="160px" src="https://blrn-staging-assets.s3.eu-central-1.amazonaws.com/email-updates.png" alt="Ballerine's Early Access">
</a>


<br/>

<img src="https://blrn-imgs.s3.eu-central-1.amazonaws.com/github/dashboard.png">

___

# Workflow builder & Rule engine (WIP)


### Description
Customize your identity and risk workflows in code or with a low-code platform non-technical staff can play with.

* Test out different vendors to optimize conversion and costs.
* Utilize data sources and tools contributed by Ballerine or the community.
* Visualize complex flows to provide observability of how things work to the rest of the company.

<br/>

> *Our rule engine is still in development. Join our mailing list in the button below to get an update once it's out.*	
> <a href="https://www.ballerine.io/mailing-list" title="Ballerine - Request Access">
> <br/>
> <br/>
 >   <img width="160px" src="https://blrn-staging-assets.s3.eu-central-1.amazonaws.com/email-updates.png" alt="Ballerine's Early Access">
</a>


<br/>


<img src="https://blrn-staging-assets.s3.eu-central-1.amazonaws.com/rule%20engine.png">


<br/>


# Getting Started with SDK's Flows
#### Installation

<ins>CDN:</ins>

Add this code to your index.html header

```html
<script
  async
  src="https://cdn.ballerine.io/1.1.22/ballerine-sdk.umd.min.js"
  integrity="sha384-cHxaE8mk7COVrdyKoDw4cdPC6PLoMItItHZ+LwA18bDaiWJLxV2f2zyVf6Q9Vtww"
  crossorigin="anonymous"
  type="module"
></script>
```
<ins>Package Managers:</ins>
```javascript
# NPM
npm install --save @ballerine/web-sdk
# Yarn
yarn add @ballerine/web-sdk
# PNPM
pnpm add @ballerine/web-sdk
```

#### Flows API
| Config Parameter | Type | Description|
| - | - | - |
| `uiConfig` | [FlowsUIConfig](#ui-configuration) |Initilazing flows, preloading needed assets and ui packs|
| `endUserInfo` | [EndUserInfo]()| Use data like ID, name etc.. |
| `backendConfig`  | [FlowsBackendConfig](#backend-configuration) |Backend endpoint the flows should interact with|
| `translations` | [FlowsTranslations](#translations) | Change the config after init function|


#### Embedded Flows
CDN:
Add this code to your index.html header
```javascript
// 1. Add script (see installtion)
// 2. Initialize SDK & flows (see configuration)
BallerineSDK.flows.init({...}).then(() => {
	console.log('flows ready');
	// 3. Mount selected flow on an element
	BallerineSDK.flows.mount('flow-host-element', 'my-kyc-flow', {});
});
// 4. Listen to finish event (see events)
BallerineSDK.flows.on('finish', doSomethingFn)
```
[example folder]()

Package Manager:
```javascript
import { flows as ballerineFlows } from '@ballerine/web-sdk';

await ballerineFlows.init({...}).then(() => console.log('flows ready'));
// 3. Mount selected flow on an element
ballerineFlows.mount('flow-host-element', 'my-kyc-flow', {});
// 4. Listen to finish event (see events)
ballerineFlows.on('finish', doSomethingFn)
```
[example folder]()
	
#### Standalone/Iframe Flows
Code example:
```html
<script
  src="https://cdn.ballerine.io/1.1.22/ballerine-sdk.umd.min.js"
  integrity="sha384-cHxaE8mk7COVrdyKoDw4cdPC6PLoMItItHZ+LwA18bDaiWJLxV2f2zyVf6Q9Vtww"
  crossorigin="anonymous"
  type="module"
></script>
<script>
	const initConfig = {
		"flows": { "my-kyc-flow": {
		    "steps": [
			{"name": "welcome", "id": "welcome" },
			{ "name": "document-selection", "id": "document-selection",
			    "documentOptions": ["id_card", "drivers_license", "passport"]},
			{ "name": "document-photo", "id": "identity-document-shot" },
			{ "name": "check-document", "id": "identity-document-user-check" },
			{ "name": "document-photo-back-start", "id": "document-photo-back-start"},
			{ "name": "selfie", "id": "selfie"},
			{ "name": "check-selfie", "id": "check-selfie" },
			{ "name": "loading", "id": "custom-loader" }
		    ]}
		}
	}
	BallerineSDK.flows.init(initConfig).then(() => {
		BallerineSDK.flows.mount('flow-host-element', 'my-kyc-flow', {});
	});	
}
</script>
```

#### Native Mobile apps

All of the native functionalities happen inside Ballerine's native SDKs (Android & iOS Cameras, Sim checks, Fraud checks) while the representation layer is still a web app (inside a native webview).

This way we can enjoy both worlds:
* Web UI: Flexible UI that can be changed instantly from the server (no app deployments or store submissions). 
* Native APIs: Native camera, deep behavioral analysis, ekyc and more...

See Android and iOS repositories for guidance:

[Android SDK](https://github.com/ballerine-io/ballerine-android-sdk) | [iOS SDK](https://github.com/ballerine-io/ballerine-ios-sdk)

___
### Customization

Customize the UI, the flow's steps, and the backend.

<img src="https://blrn-staging-assets.s3.eu-central-1.amazonaws.com/flow.png">

#### Flows Configuration
Flow Initialization:
 ```
 BallerineSDK.flows.init([CONFIG])
 ```

| Config Parameter | Type | Description|
| - | - | - |
| `uiConfig` | [FlowsUIConfig](#ui-configuration) |Initilazing flows, preloading needed assets and ui packs|
| `endUserInfo` | [EndUserInfo]()| Use data like ID, name etc.. |
| `backendConfig`  | [FlowsBackendConfig](#backend-configuration) |Backend endpoint the flows should interact with|
| `translations` | [FlowsTranslations](#translations) | Change the config after init function|

Running a flow:
 ```
BallerineSDK.flows.mount(elementId, 'my-flow', [CONFIG]);
// or
BallerineSDK.flows.openModal('my-flow', [CONFIG]);
 ```
	
| Config Parameter | Type | Description|
| - | - | - |
| `callbacks` | [FlowsCallbacksConfig](#flowscallbacksconfig) |An object contaning callback methods (see below)|

##### FlowsCallbacksConfig:
| Config Parameter | Type | Description|
| - | - | - |
| `onFlowComplete` | IFlowCompletePayload |User completed the flow|
| `onFlowExit` | IFlowExitPayload |User quits the flow (back button on the first page or pressed close buttons)|
| `onFlowError` | IFlowErrorPayload |Unexpected errors|
| `onFlowNavigationUpdate` | IFlowNavigationUpdatePayload |User moved between steps|
___
#### UI Configuration
**Flows UI can be configured in three levels:**
1. Theme and theme styles

| Config Parameter | Type | Description|
| - | - | - |
| `uiPack` | `string` - Name or URL |UI Pack is a complete bundles of styles, assets and translations|
| `theme.general` | FlowsGeneralTheme |General colors, paddings, fonts..|

2. General components styles (**overrides theme**)

| Config Parameter | Type | Description|
| - | - | - |
| `theme.layout` | FlowsGeneralTheme |Global layout CSS
| `theme.paragraph` | FlowsGeneralTheme |Global paragraph  CSS
| `theme.button` | FlowsGeneralTheme |Global button  CSS
... See more

3. Speceifc step component style (**overrides theme & general component style**)

| Config Parameter | Type | Description|
| - | - | - |
| `theme.flows['FlowName'].step` | ICSSProperties | Step includes style object and styles for each element
... See more

As the level is lower it will override the upper ones
___
#### Translations

| Config Parameter | Type | Description|
| - | - | - |
| `remoteUrl` | `string (URL)` | Get a full translation json from remote url
| `overrides` | `Record<string, string>` |Overide default translations or remote translations

___
#### Backend Configuration

| Config Parameter | Type | Description|
| - | - | - |
| `baseUrl` | `string (URL)` | Backend base URL
| `auth` | BEAuthConfig | Auth method and Authorization header
| `endpoints` | BEEndpoints | List of endpoints for each action
-----