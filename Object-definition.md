# Item (frontend called stack)
## property
- item id
- display name
- name
- location
- stack size

## Usage


# Recipes
## property 

# Inventory (game)
## property
- unique id
- owner's id
- name
- date
- list of items where each item has:
  - item itself
  - its quantity
  - its slot in the save

## database format
`{
  "owner_id": "1",
  "name":"",
  "date":"10.01.2024",
  "items":[
    {
      "id":"7",
      "quantity":"17",
      "slot":"28"
    }
  ]  
}`

## usage
Saves the user game progression. Stores the items of the user.