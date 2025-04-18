https://github.com/paulj49457/GoldenCheetah/tree/equipment_management_feature

This PR supports equipment management/maintenance, you maybe using GoldenCheetah to achieve optimal human performance but if your equipment is not maintained and reliable then it will all be wasted effort. This feature supports multiple athletes and can be configured to track equipment at any level of granularity required, automatically recording equipment usage as activities are added to GC.

If you have used/merged any previous version of this feature please note:
1. If you have an existing equipment-perspective.xml file, take a backup, then change all occurrences of chart id="51" to chart id="99"
2. If you have previously created an EquipmentLink meta data item, this needs to change from a SHORTTEXT field to a TEXT field.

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
- Equipment Notes

![image](https://github.com/user-attachments/assets/cdcdbc3d-cc57-4fc5-8153-06b833f63f47)


Each Equipment Tile can be configured using the **Tile Settings** dialog:

![image](https://github.com/user-attachments/assets/b1b05a67-95f6-4aa8-953c-f021208be05b)

The **Tile Settings** dialog supports the following fields:

**Name**: Short descriptive name of equipment item
**Manual dst**: Any distance the equipment item has covered not captured by GC activities
**Manual elev**: Any elevation climbed the equipment item has covered not captured by GC activities
**EqLink History**:A list of equipment link values and the dates when they are active:
- **EqLink Name**: The EqLink Name used within the activities Equipment Link metadata field
- **Start Date**: The first use of the equipment item
- **End Date**: Last use of the equipment item

**Replacement dst**: Replacement distance for the equipment item (highlights yellow on the tile when distance exceeded), setting a zero value disables this feature.
**Replacement elev**: Replacement elevation climbed for the equipment item (highlights yellow on the tile when height is exceeded), setting a zero value disables this feature.
**Notes:** Information specific to the equipment item

The **Equipment Item Tiles** will display totals for all the activities with matching Equipment Link text and restricted to any Start Date/End Date range defined.

The Tiles main distance value will be displayed as follows:
- Blue if today's date falls within the equipment's date range.
- Greyed out if today's date falls outside the range defined by the End Date.
- Yellow if the distance or elevation is over the user entered replacement value
- Yellow if the date range is invalid.

The **Equipment Summary Tile** provides totals for all activities with matching Equipment Link text or if the Equipment Link field in the Tile is left empty then it provides a summary of all GoldenCheetah's activities for the open athletes.

The **Equipment Notes Tile** provides location to hold information about the equipment represented by the Equipment Link.

Tiles can be cloned or moved between equipment pages by right clicking and selecting the option from the popup menu, the example shows some test page names (Synapse-2014, Tarmac-2016, etc :

![Screenshot 2024-09-01 161731](https://github.com/user-attachments/assets/2f375216-6f7b-45bd-953c-206d19228ea0)

Also any equipment link metadata tile on an overview page now includes a right click popup to quickly select the equipment used for the activity (only supports a single equipment entry):
 
![Screenshot 2024-09-01 161936](https://github.com/user-attachments/assets/55bbb280-3f58-462d-8631-c87a17b265f7)

The Equipment Overview pages can be exported as gcharts, so templates for bikes or other equipment can be created and then duplicated by importing them and modifying their page title to the required equipment link text.

![image](https://github.com/user-attachments/assets/0e6a7ced-4087-4d78-9dd3-6e673d0c846c)

![image](https://github.com/user-attachments/assets/56ca071f-448c-4e4e-8ec1-9d70a0a44dc8)

The Equipment Overview information is automatically saved to the equipment-perspectives.xml file in the GC root directory (the one with the Athlete folders).

The values and totals displayed in the Tiles are computed dynamically from those athletes who are open within GC, as athletes activities are only loaded by GC when an athlete is opened.

The Equipment Overview supports metric and imperial units, modifying them in Tools->Options dialog will update the user entered values and recompute all other values and totals.

To define multiple EquipmentLink values in an activity they need to be comma separated, so BIKE1, POWER-METER, please ensure the tags do not include any internal spaces, so "BIKE 1" will be replaced by  "BIKE1" by the input parsing.

**Brief Design Information:**

- A new equipment view class EquipView has been created derived from AbstractView.
- In the MainWindow the Equipment View is a new view stack (value =2) .
- The Equipment view has a single perspective that cannot be altered by the user.
--The perspective selector in the MainWindows tool bar is hidden when the Equipment View is selected
--The MainWindow's perspective management of athlete specific views is ignored when Equipment View is selected
- An OverviewEquipmentWindow is derived from the existing OverviewWindow
- The OverviewEquipmentWindowtiles (equipment, notes & summary) are derived from the ChartSpaceItem class.
- The values within the tiles are recomputed upon page display or for individual tile updates by a new EquipCalculator class, this uses a thread implementation  similar to that found in the RideCache class.
- The equipment-perspective.xml file is shared between all athletes, and only holds information that cannot be derived/re-calculated, this simplifies keeping the displayed values correct. The file is loaded by the EquipView class and saved upon destruction, as per the other derived AbstractView classes.

**While working out how to implement this equipment PR, I found the following which I have corrected, if required these can be put in separate PRs:**

**src/Gui/AthleteTab.cpp**
The saveState() call casues any loaded perspectives to be saved twice when GC exits, once here and once the when the
AbstractView's destructor is called.	

```
void
AthleteTab::close()
{
    // I have deleted the saveState calls below
    analysisView->saveState();
    homeView->saveState();
    trainView->saveState();
    diaryView->saveState();
 
    analysisView->close();
    homeView->close();
    trainView->close();
    diaryView->close();
```

	
**src/Gui/MainWindow.cpp**	

The following are not called or used:
	
```
void
MainWindow::setChartMenu()
{
    unsigned int mask=0;

    // called when chart menu about to be shown
    // setup to only show charts that are relevant
    // to this view
    switch(currentAthleteTab->currentView()) {
        case 0 : mask = VIEW_TRENDS; break;
        default:
        case 1 : mask = VIEW_ANALYSIS; break;
        case 2 : mask = VIEW_DIARY; break;
        case 3 : mask = VIEW_TRAIN; break;
    }

    chartMenu->clear();
    if (!mask) return;

    for(int i=0; GcWindows[i].relevance; i++) {
        if (GcWindows[i].relevance & mask)
            chartMenu->addAction(GcWindows[i].name);
    }
}
```

```
void
MainWindow::actionClicked(int index)
{
    switch(index) {

    default:
    case 0: currentAthleteTab->addIntervals();
            break;

    case 1 : splitRide();
            break;

    case 2 : deleteRide();
            break;

    }
}
```


**src/Gui/AbstractView.h**

I have added a view string attribute to the AbstractView class

`const QString view; // type of view:  "train", "analysis", "diary", "home", "equipment"`
		
and in each View's constructor in Views.cpp they each pass in their view name and description

```
AnalysisView::AnalysisView(Context *context, QStackedWidget *controls) :
        AbstractView(context, VIEW_ANALYSIS, "analysis", "Compare Activities and Intervals")
```
		
this removes the need for the case statements in AbstractView:

```
    QString view = "none";
    switch(type) {
    case VIEW_ANALYSIS: view = "analysis"; break;
    case VIEW_TRAIN: view = "train"; break;
    case VIEW_DIARY: view = "diary"; break;
    case VIEW_TRENDS: view = "home"; break;
```
	
As the view string attribute can be used directly as it is already defined for the view



**src/Gui/Views.h**

Each view has a hw perspective attribute defined that is never used and has been deleted:

`        Perspective *hw;`
		
