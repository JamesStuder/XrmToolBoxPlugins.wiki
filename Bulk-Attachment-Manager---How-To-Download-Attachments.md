To Download Attachments From CRM:

1) Launch XRMToolbox.
2) Connect to organization.
3) Click on "Bulk Attachment Manager".
4) Step 1: Choose what type of attachments to download (email, notes or both).  Once this is done, Step 2 will be usable.
5) Step 2: Choose what to download (All Attachments or Specific Attachments).  If you choose all attachments it will go out to CRM and get the guids of all the records that contain an attachment.  If you chose notes, then it will only get notes, emails will get emails and both will get both.  If you choose all attachments, then when clicking browse you will be asked to choose a location where the files should be downloaded too.  If you choose specific, then you need to provide a CSV file with a list of guids of the note or email records you want to download (not the related record GUID).
6) Step 3: Click Run

As the process runs you will see the list view populate with data and the counter in the window will increase to tell you the progress.  Once done you can choose to export the results from the list view.  It will export these into a pipe delimited csv file. 