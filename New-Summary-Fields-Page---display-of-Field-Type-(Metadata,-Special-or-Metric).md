**Branch**: https://github.com/paulj49457/GoldenCheetah/tree/shared-data-fields-type-displayed-and-summary-fields

**Code**: https://github.com/GoldenCheetah/GoldenCheetah/compare/master...paulj49457:GoldenCheetah:shared-data-fields-type-displayed-and-summary-fields

I have been looking at the Options->Fields page, and have created a PR to:

1) New Summary Fields Page changes as they both alter Diary/Summary fields flag.

2) Display whether a field is a Metadata, Special or Metric field in a new Category column so that it is easy to confirm that overridden field names are correct, the Category column is auto populated depending on the text in the Field Column, 

3) The field type is now auto populated for Special & Metric fields, this ensures they are correct.

4) The values field is now stretched given that interval expressions hasn't been implemented.

5) The un-implemented interval expression field has been hidden.



Data Fields Wiki reference: https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields

New appearance below:

<img width="1092" height="910" alt="image" src="https://github.com/user-attachments/assets/f23e379b-8be0-4e49-9bcd-f5caf05187ff" />
