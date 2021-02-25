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

Please refer to the [Creating a UiTheme](https://github.com/salemove/android-sdk-widgets/wiki/Creating-a-UiTheme "Creating a UiTheme") guide on how to create a UiTheme.

## Using the UiTheme
Once you have an UiTheme, then you can add it to your `intent` bundle by using the `GliaWidgets.UI_THEME` as a bundle key.\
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
