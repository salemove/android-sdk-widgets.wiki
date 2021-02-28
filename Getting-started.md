# Getting started
## Credentials
Before we move on to the actual integration make sure you have the following credentials:
* **Api token**
* **App token**
* **Site id**  

Contact your success manager if you need help with retriving this credentials.

## Glia hub setup
Make sure you have the following information from the Glia hub:
* The **region** in which your app will be located.
* The Widget SDK is using queues for engaging with operators. You will require a **queue id** in order for the SDK to start engagement flow.

## Additional requirements
* You will also need to provide a **context url**, which will provide the operator with some information regarding the visitors context on the moment of engagement request (Usually your application's main site id, i.e. www.glia.com)
* Your company name. It is displayed in Widgets UI. For example if the company name is Glia, then the connecting view will look like this:

[[images/getting_started_connecting.png]]

# Android integration
## Add Glia Widgets as a gradle dependency
Coming soon...

## Application
Firstly you must initialize the `GliaWidgets` class.
The API token, APP token, site ID and region are required for SDK setup:
```java
public class Application extends android.app.Application {

    @Override
    public void onCreate() {
        super.onCreate();
        GliaWidgets.onAppCreate(this);

        GliaWidgetsConfig gliaConfig = new GliaWidgetsConfig.Builder()
                .setApiToken("apiToken")
                .setAppToken("appToken")
                .setSiteId("siteId")
                .setRegion("region")
                .setContext(getApplicationContext())
                .build();

        GliaWidgets.init(gliaConfig);
    }

```

## Launching the chat
After that you can launch the chat by starting the `ChatActivity` via an intent.
```java
    Intent intent = new Intent(requireContext(), ChatActivity.class);
    intent.putExtra(GliaWidgets.COMPANY_NAME, "My awesome company");
    intent.putExtra(GliaWidgets.QUEUE_ID, "queue_id";
    intent.putExtra(GliaWidgets.CONTEXT_URL, "www.google.com");
    startActivity(intent);
```
You should now see the screen with engagement flow, which will automatically try to connect to the Glia Hub, where operator can accept the incoming engagement request from you.
