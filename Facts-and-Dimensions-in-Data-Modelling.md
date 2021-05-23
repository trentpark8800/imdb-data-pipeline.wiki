When modelling data [generally] what is being referred to is the underlying structure of the data in a storage location. This could include things like data format, the attributes within the data and the relationships among them.

When it comes to storing data specifically for analysis (i.e. not recording data but using it for insight generation) the most well-known modelling paradigm is that of the 'Data Warehouse'. A data warehouse is a place to store data from multiple sources (preferably those which initially record the data) in a simple to use format for business intelligence. 

The preferred schema to use within a data warehouse is the 'Star-Schema' (and it's cousins the Snowflake Schema and the Constellation Schema) - why are these used? This is because they offer flexibility (i.e. they are Agile as you can add entities to them on the fly), performance efficiency (in tools like Power BI or SQL these schemas are super efficient) and are simple to use by those wanting to do analysis.

**As a note:** Star Schemas are inherently relational - i.e. leverage relationships within the data and thus fall in the SQL side of things (instead of NoSQL), but in the modern era many adaptations can be made to include non-relational data.

# Some brief definitions:
* A dimension table stores columns which are dimensions - i.e. attributes in the data which can be treated as independent variables (think about things like dates, names or categories).
* A fact tables stores columns which are measures - i.e. attributes in the data which could be considered dependent variables (think about monetary amounts, ratings and counts).
* A Star Schema will have central fact tables which are related to multiple dimension tables - this makes sense as now a user can query measures with respect to different dimensions (example - looking at monetary values (measure) over time (dimension)).

# Resources to learn about Data Warehouses and Star Schemas:
* [Wikipedia](https://en.wikipedia.org/wiki/Star_schema) is always good.
* [This blog-post](https://medium.com/@marcosanchezayala/data-modeling-the-star-schema-c37e7652e206) explains what a Star Schema is, in depth.
* [An entire coursera specialization](https://www.coursera.org/specializations/data-warehousing) on the topic.

**P.S.** This type of modelling may seem like 'overkill'. Many analysts suffer the fate of thinking that a 'single flat table' is a sufficient data model and that there is 'no need for fancy modelling', or that 'for the MVP a single table is sufficient'. **Be Ware** flat tables are NOT efficient nor are they flexible you will quickly find yourself running into performance issues when using a flat table as your 'model'.
You have been warned!