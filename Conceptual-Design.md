# [Conceptual Classes](https://lucid.app/lucidchart/d6ffc9a6-4cc7-4089-a5fc-4b1b5a175c45/edit?invitationId=inv_f3e186e4-e13b-4b63-bc12-96d4501bad1d)

## Character
### Fields
- Name
- Level
- Class (Named CharClass to avoid ambiguity)
- Race
- Stats (includes HP)
- Background
*stores arraylist of equipment*
### Methods
- generateStats() - randomly assign stats, possibly weighted by background
- generateRace(Race r) - randomly assign race unless race is specified in parameters (maybe null check to see if undetermined race)
- generateCharClass(CharClass c) - randomly assign CharClass unless specified
- generateBackground(Background b) - randomly assign background unless specified
- generateLevel(int l) - assign level unless specified. In this case, the default value will be 1, and not random if unspecified.
- adjustStats(Race r) - apply racial bonuses
- rollDie(int n) - reusable method for simulating the roll of a die with n sides
- getters/setters

## CharClass
### Fields
- Name
- Hit Die
- Features
### Methods
- generateHp(int level, int hitDie)

## Stat
### Fields
- Name
- Value

## Race
### Fields
- Name
- Stat Changes
- Features

## Background
### Fields
- Name
- Features

## Feature
### Fields
- Level
- Title

## Data Manager
### Methods
- Read/Write Operations - for saving and loading character sheets made in Character Forge

# Diagram
![UML Classes](images/ConceptualClasses/Classes.png "UML representations of the classes discussed on the page")
