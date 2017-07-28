# Getting Started

This section will introduce how to served VMFive Ads through DoubleClick for Publisher(DFP). 

- [Supported Formats](#supported-formats)
- [How to use DFP to serve VMFive Ads](#how-to-use-dfp-to-serve-vmfive-ads)
  - [Create AdUnit](#create-adunit)
  - [Deliver VMFive Ads](#deliver-vmfive-ads)
- [Get Ad Slot ID](#get-ad-slot-id)
- [How to complete Ad Tag with your Ad Slot ID](#how-to-complete-ad-tag-with-your-ad-slot-id)
  - [Multiple Ad Slot IDs](#multiple-ad-slot-ids)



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

Place the sample code below in third-party creative and enable **Served Into SafeFrame**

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

Place the JavaScript tag below on your site in the head or body section. **(Do not use async load or document write if you decided to place it in the HTML body element.)**

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp"></script>
```

Before putting the sample code below into DFP Creative. Please follow the instructions in [Get Ad Slot ID](#get-ad-slot-id) and [How to complete ad tag with your Ad Slot ID](#how-to-complete-ad-tag-with-your-ad-slot-id) first to complete this Ad Tag.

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

Place the JavaScript tag below on your site in the head or body section. **(Do not use async load or document write if you decided to place it in the HTML body element.)**

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="dfp"></script>
```

Before putting the sample code below into DFP Creative. Please follow the instructions in [Get Ad Slot ID](#get-ad-slot-id) and [How to complete ad tag with your Ad Slot ID](#how-to-complete-ad-tag-with-your-ad-slot-id) first to complete this Ad Tag.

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

Before putting the sample code below into DFP Creative. Please follow the instructions in [Get Ad Slot ID](#get-ad-slot-id) and [How to complete ad tag with your Ad Slot ID](#how-to-complete-ad-tag-with-your-ad-slot-id) first to complete this Ad Tag.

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



# How to use DFP to serve VMFive Ads



## Create AdUnit

1. Sign in DFP and go to **Inventory** page

2. Choose **New ad unit** and select ad unit's level

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_1.png]]

3. Input the **Code (Unique ID)** you want and filled other optional fields you need

4. Choose default size provided by DFP or input your own custom size if it was not in the list

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_2.png]]

5. **Save**

6. Click **Generate Tags** to get your Google Publisher Tag (GPT)

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_3.png]]

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_4.png]]

7. Enable **Enable single request** and **Collapse empty divs**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_5.png]]

8. Get your **GPT code**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adunit_6.png]]

## Deliver VMFive Ads

1. Sign in DFP and go to **Delivery** page

2. Choose Order from left menu and click **New Order**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_1.png]]

3. Input **Order Name** you want and choose (or create) an **Advertiser**

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_2.png]]

4. Input the **Name of Line Item** and start setting your line item

5. Select **Inventory Sizes** (You could input custom size here, such as **300x200**)

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_3.png]]

6. Set your **Delivery Type**, **Start Time**, **End Time**, **Price**, etc

   You could also check the reference from DFP to set your line item :[Create a line item](https://support.google.com/dfp_premium/answer/82236?hl=en)

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_4.png]]

7. Add specific Ad Unit you want to target in **Add Targeting**
   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_5.png]]

8. Click **Save**

9. Enter **Creatives** from left menu

10. Click **Add Creative** and choose an **Advertiser**

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_6.png]]

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_7.png]]

11. Choose **Third party**

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_8.png]]

12. Place VMFive ad tag in the **Code Snippet**

13. Select **Target ad unit size** of AdUnit you want to target **(Warning! Target ad unit size could not be changed once you save it!)**

14. Make sure **Serve into a SafeFrame** is enable

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_9.png]]

15. Click **Save**

16. Click **Add Line Items**

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_10.png]]

17. Select **Line Items** you want to associate

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_11.png]]

    [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/deliver_12.png]]

18. Back to your Order and **approve** it. (Sometimes you also have to **active** your Line Item if it was inactive)

19. Take a coffee and wait it for 30~60 minutes to start delivery



### Get Ad Slot ID

Currently, we have to use some special ways to support specific formats. To integrate those formats, you have to set your Ad Slot IDs of Ad Units in VMFive's DFP creative code.

You could find Ad Slot IDs on your site or in the GPT generator

1. On your site, you could find the Ad Slot ID int the integrated GPT code

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adslot_1.png]]

2. In Ad Unit's GPT generator, you could find the Ad Slot ID in GPT code

   [[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/dfp/adslot_2.png]]

### How to complete Ad Tag with your Ad Slot ID

In some specific formats, we have to filled **slotIds** with the Ad Slot IDs of the Ad Units you want to target. Take sample code form [Impressive](#impressive) as example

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

For example, if your **Ad Slot ID** is `hello-my-ad-slot` , and then you have to insert it into `slotIds` array from the code above:

```
...
slotIds: ['hello-my-ad-slot']
...
```

Complete code will look like the code snippet below:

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
 slotIds: ['hello-my-ad-slot']
 });
 };
 </script>
```



### Multiple Ad Slot IDs

In some special situations, you will have to deliver creatives to many different Ad Units, and then you could place multiple Ad Slot IDs into the `slotIds` array:

```
...
slotIds: ['hello-my-ad-slot', 'hello-my-ad-slot2', 'hello-my-ad-slot3']
...
```

The complete code will be like:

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
 slotIds: ['hello-my-ad-slot', 'hello-my-ad-slot2', 'hello-my-ad-slot3']
 });
 };
 </script>
```