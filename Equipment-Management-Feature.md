**Branch** https://github.com/paulj49457/GoldenCheetah/tree/shared-xml-equipment-management-feature

**Code** https://github.com/GoldenCheetah/GoldenCheetah/compare/master...paulj49457:GoldenCheetah:shared-xml-equipment-management-feature

This PR supports equipment management/maintenance, you maybe using GoldenCheetah to achieve optimal human performance but if your equipment is not maintained and reliable then it will all be wasted effort. This feature supports multiple athletes and can be configured to track equipment at any level of granularity required, automatically recording equipment usage as activities are added to GC.

If you have used/merged any previous version of this feature please note the following, (these changes prevent issues when new views or charts are added to GC):
- Backup your existing equipment-perspective.xml file, then modify as follows:
- Change the single instance of type="16" to type="128"
- Change all occurrences of chart id="51" to chart id="99"
- If you have previously created an EquipmentLink meta data item, this needs to change from a SHORTTEXT field to a TEXT field.
- The old format of the equipment-perspective.xml file will be automatically transferred to equipment-data.xml on first application run.

If you have not used this feature before, equipment-perspective.xml & equipment-date.xml files will be created on first application run in the GC root directory (the one with the Athlete folders).

Any feedback or guidance on future development would be useful.

**Design Aims:**

- To be as generic as possible, support multiple equipment & components
- Support multiple athletes
- Supports multiple equipment link values in activities and tiles
- Use existing GC capabilities:
       - Using the perspective mechanism to loading/save equipment information.
       - Use the GCChartWindow to support importing/export of chart templates.
- Minimise the number of Metadata items added to GC activities

**Description**
This PR will create a new unpopulated “EquipmentLink” metadata item in all activities to provide a mechanism to link an activity to an equipment link item defined in the new page. The diagram below tries to illustrate the relationships between the equipment items:

![Equipment Overview 2](https://github.com/user-attachments/assets/6f2694b4-aa23-4445-b6ee-6309b13fdaf6)

An Equipment Overview chart is created as shown below: 

 ![image](https://github.com/user-attachments/assets/0b4688e2-109e-4850-aac1-c1635305d3de)

Each Equipment Overview chart can contain one or more of the following tiles:

- Equipment Item
- Equipment Overview Summary
- Equipment History
- Equipment Notes

![image](https://github.com/user-attachments/assets/cdcdbc3d-cc57-4fc5-8153-06b833f63f47)


Each Equipment Tile can be configured using the **Tile Settings** dialog:

![image](https://github.com/user-attachments/assets/b1b05a67-95f6-4aa8-953c-f021208be05b)

The **Tile Settings** dialog supports the following fields:

- **Name**: Short descriptive name of equipment item
- **Manual dst**: Any distance the equipment item has covered not captured by GC activities
- **Manual elev**: Any elevation climbed the equipment item has covered not captured by GC activities (can be hidden in chart menu)
- **EqLink History**:A list of equipment link values and the dates when they are active:
> - EqLink Name: The EqLink Name used within the activities Equipment Link metadata field
> - Start Date: The first use of the equipment item
> - End Date: Last use of the equipment item

- **Replacement dst**: Replacement distance for the equipment item (highlights yellow on the tile when distance exceeded), setting a zero value disables this feature.
- **Replacement elev**: Replacement elevation climbed for the equipment item (highlights yellow on the tile when height is exceeded), setting a zero value disables this feature (can be hidden in chart menu).
- **Notes:** Information specific to the equipment item  (can be hidden in chart menu).

The **Equipment Item Tiles** will display totals for all the activities with matching Equipment Link text and restricted to any Start Date/End Date range defined.

The Tiles main distance value will be displayed as follows:
- Blue if today's date falls within the equipment's date range.
- Greyed out if today's date falls outside the range defined by the End Date.
- Yellow if the replacement distance, elevation or date are over the user entered value
- Yellow if the equipment use date range is invalid
- Yellow if the equipment link is not an auto completer value

The **Equipment Summary Tile** provides totals for all activities matching the Equipment Link text or if the Equipment Link field in the Tile is left empty then it provides a summary of all GoldenCheetah's activities for the open athletes.

The **Equipment History Tile** provides location to hold time ordered information about the chart's equipment.

The **Equipment Notes Tile** provides location to hold general information about the chart's equipment.

Tiles can be cloned or moved between equipment pages by right clicking and selecting the option from the popup menu, the example shows some test page names (Synapse-2014, Tarmac-2016, etc) :

![Screenshot 2024-09-01 161731](https://github.com/user-attachments/assets/2f375216-6f7b-45bd-953c-206d19228ea0)

Also any equipment link metadata tile on an overview page now includes a right click popup to quickly select the equipment used for the activity (only supports a single equipment entry):
 
![Screenshot 2024-09-01 161936](https://github.com/user-attachments/assets/55bbb280-3f58-462d-8631-c87a17b265f7)

The Equipment Overview pages can be exported as gcharts, so templates for bikes or other equipment can be created and then duplicated by importing them. The tiles will need to be populated, as these are effectively new tiles.

![image](https://github.com/user-attachments/assets/0e6a7ced-4087-4d78-9dd3-6e673d0c846c)

![image](https://github.com/user-attachments/assets/56ca071f-448c-4e4e-8ec1-9d70a0a44dc8)

The values and totals displayed in the Tiles are computed dynamically from those athletes who are open within GC, as athletes activities are only loaded by GC when an athlete is opened.

The Equipment Overview supports metric and imperial units, modifying them in Tools->Options dialog will update the user entered values and recompute all other values and totals.

To define multiple EquipmentLink values in an activity, they must be comma separated, so for example BIKE1, POWER-METER.

Tags cannot include any internal spaces, so "BIKE 1" will be replaced by "BIKE1" by the input parsing.

Corner Case Note: If an equipment is used by two athletes in the same activity (tandem bike), and the activity is added for both athletes with the same equipment specified, then this will result in the recorded mileage being doubled. This is easily fixed by adding the equipment to only one athlete.

**Brief Design Information:**

- A new equipment view class EquipView has been created derived from AbstractView.
- In the MainWindow the Equipment View is a new view stack (value =2) .
- The Equipment view has a single perspective that cannot be altered by the user.
--The perspective selector in the MainWindows tool bar is hidden when the Equipment View is selected
--The MainWindow's perspective management of athlete specific views is ignored when Equipment View is selected
- An OverviewEquipmentWindow is derived from the existing OverviewWindow
- The OverviewEquipmentWindow tiles (equipment, notes & summary) are derived from the ChartSpaceItem class.
- The values within the tiles are recomputed upon page display or for individual tile updates by a new EquipCalculator class, this uses a thread implementation similar to that found in the RideCache class.
- The equipment-perspective.xml file & equipment-data.xml files are shared between all athletes.
- The equipment-perspective.xml file only holds the tile's title and equipment reference (QUuid).
- The equipment-data.xml file holds all tile information that cannot be derived/re-calculated, this simplifies keeping the displayed values correct. The file is loaded by the EquipView class and saved upon destruction, as per the other derived AbstractView classes.

