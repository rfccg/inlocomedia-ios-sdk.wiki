Native ads are advertisements that allow you to customize it according the look and feel of your application.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

In general, native ads have a combination of the following elements:

* **Title** (UILabel class)
* **Description** (UILabel class)
* **Highlight text** (UILabel class)
* **Icon** (UBEWebImageView class)
* **Content image** (UBEWebImageView class)
* **Button** (UIButton class)

There are 2 predefined types of Native Ad: Small, Large.

  * **UBEAdTypeNativeAdSmall**
  * **UBEAdTypeNativeAdLarge**
    
Each type disposes the elements in a different way.
The default xib (the one used on AdSamples) file contains the necessary data for the view to be shown. You are free to rearrange the elements position, change color, text, or any visual attribute that you like. A valid xib will at least the **Title** and one of the **Image**(Content or Icon).

> **You should not change any element view class.**

## Complete Ads Bundle
You need the bundle above for the images and xib that the each advertisement you use. You can **[download][complete_bundle]** the complete bundle for all ads, or just each of them individually (on the links bellow). It contains the nib file for each ad style and some images as the default style.

## Native Small Bundle
####[Download here] [native_small_bundle]
![native_small_guideline]

## Native Large Bundle
####[Download here] [native_large_bundle]
![native_large_guideline]

(Contact-us if you want to choose this style: hi@ubee.in)

## Quick usage:

Download the [NativeLarge][native_large_bundle] bundle above (For the Example), extract the zip file, and drag the folder to your project to import the xib and dependencies.

```objective-c
- (void)viewDidLoad
{
    UBEAdView *nativeAdView = [[UBEAdView alloc] initWithNativeAdType:UBEAdTypeNativeAdSmall andNibName:@"NativeLarge"];
    [nativeAdView loadAd];    
    [self.view addSubview:nativeAdView];

    //Add auto-layout if necessary
    adView.translatesAutoresizingMaskIntoConstraints = NO;
    [self.view addConstraints:[NSLayoutConstraint constraintsWithVisualFormat:@"H:|[adView]|"
                                                                      options:0
                                                                      metrics:nil
                                                                        views:views]];
    [self.view addConstraint:[NSLayoutConstraint constraintWithItem:adView
                                                          attribute:NSLayoutAttributeHeight
                                                          relatedBy:0
                                                             toItem:self.view
                                                          attribute:NSLayoutAttributeHeight
                                                         multiplier:0.6
                                                           constant:0]];
} 
```
 
### Listening to the view delegate methods

```objective-c
@interface ViewController () <UBEAdViewDelegate> //Delegate to listen to the callback methods
@end

@implementation ViewController

- (void)viewDidLoad
{
    UBEAdView *nativeAdView = [[UBEAdView alloc] initWithNativeAdType:UBEAdTypeNativeAdSmall andNibName:@"NativeLarge"];
    [nativeAdView setDelegate:self];
    [nativeAdView loadAd];
    [self.view addSubview:nativeAdView];
}

- (void)ubeAdViewDidReceiveAd:(UBEAdView *)adView 
{
    //Called when the view has received an advertisement and will load the image
}

- (void)ubeAdView:(UBEAdView *)adView didFailToReceiveAdWithError:(UBEError *)error 
{
    //Called when the ad request has failed.
}

- (BOOL)ubeAdViewWillPerformClick:(UBEAdView *)adView 
{
    //This will be called after the view is clicked and before the click action is performed

    return YES; //Returns YES if you allow the click action to be performed, NO otherwise.
}

@end
```
---
Using Interface Builder
==

You can load the advertisements using only the Interface Builder.
For that, you must put a UIView on your storyboard/xib file, set it's custom class to UBEAdView and set the required User Defined Runtime Attributes: adTypeKey and the nibName. You can also set the loadOnAwake property, which makes the AdView load automatically when it gets on the screen.

####Important Attributes when Using Interface Builder

  adTypeKey: Key for setting the ad type directly on the Interface Builder
  loadOnAwake: If true, the view will load itself on the view 'awakeFromNib' method
  nibName: The name of the .xib file that contains the layout for the Native Ad

####AdTypeKeys

Since the AdViewType is an enum, and using numbers to represent each type would be hard to use, we have the AdTypeKey to set the AdType in the Interface Builder.

  * UBEAdTypeNativeAdSmall: adTypeKey = **native_small**
  * UBEAdTypeNativeAdLarge: adTypeKey = **native_large**

> Remember to set the UIView size for the expected xib size, or use auto-layout correctly.

##Example

[![xib_native_ad_with_interface_builder_example]][xib_native_ad_with_interface_builder_example]
[![native_ad_xib_example]][native_ad_xib_example]

<Links>

[complete_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/UbeeAdsCompleteBundle.zip
[native_small_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/UbeeNativeAdSmallBundle.zip
[native_large_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/UbeeNativeAdLageBundle.zip

[native_small_guideline]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_small_guideline.png
[native_large_guideline]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_large_guideline.jpeg

[xib_native_ad_with_interface_builder_example]:https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_interface_build_example.png
[native_ad_xib_example]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_xib_example.png