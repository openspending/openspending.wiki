_TODO: Will this live here or in the CMS?_

OpenSpending is an open source project, even though the main site is operated as a platform of which there is only one instance. We accept patches both to the core site and to any of the various applications built on top of the core site. 

If you want to contribute to OS, there are three distinct areas you can engage in: 

* Contributing to the **core software**, a Python-based data management system. This most likely means that you will work on our database or the API that builds on top of it. If you want to find out more, check out [the system documentation](http://docs.openspending.org/en/latest/).

* Contribute to the **front-end and visualizations component**, openspendingjs. Unlike the core, [openspendingjs](https://github.com/openspending/openspendingjs) is written entirely in JavaScript and contains all of the visualizations, data browsers and other tools included in OpenSpending. It is important to know that you can easily make changes to openspendingjs without installing the OpenSpending core software: in [your settings on OpenSpending.org](http://openspending.org/settings), you can set a local prefix which OS will try to download all its scripts from.

* Contribute to a satellite site or start your own. Satellite sites are web sites like [Where Does My Money Go?](http://wheredoesmymoneygo.org/) which use OpenSpending script code and the OpenSpending API, while running on a separate domain and with a separate site. We're using satellite sites to tell stories and visualize data that relates to a specific country in a way that the core platform could not. 
