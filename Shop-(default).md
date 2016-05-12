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
        amount: 2                                  # # # # #   and give information about the amount being 
```