## [Account Login](https://ece-scholarships.atlassian.net/browse/AG-136)
_Completed by Jack Stockley - 3/28_

PR - [#21](https://github.com/sep-23/team_02/pull/21)

As a User, so that I can verify only authenticated users can use the program, I want to be able to log in to created accounts.

#### Acceptance Criteria
 - User has the ability to log in and access stored data. 
 - When user takes actions (reviewing students, updating data) the resulting stored feedback is tied to their account login

#### Technical Details
 - Sign in using University Sign-on? 
 - Connect to Teams/Sharepoint?

#### Screenshots


![](https://user-images.githubusercontent.com/34308937/227798286-48100e9c-5ccd-46c2-a67d-5892d674ec15.png)

![](https://user-images.githubusercontent.com/34308937/227798290-1e457438-67ef-4bbb-a3b2-71bbb4c32f92.png)

## [Update CRUD Scholarships](https://ece-scholarships.atlassian.net/browse/AG-201)
_Completed by Austin Beschen - 4/9_

PR - [#25](https://github.com/sep-23/team_02/pull/25)

Feedback from Mona: Allow for criteria to be grouped where only one is needed, etc. For example, ACT score OR SAT score OR Class Rank.

#### Screenshots

![](https://user-images.githubusercontent.com/89704238/229385398-3ef7e00d-47ba-4488-9d1d-9566e086f00a.png)

## [See useful similar column metrics](https://ece-scholarships.atlassian.net/browse/AG-199)
_Completed by Brandon Egger - 4/9_

PR [#27](https://github.com/sep-23/team_02/pull/27)

#### User Story
As a user,
I find the current similar column details confusing
and would like more clear metrics on what row data is different between the similar columns

#### Notes

 - Some ideas for useful metrics:
 - If a column has <10 unique values found on it, show the unique values within that column.
 - Give a recommendation to the user on whether you would suggest merging
 - Show how many columns are different
 - Split the df into the similar columns on the left, and editable final column on the right (to make it more clear to the user which is editable and which isn’t)
 - Add some detailed wording explaining what is happening, be clear and concise

#### Screenshots

![](https://user-images.githubusercontent.com/13079136/230754426-6b1ae96e-1ac6-4e8c-990f-c19d542b6ec4.png)

![](https://user-images.githubusercontent.com/13079136/230754430-1412fdf3-f48b-41bd-8c70-7a24445c93d5.png)

![](https://user-images.githubusercontent.com/13079136/230750770-620a2a6b-ec30-4fe9-83fc-17d3a01d9365.png)

## [Create similar column LUTs](https://ece-scholarships.atlassian.net/browse/AG-198)
_Completed by Brandon Egger - 4/9_

#### User Story
As a user,
So that similar columns with different formats can be merged,
I’d like to be able to supply and edit a JSON configuration file for common column and lookup/conversion values for the possible inputs they have

#### Notes
 - For example:
   - Ethnitices and Ethinicity have different enum values in their column. There should be a JSON object which the similar column merging can use to combine these columns and provide a better final column view.
