### Average WTU Maximization:

#### What WTUs are:

WTUs are a method some universities use to give a portion of their indirect returns from professors' research projects back to the professors. It offers a premium if professors use them to opt out of on-campus responsibilities, but only 1/2 value if they put the money towards professional development.

#### Script details:

This script calculates optimal WTU bands based on average indirect returns for a given research project. If a project's total budget falls inside a band, it receives the list number of WTUs, plus 1/2 value for partial WTUs.

This script subsidizes low return projects so all professors get at least 2 WTUs. Additional lines can be added / subtracted to subsidize more / less projects.

#### Variables used:

1. Total project budget (total)
2. Indirect returns received by the university (indirect)
3. Year that the dataset is from (yr)

#### What's returned:

Returns data frame consisting of:

1. Number of WTUs
2. Number of projects between bands
3. Minimum band
4. Maximum band
5. WTU costs
6. Partial WTU costs
7. Total costs
8. Indirect returns
9. Difference (indirect returns - total costs)
10. Totals for each category
11. At what point professors start earning partial WTUs.