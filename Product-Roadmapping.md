(Draft based on 18F work. To be reviewed with Product Owner.)

# What is TTA?
The 2020 federal Head Start appropriation was $10.6 billion. At least 2.5% of the annual appropriation is reserved for
Training and Technical Assistance (TTA). TTA services are available to grantees who have encountered difficulties implementing the programs for which they received the grants. There are some 1600 grantees spread across 20,000 centers around the country. OHS regional leadership approves a TTA activity and then specialists deliver the services. Specialists are generally external vendors: OHS hires specialists for 5-year contracts and makes them available to grantees; grantees may also hire a vendor of their own choosing.
 
# The Problem
The OHS Central Office doesn’t have a clear or complete view of this TTA activity. TTA activity reporting suffers from a combination of disconnected systems, reliance on narrative and anecdotal information, and inconsistent terminology. This lack of control and standardization weakens the ability of OHS to ensure continued federal support by reporting accurately on the program's successes and its continued efforts at improvement. 

# The Product Vision
The TTA Data Platform will provide a single source of truth for TTA activity, one that can help staff at all levels make data-informed decisions based on TTA activity records across the country and not just local to a region or grantee. The ability to make data-informed decisions will better serve children and families in Head Start programs and will help Head Start leadership to improve Head Start services continuously.

# The Fundamental Hypothesis
Improved collection and aggregation of data will support continuous improvement through more data-informed TTA decision making.

# MVP Hypothesis
Implementing the Activity Reports as the first feature available in production will jump start data aggregation and user adoption better than any other feature might.

# MVP Outcomes and Metrics

| MVP Outcome | MVP Metric | Comments | Status |
| :--- | :--- | :--- | :--- |
| TTA Specialists spend less time reporting on activities while the quality/accuracy of the reporting remains the same or gets better. | Perceived burden of reporting is reduced and the relative time spent working on reports is reduced over time | In the wake of the MVP go live, we will deploy a qualitative survey to gather evidence as to how the system has changed what they have to do for reporting. In addition, we will include a capability in the MVP to track user session time in activity reports and we will monitor it to see if it declines over time. The results will be more meaningful once we implement the activity planning features because they will (we anticipate) be used to prepopulate the post-activity reports, thereby speeding up the post-activity reporting process. | Reviewed with PO. Pretty firm at this point.|
| TTA Specialists, their managers, and Central Office users use the system to understand which topics that were discussed at activities for a given time period and across regions | Users can compile a list of topics based on time period and region in less than 10 minutes using the system and see trends such as goals for particular topics and how many objectives were met by an activity focused on a given topic. | | Reviewed with PO. May need one more round. |
| Program Specialists and Central Office can track usage of National Center resources | Users can compile a list of resources used for activities, based on time period and region, in less than 10 minutes using the system and see details on objectives that were met by the activity that used each resource. | | Not reviewed with PO yet.|
| Program Specialists can use the system to identify Grantees who need higher-level attention | In the first 3 months after go live, Program Specialists use the system to identify at least 10 cases (what's a meaningful number here?) needing higher-level attention based on data in TTA activity reports. | We will need to identify the trends that raise alarms: repeated TTA activities on the same topic? Too many TTA activities? | Not reviewed with PO yet.|

# MVP Scope: Inclusions and Exclusions
Our basic rules for deciding MVP scope:
1. We will not deliberately include capabilities or business rules found in the old HSES TTA application. We will review it to understand OHS needs; but for product scoping decisions we will rely on user research (both the recent work of 18F and the upcoming work of Ad Hoc). 
2. We will include capabilities and business rules deriving from the 18F-built SmartSheet, because it's the first product roll-out based on 18F research. If we exclude any SmartSheet capabilities, it will be because 
    * we've validated through user research that they're not wanted or not wanted in their current form.
    * we've negotiated with stakeholders to release them incrementally


## Authentication and Authorization
## 


