_TODO: Will this live here or in the CMS?_

Welcome to the OpenSpending project! Like any open source project, we appreciate any type of contributions, so please join our discussions on the [developer mailing list](http://lists.okfn.org/mailman/listinfo/openspending-dev), ideally by introducing yourself with a short message. Also come and hang out in the #openspending room on FreeNode IRC.

OpenSpending is operated as a platform of which there is only one instance that can be freely used by everyone. We're hoping for contributions both to the core site, but especially for applications built on top of the platform.

**Note:** When you dive into OpenSpending, the mix of fiscal and technical nerdiness that many of our projects have may strike you as fairly impenetrable. Please don't get scared, our mailing lists are always available to answer your questions (and may have already - check the archives!). Almost nobody understands both the technical and political aspects of this, so we always need to work as a team :) 

If you want to contribute to OS, there are a few distinct areas you can engage in. This page will not document the user-facing aspects, such as contributing budgetary or spending data or engaging in our blog and mailing lists, but focus on the more technical components.

Tell a story
------------

OpenSpending is more than just a place where you can upload some data to generate a few pretty visualizations. The best use of the platform is to tell a story about how government spends money - whether this is on a news site, your own blog or on a dedicated domain. OpenSpending can serve both through the existing visualization and data exploration tools (see below), but also as an API to build new story apps with. 

Make your own satellite site
----------------------------

Contribute to a **satellite site** or start your own. Satellite sites are web sites like [Where Does My Money Go?](http://wheredoesmymoneygo.org/) which use OpenSpending script code and the OpenSpending API, while running on a separate domain and with a separate site. We're using satellite sites to tell stories and visualize data that relates to a specific country in a way that the core platform could not. 
   * There are plenty of code bases to get started from, including [openspendingjs](https://github.com/openspending/openspendingjs), the [Where Does My Money Go? code](https://github.com/openspending/wheredoesmymoneygo.org) and the [Slovakia OpenSpending site](https://github.com/openspending/slovakia.openspending.org).

Add visualizations and browser components
-----------------------------------------

Contribute to the **front-end and visualizations component**, openspendingjs. Unlike the core, [openspendingjs](https://github.com/openspending/openspendingjs) is written entirely in JavaScript and contains all of the visualizations, data browsers and other tools included in OpenSpending. It is important to know that you can easily make changes to openspendingjs without installing the OpenSpending core software: in [your settings on OpenSpending.org](http://openspending.org/settings), you can set a local prefix which OS will try to download all its scripts from.

Hack on core
------------

Contributing to the **core software**, a Python-based data management system. This most likely means that you will work on our database or the API that builds on top of it. If you want to learn more about the core, check out [the system documentation](http://docs.openspending.org/en/latest/). To contribute, please make sure you: 
   * Install the core site, using the [installation instructions](http://docs.openspending.org/en/latest/install.html). Make sure the tests pass locally and that the site runs when executed from the command line via paster.
   * Pick an issue from our bug tracker. Tickets that are appropriate for contributors are labelled either as [volunteer-simple](https://github.com/openspending/openspending/issues?labels=volunteer-simple&page=1&sort=updated&state=open), [volunteer-advanced](https://github.com/openspending/openspending/issues?labels=volunteer-advanced&page=1&sort=updated&state=open) or [volunteer-hard](https://github.com/openspending/openspending/issues?labels=volunteer-hard&page=1&sort=updated&state=open). Drop an email to our mailing list to see if someone else is already working on the issue, then get hacking. 
    * When you're done, please set up a pull request on GitHub and we'll aim to merge the change as quickly as possible. 
    * We usually deploy whenever new functionality becomes available, so your code should be online within 24 hours. If your change is larger, we may deploy to a staging environment first and make sure that you're in IRC while we're deploying the update. 
