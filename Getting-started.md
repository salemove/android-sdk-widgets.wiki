# Getting started
## Credentials
Before we move on to the actual integration make sure you have the following credentials:
* **Api token**
* **App token**
* **Site id**

## Glia hub setup
Make sure you have the following information from the Glia hub:
* The **region** in which your app will be located.
* The sdk will require using queues, where 1 or more operators can accept engagements with customers. You will require a **queue id** in order for the app to understand in which queue you will be located.

## Additional requirements
* You will also need to provide a **context url**, which will provide the operator with some context regarding the context of what url you are accessing the engagement from (Usually your application's main site id, i.e. www.glia.com)
* Your company name. Used to specify what company the user is trying to reach in the UI. For example if the company name is Glia, then the connecting view will look like:

[[images/getting_started_connecting.png]]

# Android integration
## How to import?
Widgets-SDK is accessible via maven

You can see all the available versions [here](https://repo1.maven.org/maven2/com/glia/android-widgets/)
Example on how to import widgets-sdk version 1.6.6 into your project [here](https://search.maven.org/artifact/com.glia/android-widgets/1.6.6/aar)

All information can be found under 

## Application
Firstly you must initialize the GliaWidgets class.
The api token, app token, site id and region will need to be added into your app's Application class like so:
` public class Application extends android.app.Application {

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

Next you need to find the file where your application main theme is located (usually called **themes.xml**) and add this piece of code under the application theme:

`<style name="Application.Glia.Activity.Style" parent="Theme.MaterialComponents.DayNight.NoActionBar" />`

This way widgets sdk will be able to access all the mandatory properties from Your Application theme that are required by the library.

## Launching the chat 
After that you can launch the chat by starting the ChatActivity via an intent.

    `Intent intent = new Intent(requireContext(), ChatActivity.class);`\
    `intent.putExtra(GliaWidgets.COMPANY_NAME, "My awesome company");`\
    `intent.putExtra(GliaWidgets.QUEUE_ID, "queue_id";`\
    `intent.putExtra(GliaWidgets.CONTEXT_URL, "www.google.com");`\
    `startActivity(intent);`

You should now see the chat, which will automatically try to connect to the Glia hub, where and operator can accept an incoming engagement request from you. 
