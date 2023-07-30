- invites.json :
Contains all players associated with the player who invited them (i.e. the player that they declared with /invitedby)

E.g. if player A & player B are on the server and player A invited player B (i.e. player B used /invitedby A), the file will contain : 
`{"A":null,"B":"A"}`

- rewards.json : 
Contains every rewards that are defined in the format number:group.

E.g. if you defined that players with more that 5 rewards get group "megainviter", the file will contain : 
`{"5":"megainviter"}`