# Overview

The Power BI dashboard for LRI was first introduced in Winter 2024. There are 6 pages in total, showing the information of LRI's Members, Organizations, Products, Grants, Supervisions and Events.
On the left of the dashboard is a navigation bar. By simply clicking on the icons, the user will be able to navigate to the page easily.

<img src = "https://github.com/liferesearchapp/life-research-members-portal/assets/149320956/ec33c81f-872a-476b-bf75-126acde2d826" width = "650">


# Instructions for Maintainers/Developers

## Get Data from Azure

To get data from Azure, please refer to this section under database: [Connect with Power BI](https://github.com/liferesearchapp/life-research-members-portal/wiki/Database#connect-with-power-bi)

Please develop with the **Vercel database** first. You can re-connect the dashboard to LRI's working database once your updates get approved.

* **Server:** `life-app-server.database.windows.net:1433`
* **Database (Vercel):** `lri-database`
* **Database (Working):** `life-database`
* **Username:** `liferesearchapp@life-app-server`
* **Password:** `[for security concerns, please contact hxu166@uottawa.ca]`

## Switch Databases in Power BI File

To switch databases in a Power BI file, it would be easier if the databases shared the same schemas and table names.


