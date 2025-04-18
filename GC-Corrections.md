While working on the Equipment Management Feature, I found the following which I have corrected:

**src/Gui/AthleteTab.cpp**
The saveState() call casues any loaded perspectives to be saved twice when GC exits, once here and once the when the
AbstractView's destructor is called, in https://github.com/GoldenCheetah/GoldenCheetah/pull/4636	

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

The following are not called or used, see https://github.com/GoldenCheetah/GoldenCheetah/pull/4635
	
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

Each view has a hw perspective attribute defined that is never used and has been deleted, see https://github.com/GoldenCheetah/GoldenCheetah/pull/4634

`        Perspective *hw;`
		