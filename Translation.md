Making a translation
--------------------

In order to translate OpenSpending, please follow the following steps: 

1. Create an account on [Transifex](http://www.transifex.net)
2. Email info [at] openspending.org with your Transifex Username and ask to be added to the group for your language of translation. 
3. Proceed to the following [link](https://www.transifex.net/projects/p/openspending/resource/openspendinguipot/)
4. Click 'Add a translation' and follow the instructions on-screen. 
5. With each new release of the code, you may need to update your translation, to make sure all the new text fragments introduced are reflected...
6. When you are finished with a translation, drop us an email to info [at] openspending.org or the developers mailing list and we will include it into our next release. 

Development workflow
--------------------

* OpenSpending uses Babel to generate and export Translations. The basic commands are: 
 * `python setup.py extract_messages` will traverse the code base and extract strings into a global PO file. 
 * `python setup.py update_catalog` will re-generate locale specific .po files from the global file. 
 * `python setup.py compile_catalog` compiles .po files into binary .mo objects.
* The coordination of translation efforts run via Transifex. To use transifex most easily, [install their `tx` command line utility](http://help.transifex.com/features/client/) and walk through the setup process.
 * `tx push` will sync a new global .po file to Transifex and update all the localizations present there. 
 * `tx pull -a` downloads translated .po data from Transifex. You will then need to compile and commit the changed files. 
* As of now, we do not have a method for JavaScript i18n, which mainly affects the query builder. See #450.

