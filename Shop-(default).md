# Bedwars Default Shop

The default `shop.yml` is located in the code-part of this repository:
https://github.com/Yannici/bedwars-reloaded/blob/master/src/main/resources/shop.yml

# Editing shop.yml

Feel free to modify your `shop.yml` however you like it.

## General Structure

`shop.yml` is a `YAML`-file. The `YAML`-layout has one very important thing to keep in mind: Indents being used for structuring the file always consist of two spaces (no tabs!).

```yml
shop:                                              # just something to start shop.yml
  blocks:                                          # # category key - needs to be unique - hidden for players
    item: SANDSTONE                                # # # material which is shown in category selection
    name: "Blocks"                                 # # # name of the category which is shown to players
    order: 10                                      # # # integer value for ordering multiple categories
    permission: bw.base                            # # # permission for accessing this category
    lore:                                          # # # lore (list) constructs a description for this category
    - "Get to the others! Possible with blocks."   # # # # list of lore-lines - add more lines if you'd like to do so
    offers:                                        # # # offers (list) - add your offers for the category there
    - reward:                                      # # # # reward is the item the player can buy
      - type: STAINED_CLAY                         # # # # # add an itemstack here, use a material (type)
        amount: 2                                  # # # # #   and give information about the amount being offered
      price:                                       # # # # price is the item the player needs to give for buying
      - type: CLAY_BRICK                           # # # # # add an itemstack here, use a material (type)
        amount: 2                                  # # # # #   and give information about the amount being offered
```

## Example with two (or more) categories

```yml
shop:
  blocks:                                         # here is where your first category starts
    item: SANDSTONE
    name: "Blocks"
    order: 10
    permission: bw.base
    lore:
    - "Get to the others! Possible with blocks."
    offers:                                       # how to add more offers to the offer section is being explained below
    - reward:
      - type: STAINED_CLAY
        amount: 2
      price:
      - type: CLAY_BRICK
        amount: 2
  swords:                                         # here is where your second category starts
    item: DIAMOND_SWORD
    name: "Swords"
    order: 20
    permission: bw.base
    lore:
    - "Get a sword for attacking your enemies"
    offers:                                       # how to add more offers to the offer section is being explained below
    - reward:
      - type: IRON_SWORD
        amount: 1
      price:
      - type: GOLD_INGOT
        amount: 3
                                                  # feel free to add more categories...
```

## Example with two (or more) offers in a category

```yml
shop:
  blocks:
    item: SANDSTONE
    name: "Blocks"
    order: 10
    permission: bw.base
    lore:
    - "Get to the others! Possible with blocks."
    offers:                                       # "offers" is a list. you can add multiple offers here.
    - reward:                                     # first offer (with all information - see "General Structure")
      - type: STAINED_CLAY
        amount: 2
      price:
      - type: CLAY_BRICK
        amount: 2
    - reward:                                     # second offer (with all information - see "General Structure")
      - type: ENDER_STONE
        amount: 2
      price:
      - type: IRON_INGOT
        amount: 2
                                                  # feel free to add more offers...
```