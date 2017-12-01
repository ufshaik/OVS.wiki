# Welcome to the OVS wiki!
The Project as of 02-Nov-17 only has a prototype.

The node.js Implementation will start soon.

02-Nov-17
Technologies being used:
Html5, Bootstrap, Node.js, Express, Pug or Evs

03-Nov-17
## Iteration 1:

*  1. EC Module:
Manage candidate use case is working wiz..add,remove and update candidates
Manage Voter use case is working wiz..add,remove and update voters

* 2. Voter Module:(Register)
The voter is able to register to database. The values are displayed on election committee side.

Once in login page, Registration works. To check if it works please log out and then click on Em. Once in Em got to add voters and you can view voters. Same with candidates you can view and add in the same page.

> file url:
> /addcand
> /addvoter

## _**Project Description:**_
The project is split up into 4 parts. One for each use case wiz.,
1. Candidate
2. Party
3. Voters
4. Election Manager (aka EM)

All the functionalities of each module are described in detail below.

`1. Candidate:`

•	Candidate can register if he doesn’t have an account or login if he has one.

•	Once the candidate is in his page, he/she can then do operations related to a candidate.

Edit Details:
A candidate can edit his/her personal details from the edit functionality on this page.

Check Party:
A candidate can check all the available parties on this page.

Enroll to a Party:
If a candidate wants to enroll to a party, he should copy the name from the party’s he/she viewed and then go to the request box and send his request to the selected party. If the candidate is selected, he will have the name of the party in his Party Name field.

Enroll into a Presidential Election:
If a candidate wants to enroll into a presidential election he/she should go the request box and send his request of approval to the EM. The EM then decides on the approval.

Enroll into a District Election:
If a candidate wants to enroll into a presidential election he/she should go the request box and send his request of approval to the party. The party then decides on the approval.

Elections: 
Through this page, the candidate can see all the status on the elections which includes District and Presidential elections and all its sub categories as well. This is also where the candidate can check for a spot in elections and apply for it through the request box.

`2. Party:`

•	Party can register if it doesn’t have an account or login if it has one.

•	Once the party is in its page, it can then do operations related to a party.

Enrolled Candidates:
A party can see its enrolled candidates once it logs into its account. If it wants to remove a candidate from the party, it can also do so from here. 

Available Candidates:
A party can see all the available candidates, who aren’t enrolled in other parties and enroll them into their own. Before it enrolls it should message the candidate from request box that it is interested in the candidate.

Edit Profile:
A party can edit its own profile.

Elections:
Through this page, the party can see all the status on the elections which includes District and Presidential elections and all its sub categories as well. This is also where the party can check for a spot in elections and apply for it through the request box to the EM.

`3. Voters:`

•	Voter can register if he/she doesn’t have an account or login if he/she has one.

•	Once the voter is in his/her page, he/she can then do operations related to a voter.

Elections:

A voter will have the option to choose from 2 different type of elections,

1. District 

2. Presidential

Once in any of the above, voter can then choose to vote in an ongoing election or check for an upcoming election or view results of a previous election.

Vote:
Voter can vote for any candidate they wish for once they are in ongoing elections and in the candidate profile page.

`4. Election Manager:`

•	Only one Election Manager in the system is created.

•	Once it logs in, he/she can do operations related Election Manager.

Candidates:

Edit Candidates:
Apart from viewing the present details of candidate, Em can edit the candidate’s personal details if they are not able to, upon request from the candidate. 

Enroll Candidates into election:
Em can enroll candidates into an election by adding the elections id and making the relevant values true/false. This is done only if a request is received from a candidate to enroll in a Presidential election or from a party to enroll candidate into the district election.

Edit Party:
Apart from viewing the present details of party, Em can edit the party’s personal details if they are not able to, upon request from the party.

Elections:

Create Election:
Em can create election for presidential and district.

Observe Elections:
Once an election is ongoing, Em can check the election for any malicious activity by looking at the stats of the candidates in that election. If anything looks suspicious Em can take actions such as removing candidate from that election. The same applies to a party as well.

End Elections:
When the time comes, Em can end the election which would tally the final results and post it in the completed elections. Depending on the situation a presidential election can go to a second round or finish in its first round. District election doesn’t have rounds system, an election in district ends and publishes results.
Addition of number of seats and dates related to elections are done in create elections.

While, adding districts to election is part of districts whilst inside ongoing district election.

