Congrats! If you've made it this far, you should be [all set up](Setup). The last — *and by far the most interesting* — thing left to do, is to start exploring the data [you've ingested](Data-Collection). This activity is supported by awspx's web interface — which can be accessed on <http://localhost> by default. 

*This section provides an [overview](#overview) of its components, [usage examples](#usage-examples) and [advanced options](#advanced-options), as well as an [explanation](#schema) on what each node and relationship mean.*

# Overview 

[[uploads/WebInterfaceOverview.png]]

#### 1. Search bar

The search bar — *located bottom-most of the screen* — lets you to find ingested resources and add them to the graph. *Once something has been added to graph, you can interact with it.*

#### 2. Graph

The graph is the main drawing area in which nodes and edges are displayed. It serves as the primary component for visualizing resources, relationships, and effective access. 

|  Description                                             | Action                                    |
|  ------------------------------------------------------- |  ---------------------------------------- |
|  Select node or edge / show [properties](#3-properties)  |  <kbd>left-click</kbd>                    |
|  Open [node context menu](#4-node-context-menu)          |  <kbd>right-click</kbd>                   |
|  Expand/Collapse                                         |  <kbd>double-click</kbd>                  |
|  Select all                                              |  <kbd>Ctrl</kbd> + <kbd>a</kbd>           |
|  Box select                                              |  <kbd>Ctrl</kbd> + <kbd>mouse-drag</kbd>  |
|  Remove selected nodes                                   |  <kbd>Delete</kbd>                        |
|  Pan or move selected node                               |  <kbd>mouse-drag</kbd>                    |
|  Zoom in or out                                          |  <kbd>mouse-scroll</kbd>                  |
|  Rerun layout                                            |  <kbd>Alt</kbd> + <kbd>Enter</kbd>        |
|  Toggle selection                                        |  <kbd>Ctrl</kbd> + <kbd>left-click</kbd>  |
|  Close properties                                        |  <kbd>Escape</kbd>                        |
|  [Open search bar](#1-search-bar)                        |  <kbd>Ctrl</kbd> + <kbd>s</kbd>           |

*See [schema](#schema) for additional information on how these nodes and edges are displayed and what they represent.*

#### 3. Properties

The properties pane — *located left-most of the screen* — displays selected node and edge information. *Nodes and edges can be selected by clicking on them, and deselected by clicking on the graph.*

#### 4. Node Context Menu

The context menu — *activated by right-clicking on a node* — provides search capabilities for answering questions pertaining to access control. 

| Action | Description | 
| ------ | ----------- |
| <a name="inbound-paths-button">![](https://materialdesignicons.com/api/download/icon/png/379B9D93-434B-46E7-9ABC-CAFAB694B209/16/FFFFFF/1/000000/1/16/4/map-marker) **Inbound Paths**</a> | [What can get here (*effectively*)?](#inbound-paths-e-g-effective-admin) |
| <a name="outbound-paths-button">![](https://materialdesignicons.com/api/download/icon/png/0C1B9015-C0F4-4710-87D2-BA7B710943F2/16/FFFFFF/1/000000/1/16/4/map-marker-up) **Outbound Paths**</a> | [Where can I go from here (*effectively*)?](#outbound-paths-e-g-tom) |
| <a name="inbound-actions-button">![](https://materialdesignicons.com/api/download/icon/png/A0F96469-2C19-48B6-A054-3F48656CE24F/16/FFFFFF/1/000000/1/16/4/chevron-right-circle) **Inbound Actions**</a> | [What can be done here (*directly*)?](#inbound-actions-e-g-top-secret-txt) |
| <a name="outbound-actions-button">![](https://materialdesignicons.com/api/download/icon/png/9AA7CA11-776D-413A-A08F-9E21AF0F963B/16/FFFFFF/1/000000/1/16/4/chevron-right-circle-outline) **Outbound Actions**</a> | [What can I do from here (*directly*)?](#outbound-actions-e-g-all-aws-accounts) |


#### 5. Side bar

The side bar — *located right-most of the screen* — provides a number of additional options:

1. ![](https://materialdesignicons.com/api/download/icon/png/B44B2BB0-0BF9-42B7-BF70-ECC7FF102520/24/000000/1/000000/0/0/0/view-dashboard-outline) **Layout**: 

      Change between *auto*, *concentric*, *dagre*, and *grid*, graph layout schemes. 

2. ![](https://materialdesignicons.com/api/download/E02B1C8D-DA14-4AF2-8EB3-397AD9DAF1AB/000000/1/FFFFFF/0/24) **Clear**: 

      Remove all graph elements from the screen. 

3. ![](https://materialdesignicons.com/api/download/AD12EDBC-2323-410D-B0F2-F84ED6AEC170/000000/1/FFFFFF/0/24) **Screenshot**:

      Take a screenshot of the current graph (properties, search, and other components will be excluded).

4. ![](https://materialdesignicons.com/api/download/4D1385CF-1389-43D3-BD88-A83018434FB6/000000/1/FFFFFF/0/24) **Redact**:

      Hides or displays node labels (search and properties will disabled, or enabled, respectively). 

5. ![](https://materialdesignicons.com/api/download/12E2DE0D-BF3F-402D-8044-B18E269D32C2/000000/1/FFFFFF/0/24) **Load saved query**:

      Opens a list of predefined cypher queries to choose from and run.  

6. ![](https://materialdesignicons.com/api/download/60E15D8D-3956-4461-91D8-E8059D02ECE6/000000/1/FFFFFF/0/24) **Help**:

      *Redirects to this page* 

#### 6. ![](https://materialdesignicons.com/api/download/icon/png/B1F7C2ED-4017-4162-A4C7-31D8761D8DC3/24/000000/1/FFFFFF/1/0/0/tune) Advanced search 

The advanced search button — *located right-most of the [search bar](#1-search-bar)* — lets you enabled advanced search options.

*See [Advanced options](#advanced-options) for further information.*

# Usage examples

So how do you use this thing anyway? To answer this question, we're going to explore some of awspx's fundamental capabilities, specifically by looking at how we can use it to start answering the following two questions: 

> [What can get to what?](#exploring-paths-what-can-get-to-what)

> [What can do what to what?](#exploring-access-what-can-do-what-to-what)

### *Load the sample dataset (optional)*

To do this, we're going to load the sample dataset distributed with awspx. If you have awspx [set up](Setup) you can load this dataset yourself by running these two commands:

```
awspx db --load-zip sample.zip
awspx attacks
```

## Exploring Paths: what can *get* to what?

One of awspx's primary inspirations was [BloodHound](https://github.com/BloodHoundAD/BloodHound) — a tool that  popularized graph-theory for application in offensive security and one that has continued to demonstrate its value when approaching Active Directory (AD) security. 

Like Bloodhound, one of awspx's core functions is to show paths from positions of limited control and access to positions of total control and access. In AD, this would be synonymous to something like *Domain Admin*. In AWS, this would be anything that grants **all actions** to **all resources**. In awspx, total control and access is represented by the pseudo-policy, *Effective Admin* — getting here implies being able do to get anywhere else. 

### Inbound Paths (e.g. Effective Admin)

The obvious question is then *what can get to Effective Admin?* We can find these paths by typing "Effective Admin" into the [search bar](#1-search-bar) and adding this pseduo-policy to the graph. 

*You can bring up this node's [context menu](#4-node-context-menu) by right clicking on it. Selecting [Inbound Paths](inbound-paths-button) will produce a graph that looks similar to this:*

[[uploads/InboundPaths.png]]

Many of the resources in this picture are administrators in this account, some intentionally, others not. Let's take a closer look at *Sam* and *Alex*.

The policy *AdministratorAccess* is attached to *Sam*. *Sam* is an administrator. This is not particularly interesting and it's probably safe to assume this is intentional.

On the other hand, if we look at *Alex*, things are more interesting. If we click on the [dotted red line](#attack) that connects *Alex* to *Effective Admin*, we can see that there are a number of steps could be followed: successfully executing the commands that correspond to these steps would enable *Alex* to gain unfettered access to the environment — this is probably not intentional.

[[uploads/InboundPathsAttackProperties.png]]

We can work out where these actions are granted by inspecting each related policy. Double-clicking on Alex (as was done here), or any other node, will show directly attached groups and policies. This is useful not only for inspecting policy information, but also for understanding what the resource's role in an environment is.

### Outbound Paths (e.g. Tom)

One question can often lead to another — as you may have noticed the user *Tom* was also an Admin, since *Tom* could get to *Alex* — who as we have just established is effectively admin. We might ask ourselves *why is that and what else can Tom do?* We can start answering that question by exploring Tom's [outbound paths](#outbound-paths-button): 

[[uploads/OutboundPathsTom.png]]

It turns out Tom is allowed to create access keys for all users in the environment, except Sam — our Admin, providing a number of opportunities for privilege escalation in addition to being able to get to *Effective Admin.*

Once such opportunity would be for Tom to create an access key for the user *Bob* — who has *AmazonFullS3Access*. This would allow *Tom* to extend the legitimate S3 access he already has (*AmazonReadOnlyAccess*) to the full scope of S3 actions. Similarly *Tom* could create an access key for *Tina* to get to *CustomS3WriteOnlyAcesss* — which is an interesting policy but for other reasons. 

Another interesting path is the one that leads to the role *AssumableGlobally*. If we explore a little further, we'll see that *Tom* can assume this role, not because of any identity-based policies he has, but rather because of a misconfigured trust policy document on the role itself.  If we were to select inbound paths on this role, we'd see that any AWS account in the world could assume this role. This is probably something that would be worth exploring a little further.

## Exploring Access:  what can *do* what to what?

While paths may not be an unfamiliar concept if you've used tools like Bloodhound before, [actions](#action) may be. You can think of them as discrete, granular permissions or just *things that you can do in AWS*. In a nutshell, they underpin AWS access control, defining what can and can't be done in an environment.

They have names like `s3:GetObject` and `ec2:CreateInstance`, and understanding whether an action is dangerous or not will often require an understanding of the context surrounding it: the same action could be benign or risky depending on the nature of the resource it affects. There are presently thousands of different actions, with more being added all the time.

When we're talking about actions, there are two really obvious questions that come to mind:

> [What affects this resource?](#inbound-actions-e-g-top-secret-txt)

> [What access does this resource or account have?](#outbound-actions-e-g-all-aws-accounts)

These two questions are facilitated by [inbound](inbound-actions-e-g-top-secret-txt) and [outbound](#outbound-actions-e-g-all-aws-accounts) action searches, respectively — available from each node's [context menu](#4-node-context-menu).

### Inbound Actions (e.g. top-secret.txt)

Suppose we had some top secret asset, say an S3 object representing our crown jewels, which quite unimaginatively was called `top-secret.txt`. Naturally, we would like to know what has access to this resource. In our case, what we're trying to avoid at all costs is unauthorized read access: i.e. `s3:GetObject`; however, if the scenario differed, our primary concern could just as well be something like write access, if this asset was, say, our website — *context is important*.

We can quickly identify who or what can read `top-secret.txt`, or do anything else to it by: searching for it, right-clicking on it, and selecting ![](https://materialdesignicons.com/api/download/icon/png/A0F96469-2C19-48B6-A054-3F48656CE24F/16/FFFFFF/1/000000/1/16/4/chevron-right-circle) (_Inbound Actions_):

[[uploads/InboundActionsTopSecret.png]]

There's quite a bit to unpack here. For starters we have [Actions](#actions) — *which are accompanied by a number* — and individual [Action](#action)(s) — *which are named*. *For readability, actions are automatically bundled when there is more than one of them: they can be unbundled, or bundled again, by double clicking.*

Both *Actions* and individual *Action*s will incorporate green or red, indicating their [effect](#effect): allow or deny, respectively. For *Actions*, these colors represent the effects of their actions. For individual *Actions* this color is combined with a color representing their [Access Type](#access-type) (i.e. *Read*, *Write*, *Permissions Management*, etc). For example, the two instances of *s3:GetObject* are represented graphically using an edge that starts off green (indicating *the action is allowed*) and ends off red (representing *Read* access); we can interpret this as: *allowed to read*. *If we look at *ForceMFA*, all 29 of its actions are deny actions, represented by a red edge.*

There are quite few items in this graph that we will not get into here. Remember, what we're really interested in is figuring out what can read `top-secret.txt`. To that end, the built-in managed policy `AWSLambdaReadOnlyAccess` looks quite interesting. If you assumed this policy granted only lambda access, you'd be wrong. In addition to granting S3 read access, it also grants access to a multitude of other services. This means, amongst other things, this policy will allow anything attached to it to read `top-secret.txt`, as well as all other objects in an account.

*To really understand just how much of a problem this policy actually poses, we would need to understand what can get to it ( i.e. what's the attack surface here). To do this see we could explore its inbound paths.*

### Outbound Actions (e.g. All AWS Accounts)

A devastating misconfiguration that can arise in various AWS services relates to *All AWS Accounts* or more specifically: `Principal: *`; or an ACL equivalent. This means *allow this action from any AWS account"*, which essentially just means public access — since creating an AWS account is hardly a boundary. Most organisations have no use-case for this configuration, and it is sometimes mistakenly assumed to apply only to users within a given AWS account.

We can easily discover what access is available to any AWS account by searching for *All AWS Accounts* and selecting its [outbound actions](#outbound-actions-button):

[[uploads/OutboundActionsAllAWSAccounts.png]]

*Note: if no ACLs or Policies granting public access are discovered, "All AWS Accounts" will not appear in the search bar.*

## Advanced options

As the scale and complexity of environments increase, the usefulness of asking broad and general questions often diminishes: identifying what it is we're looking for can become increasingly difficult.

Advanced search aims to facilitate questions requiring a greater degree of specificity by building upon [Neo4j](https://neo4j.com/)'s own [editor](https://github.com/neo4j-contrib/cypher-editor) to provide a flexible, graphical interface for leveraging awspx's versatile database [schema](#schema), in tandem with its other capabilities. 

You can [write your own cypher queries](#6-cypher-query-editor), use the graphical interface to generate these queries dynamically, or choose from a list of [predefined saved queries](#7-saved-queries). 

[[uploads/AdvancedSearch.png]]

#### 1. `From` and `To`

Allows you to specify zero, one, or more source and/or target values. These values will default to `Any` and can be swapped around by clicking the  ![](https://materialdesignicons.com/api/download/icon/png/7DFE345F-A336-43BC-89BE-18FE3C902BFC/16/000000/1/000000/0/0/0/cached) button .

#### 2. Search Mode

Allows you to specify the type of search you plan on performing: 

| Search | Description | 
| ----------- | ----------- |
| ![](https://materialdesignicons.com/api/download/icon/png/379B9D93-434B-46E7-9ABC-CAFAB694B209/16/000000/1/000000/0/0/0/map-marker) **Paths** **vs.** ![](https://materialdesignicons.com/api/download/icon/png/9AA7CA11-776D-413A-A08F-9E21AF0F963B/16/000000/1/FFFFFF/0/0/0/chevron-right-circle-outline) **Actions** | Paths to the target OR paths to actions affecting the target. | 
|![](https://materialdesignicons.com/api/download/icon/png/27AB7B33-64F3-49A5-8082-CA7B465152A9/16/000000/1/000000/0/0/0/arrow-top-right) **Direct** **vs.** ![](https://materialdesignicons.com/api/download/icon/png/A20F1915-26FB-41BD-A407-B73A90936E76/16/000000/1/000000/0/0/0/map-marker-path) **Effective** | Determines whether or not paths should incorporate attacks. |

#### 3. Filters

Allows you to add one or more filters to further refine your search. 

[[uploads/AdvancedAddFilter.png]]

* **A. Selection**

    Node or Action to filter: e.g. *Action*, *Source*, *Target*, *Either* Source or Target, or *Both* Source and Target.

    *Options are subject to the selected search mode.*

* **B. Property**

    Property or arbitrary key to filter on, if any: e.g. *Name*, *Arn*, *Effect*, etc.

* **C. Operation**

    Operator or function specifying the logical condition that must be satisfied: e.g. =, >, =~, etc.

    Options will vary based on the selected Property.*

* **D. Value**

    The value associated with the truthy statement. Values are validated against the expected type based other field values.

* **_+. Ancillary Actions_**

  | Action | Description |
  |---|---|
  |⋂  /  ⋃| Switch between logical `AND` and `OR` |
  | ![](https://materialdesignicons.com/api/download/icon/png/84FE90C1-076D-4EA1-B56F-4C2582A39AC3/16/000000/1/000000/0/0/0/chevron-down) / ![](https://materialdesignicons.com/api/download/icon/png/AECCC94F-C38A-4A97-879E-ACD09F89169A/16/000000/1/000000/0/0/0/chevron-up) | `Expand` or `Collapse` filter content |
  |![](https://materialdesignicons.com/api/download/icon/png/71CD492D-A1E8-4A7A-961A-51DA30952BAD/16/ff0000/1/FFFFFF/0/0/0/delete) | `Delete` filter |

#### 4. #Results

Limits the number of results. 

*Defaults to 500.*

#### 5. #Hops

Sets the upperbound for number of hops. Paths exceeding this threshold will not be matched. 

*Note: each attack comprises of 2 hops, where transitive relationships are 1.*

#### 6. Cypher Query Editor

Displays the current value of the raw [cypher query](https://neo4j.com/developer/cypher-query-language/) that will be executed when run. This value is updated whenever a change is made to any of the components described above. 

[[uploads/AdvancedCypherQueryEditorReadOnly.png]]

If you are already familiar with the cypher query language, you can enable editing by clicking the ![](https://materialdesignicons.com/api/download/icon/png/86AD97CA-6028-45C2-8C9A-8C4A562A8E49/16/000000/1/000000/0/0/0/lock-outline) button, or expand the window using the ![](https://materialdesignicons.com/api/download/icon/png/F75C0670-7074-4756-BF30-7840D1C47E09/16/000000/1/000000/0/0/0/arrow-expand) option on the top right. 

[[uploads/AdvancedCypherQueryEditor.png]]

#### 7. Saved Queries

A list of built-in cypher query examples catering to various scenarios. Selecting a query will result in the editor being updated. You can edit this query or run it as is. 

#### *+. Ancillary Actions*

| Action | Description |
|------|-------------|
|![](https://materialdesignicons.com/api/download/icon/png/90AD6D2A-7986-49D0-8DA5-DC92F9F92A15/16/000000/1/FFFFFF/0/0/0/play) Run | Executes the query displayed in the cypher query editor. |
|![](https://materialdesignicons.com/api/download/icon/png/663EC5E6-16C5-4075-AB5C-1215864F3B2B/16/000000/1/000000/0/0/0/file-table) Results | Displays a table of searchable, textual query results. |
| ![](https://materialdesignicons.com/api/download/icon/png/C21995A9-094F-4EA8-9127-BA0506B240A6/16/000000/1/FFFFFF/0/0/0/arrow-left) Back | Return to basic search. |

# Schema

awspx's database has been structured to enable the queries it exposes through its web interface. Whether you're interacting with the database directly, or interpreting visual information, it is useful to understand what its nodes and relationships mean. 

## Relationships

With the exception of [Attacks](#attack), all visual relationships correspond to a database relationship type exactly. Each type is discussed independently:  

### Transitive

[[uploads/Transitive.svg | width=500px]]

A relationship representing transitivity: for example, if a user is attached to a group, and that group can perform various actions, then so too can that user. Transitive relationships usually exist between IAM and other related entities. 

> `()-[:TRANSTIVE]->()`

### Attack

[[uploads/Attack.svg | width=500px]]

Represents a series of actions that could be executed to transition from one point to another. An attack can be thought of us something that *implies transitivity* although they are not necessarily transitive themselves.

> `()-[:ATTACK]->(:Pattern)-[:ATTACK]->()`

### Action

[[uploads/Action.svg | width=500px]]

Represents access at its most granular level, describing a single discrete activity that is allowed or denied, and under what conditions. Actions are the implications of the Policies and ACLs that describe them. 

> `()-[:ACTION]->()`

*Each action is depicted using a directed edge comprising of two colors: its [effect](#effect) (leftmost above) and its [access type](#access-type) (rightmost above). Conditional relationships will be dashed.*

#### Effect
- ![](https://placehold.it/15/4caf50/000000?text=+) `Allow`
- ![](https://placehold.it/15/f44336/000000?text=+) `Deny`

#### Access Type
- ![](https://placehold.it/15/ffeb3b/000000?text=+) `List`
- ![](https://placehold.it/15/d81b60/000000?text=+) `Read`
- ![](https://placehold.it/15/303f9f/000000?text=+) `Write`
- ![](https://placehold.it/15/00897b/000000?text=+) `Tagging`
- ![](https://placehold.it/15/5e35b1/000000?text=+) `Permissions Management`

### Actions

[[uploads/Actions.svg | width=500px]]

Purely visual relationship comprising of one or more *[Action](#action)s*. 

*Represented using either or both of the colors corresponding to each action's [effect](#effect) and includes a counter*

### Associative

[[uploads/Associative.svg | width=500px]]

The weakest form of relationship depicted by awspx. Associative relationships say little more than two nodes are related to one another. Direction is immaterial. 

> `()-[:ASSOCIATIVE]-()`

## Nodes

Unlike relationships, nodes can comprise of more than one type, or rather label. All nodes will include one of the following mutually exclusive labels in addition to a label specifying their AWS resource type.

### Resource

Represents AWS resources that exist in your account. Resources are the things affected by actions and usually include *Name* and *Arn* (amazon resource name) fields, although there are some exceptions. 

> `(:Resource)`

### Generic

Represents AWS "resources" that doesn't actually exist. Generics are used to convey the possibility of resource creation: for example, an action like *iam:CreateUser* does not apply to existing users (i.e. Resources), since you can't create something that already exists. Generics allow us to represent these actions, while maintaining veracity.

> `(:Generic)`

### External

Represents resources or accounts that are referenced from *this* account but exist outside of it. These nodes will affect other resources but will appear unaffected themselves since we do not have access to this information.  

> `(:Generic)`

### Pattern

Refers to nodes that exist as part of an attack in the database. These nodes, in conjunction with `ATTACK` and `OPTION` relationship types, are abstracted by the front-end to produce what is visually represented as an attack path. 

> `(:Pattern)`

### Admin

The label designated to *Effective Admin*. This node is produced as part of the attack computation process and represents full access within the environment.

> `(:Admin)`

### CatchAll

Represents various, different resource types. Since many actions don't support resource-level permissions, their affected resource types remain undocumented. In these cases we fall back to the catch-all node, which can be intepreted as 'some resource'.

> `(:CatchAll)`

### *Other Labels*

With the exception of Patterns, these nodes will always include an additional label describing their AWS resource type, e.g.: 

> ``(:Resource:`AWS::Iam::User`)``

## Neo4j Database

By default, the Neo4j database is available at <http://localhost:7474>.

* Username: `neo4j`
* Password: `password`
