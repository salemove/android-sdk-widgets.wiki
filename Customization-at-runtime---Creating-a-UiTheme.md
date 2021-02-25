# Creating a UiTheme
In order to add any values to the sdk during runtime you need to create a `UiTheme.UiThemeBuilder.class`. The class allows overriding a lot of the available properties. Example:

`UiTheme.UiThemeBuilder builder = new UiTheme.UiThemeBuilder();`\
`builder.setBaseLightColor(R.color.color_grey);`\
`builder.setBaseDarkColor(R.color.color_blue);`

The available values are listed here:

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