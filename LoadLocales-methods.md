There are 4 LoadLocales methods you can use to load your locales.

### loadLocales(String[] selectedLocales, String preferenceName)
Parameters:
* **selectedLocales** - array of available locales, like [en, ru, it]
* **preferenceName** - name of the preference where you want to store current locale value

### loadLocales(String[] selectedLocales, String preferenceName, String defaultLocale)
Parameters:
* **selectedLocales** - array of available locales, like [en, ru, it]
* **preferenceName** - name of the preference where you want to store current locale value
* **defaultLocale** - you can specify which locale must be default. If you don't specify it the default locale will be the system locale if it's presented in the **selectedLocales** array. For example, if phone's locale is _**fr**_, but in **selectedLocales** we have only _**en,ru,it**_ values - the default locale will be _**en**_.

### loadLocales(int resourceId, @NonNull Context context, String preferenceName)
Parameters:
* **resourceId** - id of string-array resource with available locales
* **context** - base context
* **preferenceName** - name of the preference where you want to store current locale value

### loadLocales(int resourceId, @NonNull Context context, String preferenceName, String defaultLocale)
Parameters:
* **resourceId** - id of string-array resource with available locales
* **context** - base context
* **preferenceName** - name of the preference where you want to store current locale value
* **defaultLocale** - you can specify which locale must be default. If you don't specify it the default locale will be the system locale if it's presented in the **resourceId** string-array. For example, if phone's locale is _**fr**_, but in **resourceId** we have only _**en,ru,it**_ values - the default locale will be _**en**_.