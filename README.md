# Interview Prep Jira Template

This package contains 6 epics and 105 stories. Behavioral Interviews and Mock Interviews are intentionally empty so each person can tailor them to target roles. The 68 Blind 75 stories exclude all Hard questions. Ten retired product-specific system design deep dives are excluded.

## Import into Jira Cloud

1. Create a new Jira Software **Scrum** space (team-managed is simplest).
2. Open Jira's CSV import workflow. Use an administrator account if Jira asks for import permission.
3. Select `interview-prep-jira-template.csv` and map its columns: **Work type**, **Summary**, **Description**, **Work item ID**, and **Parent**. Keep the CSV row order and import epics and stories together; Parent refers to the template's Work item ID, not an ID from the original Jira site.
4. Review the import preview and confirm that stories sit under their epics. Imported work is unassigned and ready for your own monthly sprints.

The file contains no assignees, due dates, or prefilled sprints. Course and problem links in descriptions point to public resources. The recommended learning order is written in the Python and System Design epic descriptions. Jira's import options and field labels can vary by site; map by meaning if the interface uses a different label.

Source: Atlassian's [CSV preparation guide](https://support.atlassian.com/jira-software-cloud/docs/prepare-a-csv-file-for-import/).

