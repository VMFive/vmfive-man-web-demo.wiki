# Getting Started

This section only applies to publishers insert VMFive's ad tag in their website HTML code statically. If you served ad tag through your own custom ad server or loaded VMFive's ad tag dynamically, please check the guideline in the [Custom Ad Service](Custom-Ad-Service) section.

Currently, VMFive haven't opened dashboard to let publishers generate their own ad tag. Please choose the formats you want to integrate and try the sample codes on your side. If there's no problem with the sample integration, please contact VMFive's BD to get your own ad tags.

# Supported Format

- [Native Video](#native-video)
- [Top Video](#top-video)
- [Interstitial](#interstitial)
- [Impressive](#impressive)
- [Vertical Video](#vertical-video)

## Native Video
[[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/home/demo_native.png]]


Please put the ad tag below in the position you want to show it

    <script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
    <script>
    window.onVM5AdSDKReady = function() {
    VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab', testMode: true });
    };
    </script>
    <script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
    <vmfive-ad-unit placement-id="59771821098e61b339cc72be" ad-type='video-native'></vmfive-ad-unit>

Demo page (mobile only): [Native Video Demo](http://ads.vmfive.com/demos/simple.html) 

## Top Video

[[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/home/demo_top.png]]

Please put the sample code below on the top of your site:

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab', testMode: true });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="59780352098e61b339cc7417" ad-type='video-top'></vmfive-ad-unit>
```

Demo page (mobile only): [Top Video Demo](http://ads.vmfive.com/demos/simple-top.html)

## Interstitial

[[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/home/demo_interstitial.png]]

VMFived Ads provide 2 different interstitial integration heres. If you have your own custom close button and interstitial frame, please choose and put [Embedded Interstitial](#embedded-interstitial) in your frame. On the other hand, [Pop-up Interstitial](#pop-out-interstitial) will help you to show interstitial automatically with close botton.

### Pop-out Interstitial

You could put the sample code below on any position inside the HTML body:

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="5978077c098e61b339cc741a" ad-type='video-interstitial'></vmfive-ad-unit>
```

Demo page (mobile only): [Pop-out Interstitial](http://ads.vmfive.com/demos/simple-interstitial.html)

### Embedded Interstitial

Please place the sample code below inside your own interstitial frame:

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="5978077c098e61b339cc741a" ad-type='video-interstitial-embedded'></vmfive-ad-unit>
```

Demo page (mobile only): [Embedded Interstitial](http://ads.vmfive.com/demos/simple-interstitial-embedded.html)

## Impressive

[[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/home/demo_impressive.png]]

Please put the sample code below in the position you want to show it:

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="59780790098e61b339cc741c" ad-type='video-impressive'></vmfive-ad-unit>
```

Demo page (mobile only): [Impressive](http://ads.vmfive.com/demos/simple-impressive.html)

## Vertical Video

[[https://github.com/VMFive/vmfive-man-web-demo/blob/gh-pages/images/guideimages/home/demo_portrait_video.png]]

VMFived Ads provide 2 different vertical video integrations here. If you have your own custom close button and interstitial frame, please choose and put [Embedded Vertical Video](#embedded-vertical-video) in your frame. On the other hand, [Pop-up Vertical Video](#pop-out-vertical-video) will help you to show interstitial automatically with close botton.

### Pop-out Vertical Video

You could put the sample code below on any position inside the HTML body:

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="597807a2098e61b339cc741e" ad-type='portraitvideo-interstitial'></vmfive-ad-unit>
```

Demo page (mobile only): [Pop-out Vertical Video](http://ads.vmfive.com/demos/simple-portrait-interstitial.html)

### Embedded Vertical Video

Please place the sample code below inside your own interstitial frame:

```
<script id="vm5ad-js-sdk" src="https://vawpro.vm5apis.com/man.js" data-mode="fast"></script>
<script>
window.onVM5AdSDKReady = function() {
VM5AdSDK.init({ appKey: '58217ac44c41a3f21d1264ab' });
};
</script>
<script src="https://man.vm5apis.com/dist/adn-web-sdk.js"></script>
<vmfive-ad-unit placement-id="597807a2098e61b339cc741e" ad-type='portraitvideo-interstitial-embedded'></vmfive-ad-unit>
```

Demo page (mobile only): [Embedded Vertical Video]()