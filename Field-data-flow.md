## Code updates
RSIG will generally need to make updates to the code to add plots, variables, etc on a per-project basis. To make changes,
- Changes should be additive (don't delete stuff not being flown for a project - use a boolean to turn it off if you really don't want to see it).
- To commit changes to the repo, either create a branch and a pull request to be reviewed by RSIG and the SEs or if you are not that familiar with github, email your changes to an SE who will commit them.

## Field phase data quality assurance
During a field project the RAF Science and Instrument group will use this tool to assess instrument status and keep track of it in a Google Sheet under the shared Google Drive RAF Science and Instrument Group (RSIG) -> QATools Output -> <year> <project>. For each flight, members of the RSIG team will do the following:
- A PDF of the notebook will be uploaded to this shared drive for reference.
- The <Project> QAQC checklist sheet will be updated with brief notes on instrument status.
- Longer form descriptions of issues should be added to the project-specific notes document.

## Post project data management
- Load PDF's / HTML's to the EOL data system (data.eol.ucar.edu) hidden so they are archived with everything else from the project.
- Tag the version of aircraft_QAtools_notebook with the project name so you can go back and see which version was run to generate the plots.
- Link the tagged version to the dataset in the DTS.