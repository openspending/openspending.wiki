### Views and Visualizations

* (racansk - Miro) design: choose a default chart type (BubbleTree, TreeMap, BarChart...) for every drill-down level of the visualization 
* (racansk - Miro) usage: change the default chart type at any drill-down level with a toggle button, drop-down menu, right-click menu...
* (racansk - Miro) make TreeMap into a multilevel vis DONE
* (racansk - Miro) order/filter Dashboard vis list primarily by dataset name, then order by visualization name
* (racansk - Miro) select subsets of items in a Treemap (e. g. by a selection rectangle) and zoom in
* (racansk - Miro) set narrower column 'time', wider columns 'from' and 'to' in the 'Search' tab
* (racansk - Miro) implement bar charts similar in functionality and UI to those of the Many Eyes solution

### Offenerhaushalt.at (Austrian installation of OpenSpending.org)
Why do we need an Austrian installation?

* KDZ is a domain expert of public budgets. We are an NGO delivering services to the Austrian public sector. Part of that being services based on analyzing budget data of public agencies (mainly on the municipal level)

* Municipalities deliver their budget data to the Austrian Statistics office who sells these aggregated data of all 2.354 municipalities. KDZ has bought these data but due to legal restrictions is only allowed to make them publicly available if each municipality agrees. 

* So we have all the data, want to put them in an openspending installation so we work with it, provide the data/visualisations to the municipalities. We hope that over time we can convince as many municipalities as possible to open up their data, but this will take some time. Opened datasets can very well be transfereed or used by the international openspending site. 

#### Development and Improvment
There are tasks to be done in the Austrian installation. Part of these tasks will be development of new features or improvement of existing ones. We have a limited amount of funding available for that. There will be features that will be very useful for openspending in general (even features that others are already working on or have thought of) and features that are very specific to the Austrian budgeting or KDZ use cases. 

Here we list all the features we need and assign them with priorities:
* A1 - highest priority, funding will be available, but is probably very specific to our installation, has to be provided by end of September 2013
* A2 - highes priority, funding will be available, will probably be very useful for openspending.org, too, has to be provided by end of September 2013
* B1  - medium priority, funding will probably be available, but is probably very specific to our installation, has to be provided by end of September  2013
* B2 - medium priority,  funding will probably be available, will probably be very useful for openspending.org, too, has to be provided by end of September 2013
* C1  - low priority, funding will probably not be available, is very specific to our installation, can be done later
* C2 - low priority,  funding will probably not be available, will probably be very useful for openspending.org, too,  can be done later

We invite the openspending community to grab a task, tell us what price (if any) will be charged in order to complete it and get into touch with us for further details. Please be aware that we have a quite limited budget, though ;-)

#### Tasks
##### User Management
Openspending already features the possibility for user creation, user can upload their data privately and decide when to make data/visualisations public, but we need the following features

* 1.1 (B2) List Users on an administrative interface (table with username, e-mail, role, team memberships). Search for users. Delete/modify user data.
* 1.2.(C1) Assign user roles (self-registered, member, admin). Self registered: all that register themselves, member: will be able to see special future features (e. g. budget indicators of their budget), admins (with admin privileges)
* 1.3 (B1) Single-Sign-On with Users of KDZ-Website (Drupal-Installation) and/or www.praxisplaner.at (MediaWiki)

##### 2. Visualizations
* 2.1 (B1) General: Provide Breadcrumb Navigation, so users see, where they are when they click on a position and how they can return to the previous level. http://bund.offenerhaushalt.de has that.
* 2.2 (A1) General: Provide Buttons for each year the data is available (currently we have to do a manual visualzation for each year manually). Stay at level of detail when selecting a different year. Can be seen here: http://bund.offenerhaushalt.de/32.html?reference_year=2008
* 2.3 (A2) General: Switch to a per capita visualization. In the admin interface we need to be able to enter the number of inhabitants of each year (ideally pre-filled frme somewhere, e. g. wikidata, dbpedia). If you switch from total to per capita, the values are divided (budget item/inhabitants) and the visualization displays the same data on the same level per capita.
    cf. http://cameroon.openspending.org/en/pib.html#/~/total
* 2.4 (A1) Treemap: Provide an enhanced economic view (table). A basic version can be seen at http://haushalt.frankfurt-gestalten.de/ On the left side the treemap provides a view on the political view of the data, on the right you have Expenses (Ausgaben), Income (Einnahmen) and the Difference. We want to provide much more in depth view on the data in more sub-categories. Details will be provided by KDZ. Probably a basic understanding of German will be helpful here :-)
* 2.5 (A2) General: Provide a possibility to compare with other data: User sees data on a level where he navigated to and can choose from a pulldown-menu all the municipalities that have data available in the same detail and could be selected for comparison). If selected, two visualizations are displayed side by side (or above/below). It still has to be defined what gets omitted (because not everything will fit on one screen)
* 2.6 (A2) Treemamp and/or BubbleTree: Provide a possibility to visualize only the differences between expenses and income (this is the "Zuschussbedarf" = subsidy requirement). This really shows where the mone goes, because if there is high income in a political field, there is little need to invest taxpayers money, even though there are high expenses and in other fields where expenses are not very high, but there is no income, taxpayers money is needed for subsidy.
   cf. http://haushalt.vis4.net/istsoll.html
* 2.7 (B2) Treemap: Make sure that the colours in the treemap do not follow the logic: first color for the largest, second color for the second largest item, but that colours are assigned to data elements (data is structured the same way for all Austrian municipalities, so data on child care should all have the same colour).
    Already supported, but needs to happen in source data.