# Getting Started

This section will introduce how to served VMFive Ads through DoubleClick for Publisher(DFP). 



- [How to use DFP to serve VMFive Ads](#how-to-use-dfp-to-serve-vmfive-ads)
  - [Create AdUnit](#create-adunit)
    - [Get Ad Slot ID](#get-ad-slot-id)
  - [Deliver VMFive Ads](#deliver-vmfive-ads)
- [Supported Format](#supported-format)



# How to use DFP to serve VMFive Ads



## Create AdUnit

1. Sign in DFP and go to **Inventory** page

   ​

2. Choose **New ad unit** and select ad unit's level

   ​

3. Input the **Code (Unique ID)** you want and filled the optional field you need

   ​

4. Choose default size provided by DFP or input your own custom size if it was not in the list

   ​

5. **Save**

   ​

6. Click **Generate Tags** to get your Google Publisher Tag (GPT)

   ​

7. ​

### Get Ad Slot ID

Currently, we have to use some special ways to support specific formats. To integrate those formats, you have to set your Ad Slot IDs of Ad Units in VMFive's DFP creative code.

You could find Ad Slot IDs on your site or in the GPT generator

1. On your site, you could find the Ad Slot ID int the integrated GPT code

   ​

2. In Ad Unit's GPT generator, you could find the Ad Slot ID in GPT code

### How to complete Ad Tag with your Ad Slot ID

In some specific formats, we have to filled **slotIds** with the Ad Slot IDs of the Ad Units you want to target.



## Deliver VMFive Ads

1. Sign in DFP and go to **Delivery** page

   ​

2. Click New Order

   ​

3. Input **Order Name** you want and choose (or create) an **Advertiser**

   ​

4. Input the name of **Line Item**

   ​

5. Select **Inventory Sizes** (You could input custom size here, such as **300x200**)

   ​

6. Set your delivery type, start time, end time, price, etc

   ​

7. Add specific Ad Unit you want to target in **Add Targeting**
   ​

8. Click **Save**



# Supported Formats

- [Native Video](#native-video)
- [Top Video](#top-video)
- [Interstitial](#interstitial)
- [Impressive](#impressive)
- [Vertical Video](#vertical-video)

## Native Video

Place the sample code below in third-party creative and enable **Served Into SafeFrame**

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="59771821098e61b339cc72be" ad-type='video-native' width=%%WIDTH%% height=%%HEIGHT%% click-url=%%CLICK_URL_UNESC%%></vmfive-ad-unit>
```

## Top Video

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="59780352098e61b339cc7417" ad-type='video-top' width=%%WIDTH%% height=%%HEIGHT%% click-url=%%CLICK_URL_UNESC%%></vmfive-ad-unit>
```

## Interstitial

### Pop-out Interstitial

Place the JavaScript tag below on your site in the head or body section. **(Do not use async load or document write if you decided to put in the HTML body section.)**

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp"></script>
```

Before putting the sample code below into DFP Creative. Please follow the instructions in [How to complete ad tag with your Ad Slot ID] first to complete this Ad Tag.

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp-creative"></script>
<script>
window.onVM5AdDFPCreativeReady = function() {
VM5AdDFP.register({
appKey: '58217ac44c41a3f21d1264ab',
placementId: '5978077c098e61b339cc741a',
adType: 'video-interstitial',
clickUrl: '%%CLICK_URL_UNESC%%',
width: %%WIDTH%%,
height: %%HEIGHT%%,
slotIds: ['Place_slotId_from_DFP']
});
};
</script>
```

### Embedded Interstitial

```
 <script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
 <script>
 window.onVM5AdSDKReady = function() {
 VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
 };
 </script>
 <script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
 <vmfive-ad-unit placement-id="5978077c098e61b339cc741a" ad-type='video-interstitial-embedded' width=%%WIDTH%% height=%%HEIGHT%% click-url=%%CLICK_URL_UNESC%%></vmfive-ad-unit>
```

## Impressive

Place the JavaScript tag below on your site in the head or body section. **(Do not use async load or document write if you decided to put in the HTML body section.)**

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp"></script>
```

Before putting the sample code below into DFP Creative. Please follow the instructions in [How to complete ad tag with your Ad Slot ID] first to complete this Ad Tag.

```
 <script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp-creative"></script>
 <script>
 window.onVM5AdDFPCreativeReady = function() {
 VM5AdDFP.register({
 appKey: '58217ac44c41a3f21d1264ab',
 placementId: '59780790098e61b339cc741c',
 adType: 'video-impressive',
 clickUrl: '%%CLICK_URL_UNESC%%',
 width: %%WIDTH%%,
 height: %%HEIGHT%%,
 slotIds: ['Place_slotId_from_DFP']
 });
 };
 </script>
```

## Vertical Video

### Pop-out Vertical Video

Place the JavaScript tag below on your site in the head or body section. **(Do not use async load or document write if you decided to put in the HTML body section.)**

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp"></script>
```

Before putting the sample code below into DFP Creative. Please follow the instructions in [How to complete ad tag with your Ad Slot ID] first to complete this Ad Tag.

```
 <script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp-creative"></script>
 <script>
 window.onVM5AdDFPCreativeReady = function() {
 VM5AdDFP.register({
 appKey: '58217ac44c41a3f21d1264ab',
 placementId: '597807a2098e61b339cc741e',
 adType: 'portraitvideo-interstitial',
 clickUrl: '%%CLICK_URL_UNESC%%',
 width: %%WIDTH%%,
 height: %%HEIGHT%%,
 slotIds: ['Place_slotId_from_DFP']
 });
 };
 </script>
```

### Embedded Vertical Video

```
 <script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
 <script>
 window.onVM5AdSDKReady = function() {
 VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
 };
 </script>
 <script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
 <vmfive-ad-unit placement-id="597807a2098e61b339cc741e" ad-type='portraitvideo-interstitial-embedded' width=%%WIDTH%% height=%%HEIGHT%% click-url=%%CLICK_URL_UNESC%%></vmfive-ad-unit>
```



