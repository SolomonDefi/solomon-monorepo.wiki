
# Scrum process

### Welcome to the scrum process within SolomonDefi. 

> _This document will change as it evolves._

  ---

###  📅  Kanban/Milestones 👇🏻 

We won't be running strict _**sprint iterations**_ and it will be more of a [kanban](https://www.atlassian.com/agile/kanban) style. However, issues will still be planned and put in the Milestone column in order to achieve some goals and milestones. As seen below we have the standard scrum agile ceremonies documented and the process will be run ***as async as possible*** in slack, Github issues, and Github boards.

The [kanban board](https://github.com/SolomonDefi/solomon-monorepo/projects/1) includes some additional columns than a regular kanban board:
 

![Screen Shot 2022-01-26 at 1 41 26 PM](https://user-images.githubusercontent.com/10204578/151112197-4d9f25fe-ae2c-469e-aef7-e62de493c419.png)

* **Icebox**
    > In addition to issues with lowest priorities, any newly created or reopened issue goes here.
* **Ready to be groomed**
    > Before an issue can be pulled from Icebox and put into Product Backlog, it goes to **Ready to be groomed** column if it needs more discussions on specs and requirements. 
* **Product Backlog**
    > This is maintained by the product owner and is prioritized per business need. Developers and QA engineers can pick up issues from this column if we run out of **Milestone Backlog**. 
* **Milestone Backlog**
    > Even though we are not strict to sprint iterations, goals and milestones will still be set up against a particular date. Issues that share the same goal or milestone will be selected from Product Backlog and put into Milestone Backlog by the product owner. However, the bandwidth and capacity of the team should be taken into consideration when doing milestone planning. Developers and QA engineers are supposed to work on what's in the Milestone Backlog column first.  
* **In Progress**
   > If someone starts working on an issue, drag the issue to this column.
* **Blocked/Waiting**
   > If an ongoing issue is blocked by another issue or has some dependencies, drag the issue to this column to get scrum master/product owner's attentions. 
* **Review/QA**
   > Once a PR of an issue is created for code review, drag the issue to this column. In the near future when a QA engineer is in place, we may need his/her help on manual tests after a PR is merged so that an issue can be verified as done and closed. 
* **Done**
   > When a PR of the issue is merged by the code owner, the issue will be closed and put into this column automatically.
---

### 🎯 Standups👇🏻 

Standups are **100% async and done in slack**, we have a standup reminder bot that should be calibrated to your local timezone (_9 am your time_). See the [#standups](https://choi-holdings.slack.com/archives/C02MMAH8JRL) room for details.

The ask is that we use this room for more than status updates. The hope is that we utilize threads as much as possible here as the output of one person's work will be the input for others during feature development.

![Screen Shot 2021-12-03 at 10 29 37 AM](https://user-images.githubusercontent.com/444888/144646595-d9c34680-b43b-4d13-8074-198d2ec8c350.png)


---


### 📰  Grooming & planning 👇🏻 

Grooming & planning will be done in slack async. Please see the [#grooming-planning](https://choi-holdings.slack.com/archives/C02N7KD5DSS) room for more deatils.

We have a grooming-bot :robot: that will remind the team 3-4 days before the sprint starts to groom work that has been selected for the next sprint.

  

![Screen Shot 2021-12-03 at 9 03 41 AM](https://user-images.githubusercontent.com/444888/144633895-b80bb90c-a6f6-4ad1-aea4-69569f0b7a84.png)

  


These issues will be located in the [Ready to be groomed](https://github.com/orgs/ChoiHoldings/projects/3) swimlane/column. The team will have 48 hours from the time the bot reminder goes out to when we close grooming and start on the sprint planning itself.

  

![Screen Shot 2021-12-03 at 8 55 54 AM](https://user-images.githubusercontent.com/444888/144633715-37eabcf7-6adc-4e5d-96b8-13871a10a588.png)


---

  

### ✅  Issue creation 👇🏻 
