Once teams have established plans, they still want to be able to adjust their epic's "Story points" by changing "Story points median" and "confidence" without having to rerun the autoscheduler.

This is possible with a Jira Automation.  This will guide you through creating the automation.

## Step 1: Identifying your custom field ids

Jira automations reference custom fields by their IDs, not their name. So if you created custom fields for "Story points median" and "Story points confidence", you will need to find their field id.

The best way to do this is to:

1. Go to `Issues` configuration
2. Click `Custom fields`
3. Search for your custom fields.


> ![Custom_fields_-_Jira](https://github.com/user-attachments/assets/ac2ee508-d275-40fe-b702-31ecc5a95839)

Once you find your custom field, open the `...` menu and click `Edit details`:

> ![Custom_fields_-_Jira](https://github.com/user-attachments/assets/050bba6a-551d-4737-acaa-8a81ecd5706d)

The URL will have the id.  For example, this instance's "Story points median" field id is `10070`:

> ![Edit_Custom_Field_-_Details_-_Jira_and_Editing_Creating_a_Jira_Automation_to_automatically_update__Story_points__when__Story_points_median__or__Confidence__changes_·_bitovi_jira-auto-scheduler_Wiki](https://github.com/user-attachments/assets/a1055adb-c837-49f8-b9aa-c75b1e96feab)

Repeat this process for both the median and confidence custom fields.

## Step 2: Create the automation.

[automation-rule-20860138-202408010246.json](https://github.com/user-attachments/files/16449321/automation-rule-20860138-202408010246.json)







