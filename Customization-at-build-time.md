# Customization at build time
Reminder! Everything is optional and the sdk works without doing any customization at all, only do the next steps if you would like custom appearance for your chat views.
## Setting things up
The widgets sdk Activities are limited to use `Theme.MaterialComponents.DayNight.NoActionBar` as main theme so there will be some steps required in order to get everything to work.

First of all you need to find the file where your application main theme is located and add this piece of code under the application theme:

`<style name="Application.Glia.Activity.Style" parent="Theme.MaterialComponents.DayNight.NoActionBar">`\
`</style>`

Then if you would like to customise the look of the chat views you will need to create a new style which inherits from `"Application.Glia.Chat"`.

`<style name="Theme.GliaAndroidSdkWidgetsExample.Chat" parent="Application.Glia.Chat">`\
`</style>`

Next, in `Application.Glia.Activity.Style` reference that style by using the `gliaChatStyle` `attr`.

`<style name="Application.Glia.Activity.Style" parent="Theme.MaterialComponents.DayNight.NoActionBar">`\
    **`<item name="gliaChatStyle">@style/Theme.GliaAndroidSdkWidgetsExample.Chat</item>`**\
`</style>`

Now the widgets sdk knows to look to the style you referenced for any customizations you might want.

Create 1 more style which will be the style which holds all customizations you require. This style will need to inherit from `"ThemeOverlay.Glia.Chat"`.\
Example:

`<style name="ThemeOverlay.GliaAndroidSDKWidgetsExample.Chat" parent="ThemeOverlay.Glia.Chat">`\
`</style>`

Create a `materialThemeOverlay` item in the `gliaChatStyle` referenced style, which will hold all the customizations. Like so:\
`<style name="Theme.GliaAndroidSdkWidgetsExample.Chat" parent="Application.Glia.Chat">`\
    **`<item name="materialThemeOverlay">@style/ThemeOverlay.GliaAndroidSDKWidgetsExample.Chat</item>`**\
`</style>`

Great! You are now all set up to start adding customization items into the `materialThemeOverlay` referenced style.

## Customization example
By default the chat view will look like this:

[[images/customization_chat_default.png]]

Let's start with a simple example to show some options available through the sdk. We will change the `gliaPrimaryBrandColor` and `gliaIconAppBarBack` `attr` values. So the `materialThemeOverlay` referenced style would look something like this:

`<style name="ThemeOVerlay.GliaAndroidSDKWidgetsExample.Chat" parent="ThemeOverlay.Glia.Chat">`\
    **`<item name="gliaBrandPrimaryColor">@color/color_red</item>`**\
    **`<item name="gliaIconAppBarBack">@drawable/ic_baseline_volume_off</item>`**\
`</style>`

If you have done everything correctly to this point the chat should look something like this:

[[images/customization_materialthemeoverlay_example_1.png]]

## All available attributes
### Colors
`gliaBrandPrimaryColor`\
`gliaBaseDarkColor`\
`gliaBaseLightColor`\
`gliaBaseNormalColor`\
`gliaBaseShadeColor`\
`gliaSystemAgentBubbleColor`\
`gliaSystemNegativeColor`
### Icons
`gliaIconAppBarBack`\
`gliaIconLeaveQueue`\
`gliaIconSendMessage`\
`gliaIconChatAudioUpgrade`\
`gliaIconUpgradeAudioDialog`\
`gliaIconCallAudioOn`\
`gliaIconChatVideoUpgrade`\
`gliaIconUpgradeVideoDialog`\
`gliaIconCallVideoOn`\
`gliaIconCallAudioOff`\
`gliaIconCallVideoOff`\
`gliaIconCallChat`\
`gliaIconCallSpeakerOn`\
`gliaIconCallSpeakerOff`\
`gliaIconCallMinimize`\
`gliaIconPlaceholder`
### Typography
`textAppearanceHeadline1`\
`textAppearanceHeadline2`\
`textAppearanceHeadline3`\
`textAppearanceCaption`\
`textAppearanceBody1`\
`textAppearanceSubtitle2`\
`fontFamily`