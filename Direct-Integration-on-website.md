# Before Starting

This section only applies to publishers insert VMFive's ad tag in their website HTML code statically. If you served ad tag through your own custom ad server or loaded VMFive's ad tag dynamically, please check the guideline in the Custom Ad Service section.

# Choose Format

- [Native Video](#native-video)
- [Top Video](#top-video)
- [Interstitial](#interstitial)
- [Impressive](#impressive)
- [Vertical Video](#vertical-video)

## Native Video
    (need image)

Please put the sample code below in the position you want to show it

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

## Interstitial

### Pop-up Interstitial

### Embedded Interstitial

## Impressive

## Vertical Video