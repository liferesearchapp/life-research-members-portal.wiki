> # ⚠️ Superseded
>
> **The Power BI dashboard has been replaced by reporting built into the portal.** See
> [[Reporting|Reporting]].
>
> Reports now live at `/<institute>/reports` (per institute) and `/admin-reports` (cross-institute,
> super admins). They need no Power BI licence, no desktop client, and no separate refresh: they
> query the live database with the caller's own permissions, so an institute admin sees only their
> own institute.
>
> **This page is kept as history, and for one substantive reason:** eight of the figures published
> here were wrong, and the replacement deliberately reports different numbers. Products, grants and
> supervisions were counted by joining to their authors, involved members, and principal
> supervisors — which multiplied each record by the number of people attached to it, and silently
> dropped records with nobody attached. If you are comparing an old dashboard screenshot against
> the portal today, that is why they disagree, and the portal is the one to trust. The corrected
> metrics are listed by `npm run reporting:validate`.
>
> Four measures here were DAX expressions in the `.pbix` file (grant milestone dates, event notes)
> that could not be read back out of the compressed data model. They are *inferred* in the port,
> not ported. Confirm against the original before quoting them.

# Overview

* [Instructions for Users](https://github.com/liferesearchapp/life-research-members-portal/wiki/Power-BI-Dashboard#instructions-for-users)  

* [Instructions for Maintainers/Developers](https://github.com/liferesearchapp/life-research-members-portal/wiki/Power-BI-Dashboard#instructions-for-Maintainers/Developers)  

* [Future Enhancement](https://github.com/liferesearchapp/life-research-members-portal/wiki/Power-BI-Dashboard#future-enhancement)  


# Instructions for Users

The Power BI dashboard for LRI was first introduced in Winter 2024. There are 6 pages in total, showing the information of LRI's **Members, Organizations, Products, Grants, Supervisions** and **Events**.  

On the left of the dashboard is a navigation bar. By simply clicking on the icons, the user will be able to navigate to the page easily.  

There is a series of **introduction videos** created for users to explore the data. To get the link to the videos, please contact **Professor Daniel Amyot** `damyot@uottawa.ca`.  

## Dashboard Pages

The screenshots below are from the sandbox database, thus not reflecting the real data.  

* **Members**
<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/ec33c81f-872a-476b-bf75-126acde2d826" width = "650">  

* **Organizations**
<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/f045f9fb-1713-429f-8e21-144223bde182" width = "650">  

* **Products**
<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/ac7a4d87-e98a-4dd6-b2b6-e71aaca8346b" width = "650">  

* **Grants**
<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/620d98d3-bb90-4095-be76-c3d92afdd38c" width = "650">  

* **Supervisions**
<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/981e4154-e237-4719-b4f4-0346c6133fe4" width = "650">  

* **Events**
<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/aae075f6-3914-450b-9d3b-44a9e39cf179" width = "650">  

## Share the Dashboard with Others

To share the dashboard with others, please open the dashboard and refer to the section below: [Share the Dashboard](https://github.com/liferesearchapp/life-research-members-portal/wiki/Power-BI-Dashboard#share-the-dashboard)

## Refresh the Dashboard

To get the dashboard with refreshed data, please contact the developer to publish a refreshed version for you with **the same file name**.

# Instructions for Maintainers/Developers

To get yourself on track smoothly, you are very recommended to read the [Instructions for users](https://github.com/liferesearchapp/life-research-members-portal/wiki/Power-BI-Dashboard#instructions-for-users) together with the instruction videos before developing.

## Get Data from Azure

To get data from Azure, please refer to this section under database: [Connect with Power BI](https://github.com/liferesearchapp/life-research-members-portal/wiki/Database#connect-with-power-bi)  

Please develop with the **Vercel database** first. You can re-connect the dashboard to LRI's working database once your updates get approved.  


* **Server:** `life-app-server.database.windows.net:1433`
* **Database (Vercel):** `lri-database`
* **Database (Working):** `life-database`
* **Username:** `liferesearchapp@life-app-server`
* **Password:** `[for security concerns, please contact damyot@uottawa.ca or hairong_xu@outlook.com]`

## Switch Databases in Power BI File

It is straightforward to switch databases in a Power BI file when the databases share the same schemas and table names.  

For example, when you want to change the connection from `lri-database` to `life-database`, just go to **Data Source Settings -> Change Source...**, then change the database name to **life-database**. Click on **OK -> Close** to save your changes and refresh the data, you should be all set.  

<img alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/f2b5f5fa-274b-432d-bdae-cb262eabd2a8" width = "670">

## Table Relationships

Please note that not all relationships described in the database schema are active in Power BI. This is due to the limitation of Power BI on handling multiple many-to-many relationships.  

To view/modify all active relationships, click on **Table View -> Manage Relationships**.

<img width="650" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/56190841-6549-4aed-bf52-a128d9434ff1">

## New Tables Created in Power BI

To enable several features, we have created three duplicated member tables for the **Supervisions** page.

<img width="300" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/aedea728-ef8c-4a97-a734-5b5b19bd8ae7">  
  

Please do not worry about the maintenance of those tables. Although not defined in the database schema, they will update themselves when the **"Members"** table gets updated. Please see an example of the PowerQuery of those tables below:  

<img width="650" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/70f74884-f146-4e8e-afd1-89bba6953862">

## Customize Dashboard Theme

To customize the current theme of the dashboard, go to **Report View -> View -> Customize Current Theme**.

<img width="371" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/7d954807-e10c-49c4-a30a-ad39fe232557">

Then, you will be able to change the color plan for the dashboard. The theme colors currently used for the navigation pane are colors **# 1, 2** and **6**. 

<img width="589" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/6807102e-8980-48f9-a035-2376b4382510">

## Publish the Dashboard

Please make sure you publish the dashboard under a Microsoft account that has a **Power BI Pro** license.  

Click on **File -> Publish -> Publish to Power BI** to publish the report.  

<img width="440" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/8b5d8953-5e1f-4bb9-a662-90063b5f5397">

After publishing, click on the first link to access the dashboard online. You can also find the dashboard in your OneDrive portal.

<img width="440" src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/b8ff991e-1ecb-4897-9986-d05ec20b6cec">

## Share the Dashboard

You can share the Dashboard once you completed publishing. Configure the sharing options to make sure you are not granting too many rights to the people you share with.

<img width="560" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/0048da87-e6d4-4299-9bdb-bd4c40699d28">
<img width="560" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/f0bf3402-375a-400b-801b-16fc1c2d76c6">

## Refresh the Data

To refresh the data, simply click on **Home -> Refresh** in your local .pbi file, and **[Publish the Dashboard](https://github.com/liferesearchapp/life-research-members-portal/wiki/Power-bi-dashboard#Publish-the-Dashboard) again** (to replace the previous dashboard) with the same file name.

<img width="596" alt="image" src="https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/6f136391-6fdd-423c-939d-bb5476d87792">


# Future Enhancement

Here are several ideas for potential future enhancement:  

* **More Visuals**  

Currently, there are only 3 visuals on the **Organizations** page. We can create more visuals to help users to explore more insights.  

* **Accommodate the new database schema & more institutes**  

The schema for the LRI database will be modified very soon to adapt to more institutes, e.g. DLRI. It's important to adjust the filter conditions to ensure only one institute's data is included in its dashboard. Also, it would be great to apply the current dashboard structure for future institutes like DLRI, and customize the dashboard theme according to the institute's marketing handbook.  

* **Schedule Refresh**  

Currently, we have to refresh the data manually. It would be great if we could set up the **Schedule Refresh** in the Power BI portal, so the dashboard will refresh itself automatically. This would require the maintainer to set up a personal data gateway. For more information, please refer to Microsoft's official documentation: [Configure scheduled refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-scheduled-refresh)
















