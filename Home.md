LocaleHelper library provides methods that can be used to switch your app's locales.
## How to implement
To apply the LocaleHelper library follow the steps below
### Create locales array resource
Example:<br/>
`<string-array name="locales">`<br/>
`<item>system</item>`<br/>
`<item>en</item>`<br/>
`<item>it</item>`<br/>
    `</string-array>`
### Attach locale helper to your main activity
Override **`attachBaseContext(Context base)`** method with the code below<br/><br/>
`@Override`<br/>
     `protected void attachBaseContext(Context base) {`<br/>
`LocaleHelper.loadLocales(R.array.locales, base, "locale_override");`<br/>
        `super.attachBaseContext(LocaleHelper.onAttach(base));`<br/>
    `}`<br/>

Available parameter for **`loadLocales`** see [here](https://github.com/aliceapps/LocaleHelper/wiki/LoadLocales-methods).
### Set up a preference
In your `preferences.xml` add `ListPreference` with the list of available locales, **`R.array.locales`** (from example above) must be preference values.<br/>
In your Preference fragment implement **`SharedPreferences.OnSharedPreferenceChangeListener`** and override **`onSharedPreferenceChanged`** method.<br/>
Add a code like this to `onSharedPreferenceChanged `method:<br/><br/>
`if (key.equals("locale_override"))`<br/>
 `requireActivity().recreate();`<br/>

## How to install the library
Add the JitPack repository to your root build.gradle file<br/>
`allprojects {`<br/>
`repositories {`<br/>
`...`<br/>
`maven { url 'https://jitpack.io' }`<br/>
`}`<br/>
`}`<br/>

Add the dependency<br/>
`dependencies {`<br/>
`implementation 'com.github.aliceapps:LocaleHelper:Tag'`<br/>
`}`
