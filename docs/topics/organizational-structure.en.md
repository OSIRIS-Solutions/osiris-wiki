# Organisational structures in OSIRIS

Research areas, organisational units and initiatives answer different questions: **What do we research? How is our institute organised? And which shared endeavours do we pursue?** The three structures can be used alongside each other.

## Which model fits your institute?

What does “research area” mean at your institute? Do research groups report to a research area, or does it describe a theme that several groups or individual researchers work on?

[![Three models with twelve people each. Grey lines show the hierarchy, teal represents climate and orange represents biodiversity.](../assets/images/organisation-en.svg)](../assets/images/organisation-en.svg)

- **A – Hierarchy.** Your research areas serve as departments. Set them and their research groups up as **organisational units** so you only maintain the hierarchy once.
- **B – Matrix organisation.** The columns show which department each group belongs to. The rows show which groups work on the same research theme across departments. Groups 1 and 3 study climate, while groups 2 and 4 study biodiversity. In OSIRIS, set up departments and groups as **organisational units** and link each group to one or more **research areas**.
- **C – Research themes.** You link people directly to one or more themes. If you have no fixed groups to represent, **research areas** are sufficient.

You can add **initiatives** to any of these models, for example to document the results of a joint effort to create a regional climate atlas.

!!! info "Initiatives available from version 3.0.0"
    Initiatives and their optional objectives are available from OSIRIS **3.0.0**. Their appearance and interaction may still change during the beta. Research areas and organisational units are also available in earlier versions.

## 1. Research areas: themes across the organisation

Research areas (`topics`) describe an institute's research themes. They cut across its organisational structure: people from different departments can belong to the same research area. An item can have several research areas.

Assignments are maintained explicitly, for example on organisational units, people, activities or projects. They do not follow automatically from membership of an organisational unit or initiative.

**Example:** Two departments work on “Climate change”. A research area connects their people and results regardless of organisational affiliation.

Use research areas to present research themes and analyse results across departments. Their flexibility requires explicit maintenance of assignments.

[Research area guide](../users/topics.md)

## 2. Organisational units: the institutional hierarchy

Organisational units (`units`) represent the institute's structure, for example institute → department → working group. People are assigned to units, optionally with membership dates. The hierarchy also establishes affiliation to parent units.

For activities, OSIRIS considers the linked people and the applicable rules for assigning units over time. Results can therefore be attributed to organisational units without requiring a strategic assignment for each activity.

**Example:** A person works in “Climate modelling”, a working group within the “Earth systems” department. Both units can be relevant to organisational reporting.

Use units for institutional responsibility, leadership and organisational reporting. A thematic group should not become a unit solely because it is also called a “working group”.

[Organisational unit guide](../users/units/index.md)

## 3. Initiatives: missions, working groups and shared goals

<!-- md:version 3.0.0 -->
<!-- md:feature -->

Initiatives (`initiatives`) are a separate, optional structure available from **version 3.0.0**. They bring together shared endeavours and their results. An institute can call them **missions** or **working groups**, for example. Their purpose matters more than their name: a working group may be a permanent organisational unit or a cross-departmental initiative.

An initiative's form is configured using the form builder. Alongside its name and period, it can include a description, members with roles, regions or partners. Membership is optional and separate from contributing to linked activities.

### Optional objectives

An initiative can contain several objectives. Each objective belongs to exactly one initiative and has fixed inputs for its identifier, title, description, type and period. Objectives do not have their own memberships.

Contents are explicitly assigned to one or more initiatives or objectives. Administrators determine which selector is offered and whether selection is required in each form. Selecting an objective automatically links its parent initiative as well. A project assignment alone does not replace this selection.

### Ideas for using initiatives

<!-- md:version 3.0.0 -->

From **OSIRIS 3.0.0**, initiatives can support many forms of shared work. The following examples offer inspiration and can be adapted to your institution.

| Potential use | Example initiative | Possible objectives |
| --- | --- | --- |
| Strategic research programmes | “Healthy cities” | Study environmental pressures, develop prevention approaches |
| Collaboration across institutions | A shared research focus across several institutions | Combine methods, establish a common evidence base |
| Distributed infrastructure networks | Collaboration around a scientific application area | Make resources interoperable, provide reference data |
| Communities of practice | A spatial transcriptomics community | Compare methods, develop shared standards |
| Temporary task forces | Collaboration addressing an emerging scientific or societal challenge | Review existing knowledge, publish recommendations |
| Open science programmes | “Open and reproducible research” | Make research data accessible, establish reproducible workflows |
| Knowledge transfer and policy advice | A climate adaptation exchange platform | Advise municipalities, involve practitioners, develop recommendations |
| Early-career networks | A cross-institutional postdoc network | Organise mentoring, run joint events |
| Regional partnerships | A research network for a coastal region | Coordinate monitoring, involve local stakeholders |
| Internal development | A programme for sustainable research operations | Study resource consumption, trial improvements |
| Recurring shared activities | Joint expeditions or measurement campaigns | Bring together individual campaigns and their results |
| Exploratory research | “New ideas for the bioeconomy” | Explore approaches, build collaborations, prepare follow-on work |

An initiative can bring together several projects, people and different types of results, and can outlast individual funded projects. This can be useful for cross-institutional research alliances and distributed infrastructure networks, for example.

These examples do not prescribe a fixed model. An initiative can represent a strategic programme, a community, a shared endeavour or a temporary collaboration. Your institution determines the relevant information and assignments through configurable forms. Initiatives can also be used without members or objectives. Objectives may describe specific goals or contributions grouped by theme; they do not have to be measurable annual targets.

OSIRIS documents relationships and results. An initiative alone does not provide task allocation, scheduling or progress management.

### Periods and analysis

Completed and archived initiatives and objectives retain their relationships. For activities, the regular selection follows the activity date, allowing earlier results to be entered retrospectively.

OSIRIS provides linked contents, filters, reports, exports, API access and statistics. Mission planning and target-versus-actual comparisons remain in external systems. Analysis of past periods uses the currently stored data and relationships; it does not reconstruct a previous database state.

[Using initiatives](../users/initiatives/index.md) · [Configuring initiatives](../admins/content/initiatives.md)

## Which structure fits?

| Question | Suitable structure |
| --- | --- |
| What do we research, independently of departments? | Research areas |
| Who belongs where organisationally, including membership periods? | Organisational units |
| Which shared endeavours, missions or strategic working groups do we pursue? | Initiatives, from 3.0.0 |
| Which specific goals within an endeavour do our results support? | Objectives of an initiative, from 3.0.0 |
| Should results be attributed organisationally through personal affiliations? | Organisational units |
| Should researchers explicitly select a contribution to an endeavour or goal? | Initiatives or objectives, from 3.0.0 |

There is no need to choose just one structure for the whole institute. A publication can be attributed to an organisational unit, assigned to a research area and linked to an initiative's objective. These relationships express different things and do not replace each other.
