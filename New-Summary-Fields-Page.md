Branch: https://github.com/paulj49457/GoldenCheetah/tree/shared-summary-field-page

Code: https://github.com/GoldenCheetah/GoldenCheetah/compare/master...paulj49457:GoldenCheetah:shared-summary-field-page

**Please backup your metadata.xml configuration file before evaluating this PR.**

This PR moves the Summary column from the Options->Fields Page ( see https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields ) to a separate new page called **Summary Fields**, which allows:

1. The summary text fields to be defined for each Sport or SubSport, allowing more relevant fields for each type of activity to be displayed, for example, average speed for bike activities and average pace for running.
2. The display order within the summary field text can be controlled independently of the screen tab position in the Fields page.

Note: This PR will automatically transfer Summary column information from the metadata.xml file into the new page under a wildcard entry, which is functionally equivalent to the current GC functionality.

The new **Summary Fields** page:

<img width="1081" height="909" alt="image" src="https://github.com/user-attachments/assets/70257198-6eb3-440f-99e9-782c3e39a5c2" />


A wildcard entry "*" can be added to capture all other activities, this must be placed last in the list, as matching is from top to bottom for the keywords defined in the **Summary Fields**

The ride navigator display for the above configuration:

<img width="501" height="370" alt="image" src="https://github.com/user-attachments/assets/317d81e9-3723-4e88-9539-e5e53d1cfb45" />

Note: This PR also hides the Calendar Text & Data fields from the Options->Fields page as they should not be editable by the user, and the Data field is already read-only on Extra tab. As they are special fields a read-only tile can be created to display them if required in the overview. 

The new Metadata.xml configuration would be :

	<summarykeywords>
		<summaryfield>"Sport"</summaryfield>
		<sumkeyword>
			<sumfield>"Time Moving"</sumfield>
			<sumfield>"Distance"</sumfield>
		</sumkeyword>
	</summarykeywords>

The configuration for the example above is:

	<summarykeywords>
		<summaryfield>"Sport"</summaryfield>
		<sumkeyword>
			<sumkeywordname>"Other"</sumkeywordname>
			<sumfield>"Notes"</sumfield>
		</sumkeyword>
		<sumkeyword>
			<sumkeywordname>"Hiking"</sumkeywordname>
			<sumfield>"Distance"</sumfield>
			<sumfield>"Notes"</sumfield>
		</sumkeyword>
		<sumkeyword>
			<sumkeywordname>"Bike"</sumkeywordname>
			<sumfield>"Average Speed"</sumfield>
			<sumfield>"Distance"</sumfield>
		</sumkeyword>
		<sumkeyword>
			<sumkeywordname>"Run"</sumkeywordname>
			<sumfield>"Pace"</sumfield>
			<sumfield>"Distance"</sumfield>
		</sumkeyword>
		<sumkeyword>
			<sumkeywordname>"*"</sumkeywordname>
			<sumfield>"Time Moving"</sumfield>
			<sumfield>"Distance"</sumfield>
		</sumkeyword>
	</summarykeywords>

and within the Fields configuration the fielddiary xml element has been removed.