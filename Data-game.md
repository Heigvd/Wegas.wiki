# Game data

Let’s dive into the data of game model, game and session.

## gamemodel
### gamemodelcontent
### gamemodellanguage

## game
### gameadmin

## gameteams

## team

The name is unique for a game.

```mermaid
classDiagram
class Team{
  id : Long
  createdTime
  declaredSize
  name : String
  notes
  refId
  status
  createdBy : User
  gameTeams : GameTeams
  privateInstances : List<VariableInstance>
}

invitations

## player
A user playing in a team.

```mermaid
classDiagram
class Player{
  id : Long
  refId : long
  version : Long
  status : Status
  team : Team
  user : User
  lang : String
  joinTime : Date
  privateInstances : List<VariableInstance>
}
```