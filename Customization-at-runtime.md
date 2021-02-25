# Customization at runtime
The sdk also provides a way to customize any views during runtime. The possibilities are not as vast as during build time.
## Getting started
If all the setup has been completed succesfully (available in the Getting Started guide), then in order to query for an engagement with an operator you would start a new ChatActivity via an intent. Example:\
`Intent intent = new Intent(requireContext(), ChatActivity.class);`\
`intent.putExtra(GliaWidgets.COMPANY_NAME, "My awesome company");`\
`intent.putExtra(GliaWidgets.QUEUE_ID, "queue_id";`\
`intent.putExtra(GliaWidgets.CONTEXT_URL, "www.google.com");`\
`startActivity(intent);`

This would start a ChatActivity which will either appear with default appearance or have the style values you provided during build time with `attrs`. 

## Creating a UiTheme
In order to add any values to the sdk during runtime you need to create a `UiTheme.UiThemeBuilder.class`. The class allows overriding a lot of the available properties. Example:

`UiTheme.UiThemeBuilder builder = new UiTheme.UiThemeBuilder();`\
`builder.setBaseLightColor(R.color.color_grey);`\
`builder.setBaseDarkColor(R.color.color_blue);`

You can add as many values as you want. The available values are listed here:

`public static class UiThemeBuilder {`\
        `private String appBarTitle;`\
`private @ColorRes`\
`Integer brandPrimaryColor;`\
`private @ColorRes`\
`Integer baseLightColor;`\
`private @ColorRes`\
`Integer baseDarkColor;`\
`private @ColorRes`\
`Integer baseNormalColor;`\
`private @ColorRes`\
`Integer baseShadeColor;`\
`private @ColorRes`\
`Integer systemAgentBubbleColor;`\
`private @FontRes`\
`Integer fontRes;`\
`private @ColorRes`\
`Integer systemNegativeColor;`\
`private @DrawableRes`\
`Integer iconAppBarBack;`\
`private @DrawableRes`\
`Integer iconLeaveQueue;`\
`private @DrawableRes`\
`Integer iconSendMessage;`\
`private @DrawableRes`\
`Integer iconChatAudioUpgrade;`\
`private @DrawableRes`\
`Integer iconUpgradeAudioDialog;`\
`private @DrawableRes`\
`Integer iconCallAudioOn;`\
`private @DrawableRes`\
`Integer iconChatVideoUpgrade;`\
`private @DrawableRes`\
`Integer iconUpgradeVideoDialog;`\
`private @DrawableRes`\
`Integer iconCallVideoOn;`\
`private @DrawableRes`\
`Integer iconCallAudioOff;`\
`private @DrawableRes`\
`Integer iconCallVideoOff;`\
`private @DrawableRes`\
`Integer iconCallChat;`\
`private @DrawableRes`\
`Integer iconCallSpeakerOn;`\
`private @DrawableRes`\
`Integer iconCallSpeakerOff;`\
`private @DrawableRes`\
`Integer iconCallMinimize;`\
`private @DrawableRes`\
`Integer iconPlaceholder;`

Once you have added all the values you need call: `builder.build()` to create an `UiTheme` class from the builder.

`UiTheme uitheme = builder.build();`

## Using the UiTheme
And then finally add it to your `intent` bundle by using the `GliaWidgets.UI_THEME` as a bundle key.\
`intent.putExtra(GliaWidgets.UI_THEME, uiTheme);`

## Putting it all together
So for the above explanations your code should look like this:

`UiTheme.UiThemeBuilder builder = new UiTheme.UiThemeBuilder();`\
`builder.setBaseLightColor(R.color.color_grey);`\
`builder.setBaseDarkColor(R.color.color_blue);`\
`UiTheme uitheme = builder.build();`\
`Intent intent = new Intent(requireContext(), ChatActivity.class);`\
`intent.putExtra(GliaWidgets.COMPANY_NAME, "My awesome company");`\
`intent.putExtra(GliaWidgets.QUEUE_ID, "queue_id";`\
`intent.putExtra(GliaWidgets.CONTEXT_URL, "www.google.com");`\
`intent.putExtra(GliaWidgets.UI_THEME, uiTheme);`\
`startActivity(intent);`

And produce a result that looks like this:

[[images/customization_runtime.png]]
