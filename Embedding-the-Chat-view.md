# Embedding the chat view
To use the sdk's functionalities to the fullest it is recommended that you use the ChatActivity to initiate chat requests with operators. This way things such as the chat head functionality and moving on to a call are handled for you. However should you want to embed the chat in any of your existing views then refer to this section.

## Adding the view into a layout
Create a layout file and add the following view into the layout:

`<com.glia.widgets.chat.ChatView`\
`    android:layout_width="match_parent"`\
`    android:id="@+id/chat_view"`\
`    android:layout_height="match_parent"/>`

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

## Setting the ChatView theme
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
        `chatView.setTheme(theme);`\
    `}`\
`}`\
