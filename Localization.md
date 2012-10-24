## Localization (l10n) in RubyCAS-Server

Localization in RubyCAS-Server is implemented using [r18n](https://github.com/ai/r18n).

Check https://github.com/rubycas/rubycas-server/tree/master/locales for an up-to-date list of all available localizations. The server should auto-detect the user's preferred language based on headers submitted by their browser. 

Many of the included localizations are machine translated, so the quality of the translation probably isn't very good.  If you would like to submit corrections or additional translations please see:

[[How To Contribue Translations]]


### Thanks

Thanks to Antono Vasiljev for implementing much of the original localization code in RubyCAS-Server and to [Robert Mitwicki](https://github.com/mitfik) for migrating to r18n.