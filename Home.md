LocaleHelper library provides methods that can be used to switch your app's locales.
## How to implement
To apply the LocaleHelper library follow the steps below
### Create locales array resource
### Attach locale helper to your main activity
Override `attachBaseContext(Context base)` method with the code below<br/><br/>
`@Override`<br/>
     `protected void attachBaseContext(Context base) {`<br/>
        `super.attachBaseContext(LocaleHelper.onAttach(base));`<br/>
    `}`<br/>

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
