# Embedding the chat view
To use the sdk's functionalities to the fullest it is recommended that you use the ChatActivity to initiate chat requests with operators. This way things such as the chat head functionality and moving on to a call are handled for you. However should you want to embed the chat in any of your existing views then refer to this section.

## Adding the view into a layout
Create a layout file and add the following view into the layout:

`<com.glia.widgets.chat.ChatView`\
    `android:layout_width="match_parent"`\
    `android:id="@+id/chat_view"`\
    `android:layout_height="match_parent"/>`

### Optional overriding view attributes in the layout
The `ChatView` provides a number of attributes which can be overriden in the layout. They are:
`appBarTitle`\
`brandPrimaryColor`\
`baseDarkColor`\
`baseLightColor`\
`baseNormalColor`\
`baseShadeColor`\
`systemAgentBubbleColor`\
`systemNegativeColor`\
`android`\
`iconAppBarBack`\
`iconLeaveQueue`\
`iconSendMessage`\
`iconChatAudioUpgrade`\
`iconUpgradeAudioDialog`\
`iconCallAudioOn`\
`iconChatVideoUpgrade`\
`iconUpgradeVideoDialog`\
`iconCallVideoOn`\
`iconCallAudioOff`\
`iconCallVideoOff`\
`iconCallChat`\
`iconCallSpeakerOn`\
`iconCallSpeakerOff`\
`iconCallMinimize`\
`iconPlaceholder`

And you can use them by adding them into the view's tags. For example:
`<com.glia.widgets.chat.ChatView`\
`    android:layout_width="match_parent"`\
`    app:brandPrimaryColor="@color/color_black"`\
`    android:fontFamily="@font/delius"`\
`    android:id="@+id/chat_view"`\
`    android:layout_height="match_parent"/>`

Will produce the following result:

[[images/embedding_customization_layout.png]]

## Starting the chat
After you have succesfully added the view into your layout file. You will have to start the chat in order for the view to become visible and start queueing for engagement.

`public class ChatFragment extends Fragment {`\
    `private ChatView chatView;`\
    `@Nullable`\
    `@Override`\
    `public View onCreateView(@NonNull LayoutInflater inflater,`\
        `@Nullable ViewGroup container,`\
        `@Nullable Bundle savedInstanceState) {`\
        `return inflater.inflate(R.layout.my_own_personal_layout, container, false);`\
    `}`

    `@Override`\
    `public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {`\
        `super.onViewCreated(view, savedInstanceState);`\
        `chatView = view.findViewById(R.id.chat_view);`\
        **`chatView.startEmbeddedChat("My Company name, "queue_id", "www.my-context-url.com");`**\
    `}`\
`}`

## Setting the ChatView theme

Please refer to the [Creating a UiTheme](https://github.com/salemove/android-sdk-widgets/wiki/Creating-a-UiTheme "Creating a UiTheme") guide on how to create a UiTheme.
Once you have created a UiTheme you can set it on your view:
`public class ChatFragment extends Fragment {`\
    `private ChatView chatView;`\
    `@Nullable`\
    `@Override`\
    `public View onCreateView(@NonNull LayoutInflater inflater,`\
        `@Nullable ViewGroup container,`\
        `@Nullable Bundle savedInstanceState) {`\
        `return inflater.inflate(R.layout.my_own_personal_layout, container, false);`\
    `}`

    `@Override`\
    `public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {`\
        `super.onViewCreated(view, savedInstanceState);`\
        **`UiTheme.UiThemeBuilder builder = new UiTheme.UiThemeBuilder();`**\
        **`builder.setBaseLightColor(R.color.color_grey);`**\
        **`builder.setBaseDarkColor(R.color.color_blue);`**\
        **`UiTheme theme = builder.build();`**\
        `chatView = view.findViewById(R.id.chat_view);`\
        **`chatView.setTheme(theme);`**\
        `chatView.startEmbeddedChat("My Company name, "queue_id", "www.my-context-url.com");`\
    `}`\
`}`

## Forwarding lifecycle callbacks
Continuing with the code in the previous section, we also have to handle some necessary lifecycle callbacks.
### onResume
    `@Override`\
    `public void onResume() {`\
        `chatView.onResume();`\
        `super.onResume();`\
    `}`

### onDestroy (in case of activities)
    `@Override`
    `protected void onDestroy() {`\
        `chatView.onDestroyView();`\
        `super.onDestroy();`\
    `}`

### onDestroyView (in case of fragments)
    `@Override`\
    `public void onDestroyView() {`\
        `chatView.onDestroyView();`\
        `super.onDestroyView;`\
    `}`
### onRequestPermissionsResult
    `@Override`\
    `public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {`\
        `super.onRequestPermissionsResult(requestCode, permissions, grantResults);`\
        `GliaWidgets.onRequestPermissionsResult(requestCode, permissions, grantResults);`\
    `}`

### onBackPressed
    `@Override`\
    `public void onBackPressed() {`\
        `chatView.backPressed();`\
        `super.onBackPressed();`\
    `}`

## Event listeners
If you would like to receive callbacks as to when the view wants to fire any sort of logic that you can choose to handle in a custom way then you can add a listener to one of the view's callbacks.
### OnBackClickedListener
The event is fired whenever the back navigation icon on the app bar is clicked.

    `ChatView.OnBackClickedListener onBackClickedListener = () -> {`\
        `finish();`\
    `};`\
    `chatView.setOnBackClickedListener(onBackClickedListener);`

### OnEndListener
This event is fired whenever the chat is about to be ended. For example when the "END" button is clicked on the app bar to end the engagement.

    `ChatView.OnEndListener onEndListener = () -> {`\
        `finish();`\
    `};`\
    `chatView.setOnEndListener(onEndListener);`

### OnNavigateToCallListener
This event is fired when the chat would like for the application to navigate to a Glia Media Engagement with an operator.

    `ChatView.OnNavigateToCallListener onNavigateToCallListener =`\
        `(String lastTypedText, UiTheme theme) -> {`\
            `yourMethodToNavigateToCall(lastTypedText, theme);`\
            `chatView.navigateToCallSuccess();`\
        `};`\
    `chatView.setOnNavigateToCallListener(onNavigateToCallListener);`

Callback Parameters:\
`String lastTypedText` - The last unsent text that was available in the chat.\
`UiTheme theme` - The final theme of the view `ChatView`. Already has all the build time and runtime parameters set to produce the final UiTheme that was rendered to the user.\

### OnBubbleListener
The event is fired when the sdk wants to make the chat head bubble visible or invisible.

    `ChatView.OnBubbleListener onBubbleListener = new ChatView.OnBubbleListener() {`\
        `@Override`\
        `public void call(`\
            `UiTheme theme,`\
            `String lastTypedText,`\
            `String operatorProfileImgUrl,`\
            `String returnDestination`\
        `) {`\
            \
        `}`\
    `};`\
    `chatView.setOnBubbleListener(onBubbleListener);`

Callback parameters:\
`UiTheme theme` - The final theme of the view `ChatView`. Already has all the build time and runtime parameters set to produce the final UiTheme that was rendered to the user.\
`String lastTypedText` - The last unsent text that was available in the chat.\
`String operatorProfileImgUrl` - The url of the operator's profile image. Could be used to show the chat head bubble with the operator's image.\
`String returnDestination` - Can be either `null`, `GliaWidgets.CHAT_ACTIVITY` or `GliaWidgets.CALL_ACTIVITY`. Used to let the integrator know where they should have the chat head return the user to when clicked.
