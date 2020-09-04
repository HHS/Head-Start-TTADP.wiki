# From the Product Vision to the Product Roadmap
This roadmap adheres to the vision articulated on the [Project Impact on OHS](https://github.com/HHS/Head-Start-TTADP/wiki/Project-Impact-on-OHS) page. The purpose of the roadmap is to define at a high level the product increments that will bring that vision to life. The roadmap tells stakeholders what the intended outcomes of each increment are and how we will prove that those outcomes have been met. The roadmap also tells the team where to focus their efforts with respect to user research, design, and development.  

# MVP Version 1.0
## MVP Outcomes and Metrics

| MVP Outcome | MVP Metric | Comments | Status |
| :--- | :--- | :--- | :--- |
| TTA Specialists spend less time reporting on activities while the quality/accuracy of the reporting remains the same or gets better. | Perceived burden of reporting is reduced and the relative time spent working on reports is reduced over time | In the wake of the MVP go live, we will deploy a qualitative survey and do usability testing to gather evidence as to how the system has changed what they have to do for reporting. In addition, we will include a capability in the MVP to track user session time in activity reports and we will monitor it to see if it declines over time. The results will be more meaningful once we implement the activity planning features because they will (we anticipate) be used to prepopulate the post-activity reports, thereby speeding up the post-activity reporting process. | Reviewed with PO. Pretty firm at this point.|
| Program Specialists can easily find a given TTA activity in the system and understand the gist of what happened at it, the goals of the activity, topics that were discussed, the resources that were used, and which objectives were met and which weren't. | We'll do usability testing to measure the ease of finding a specific activity and viewing a summary view. In addition, we'll track the adoption of the feature we build to provide this view by tracking the weekly or monthly active users and then the percentage of those who are Program Specialists and use the feature. (We will review this metric for viability once the user research and design start to give more shape to the prospective feature.)| Product Owner noted that Program Specialists will get alerts from other systems that something is up with a grantee and they will then come to our product to investigate the activities completed with that grantee. In the long term, our product may incorporate these alerts, but not in the MVP. The metric hasn't been discussed yet. |
| Program Specialists can easily find which topics were discussed at activities within their region and see trends such as which topics are associated with objectives that were met vs. objectives that weren't met. | We'll do usability testing to measure the ease of finding and viewing this data. In addition, we can set up a feature adoption metric similar to the one proposed for the preceding outcome.| | Reviewed with PO. May need one more round. |
| TTA leaders in the Central Office can track usage of National Center and other resources across multiple regions| Since CO users will be relatively few in number, we can measure this outcome initially with usability testing. To track it over time, we can calculate roughly how long we think it should take a CO user to accomplish the task of tracking resources (or other data of interest to them) and then track the number of CO users spending that amount of time in the product.| | Not reviewed with PO yet but revised based on discussions with her.|


## MVP Scope: Inclusions and Exclusions
Our basic rules for deciding MVP scope:
1. We will not deliberately include capabilities or business rules found in the old HSES TTA application. We will review it to understand OHS needs; but for product scoping decisions we will rely on user research (both the recent work of 18F and the upcoming work of Ad Hoc). 
2. We will include capabilities and business rules deriving from the 18F-built SmartSheet, because it's the first product roll-out based on user research. If we exclude any SmartSheet capabilities, it will be because 
    * we've validated that they're not wanted or not wanted in their current form or
    * if they are wanted, we've negotiated with stakeholders to release them at a later time (if, for instance, the level of effort necessitates more time for research and development)

| Epic | Capabilities | In SmartSheet | Comments | GitHub ID |
| :--- | :--- | :--- | :--- | :--- |
| Authentication | Integration with existing HSES authentication methods, relying on them to handle new user creation and forgot username/password flows. | Yes | | #25 |

|Authorization | User permissions to enable defaulting display of topics based on role and region. A basic admin UI for managing the permissions for exclusive use by Ryan.| Yes | Note that Ad Hoc team can't be the admins, because we don't have access to prod. Ryan does. | 
|HSES Data Integration| In Activity Reports, display Grantee names and Grant ID numbers based on what's in HSES. | Yes | Implementation notes: We have 3 options for getting the data: direct integration with HSES (could be tricky); pull through the ECKLC API (great if it works); or, worst case scenario, use spreadsheets already set up for SmartSheet and punt direct integration to a future release. | |

| Import Data from SmartSheet version of Activity Reports | The SmartSheet that goes live on Sept 2, 2020 will gather valuable data tied to the latest group of TTA specialists starting up on Sept 1, 2020; so we will preserve this data by getting it into our database. | Yes | Implementation notes: work to standardize topics and goals in the MVP will mean the topic and goal data in SmartSheets may not fit with the new terms. We will have to flag the pre-MVP data somehow so that it can live in our database and so that the UI isn't confusing. | |

|Data Slicer Dicer | Searchable and filterable view of activity reports. Use cases: <ul><li>view all topics discussed at activities with one grantee</li><li>view all grantees at which a particular topic was discussed</li><li>view all grantees (across regions) at which a particular resource was used for TTA</li><li>view all activity reports addressing a particular objective (per grantee or across a region or regions).</li></ul>| No | Nice to have (not yet committed for MVP): Default display is pre-filtered by region and user role. | |

|Activity Reports | <ul><li>Ability to create, save, and update activity reports</li><li>topic standardization (i.e. alignment of topics with ECKLC website)</li><li>data filtering based on user role and/or region (e.g. topics, grantees/grant IDs)</li><li>specificity of what's reported (e.g. ability to indicate multiple activities, each with its own specific topic + objective + goal + activity type + etc.)</li><li>ability to set activity report status (ready for review, needs changes, complete/approved)</li><li>a view of reports that are ready for managers to review</li><li>view of activity reports that have received edit requests from managers</li><li>default display of goals entered in the goal-setting SmartSheet for this associated activity.</li></ul> | Yes (though not with all these great capabilities) |  | |




