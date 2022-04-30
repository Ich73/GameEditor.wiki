This is the manual for the _Dragon Quest Monsters 2: Cobi and Tara's Marvelous Mysterious Key_ plugin.

Navigation:
  1. [Skills](#skills)
     1. [Skill Sets](#skill-sets)
  2. [Shops](#shops)
  3. [Chests](#chests)


## Skills
You can [(i)](#skill-sets) edit skills by modifying the SPs and actions/traits to learn. More options will be added in the future.

### Skill Sets
![Skill Sets](https://user-images.githubusercontent.com/44297391/166123440-100aed81-3b19-43ad-ab47-f59a854e0adc.png)

&#128997; Select the skill to edit.

&#128998; Modify an individual action/trait.
  * SP: Set the amount of SP required to learn the action/trait.
  * Action/Trait: Select the action/trait to learn; this way you can add actions/traits to this skill.
  * Reset the current row.
  * Randomize the current row<sup>[1]</sup>.
  * Remove the current row; this will change the number of actions/traits for this skill.

&#128999; Control buttons for the selected skill.
  * Reset the current skill.
  * Randomize the current skill<sup>[2]</sup>.

&#129001; Control buttons for all skill sets.
  * Reset all skill sets.
  * Randomize all skill sets.

<details><summary><b>[1] Details</b></summary>

  * SP: random value in the possible range, limited by the SP values of the neighboring skills.
  * Action/Trait: randomly chosen action or trait.
</details>
<details><summary><b>[2] Details</b></summary>

  * Number of skills (_size_): possible values and probabilities are:  
    3 (0.26%), 4 (0.52%), 5 (1.04%), 6 (2.08%), 7 (5.19%), 8 (12.99%), 9 (38.96%), and 10 (38.96%).
  * Maximum number of SP: randomly chosen in the range of _size_*5 to 255.
  * SPs: randomly sampled near the curve given by <img src="https://latex.codecogs.com/svg.image?%5Cinline%20%5Ctiny%20(%5Csqrt%5B1.8%5D%7BMaxSP%7D&space;%5Ccdot&space;%5Cfrac%7Bk%7D%7Bsize%7D)%5E%7B1.8%7D" title="Equation"/> for _k_ from 1 to _size_.
  * Actions/Traits: randomly chosen actions or traits.
</details>


## Shops
![Shops](https://user-images.githubusercontent.com/44297391/166126140-ce6973d0-9f60-4fb6-913a-7a2288aebfe4.png)

&#128997; Select the shop to edit.

&#128999; Control buttons for the selected shop.
  * Uncheck all items (no item can be bought in the shop).
  * Check all items (all items can be bought in the shop).
  * Reset all items.
  * Randomize all items<sup>[3]</sup>.

&#128998; Check an individual item to make it available in the selected shop.

&#129001; Control buttons for all shops.
  * Reset all shops.
  * Randomize all shops<sup>[3]</sup>.

<details><summary><b>[3] Details</b></summary>

  * Number of items (_k_): random value from 1 item to 10% of all items.
  * Items: _k_ randomly chosen items.
</details>


## Chests
![Chests](https://user-images.githubusercontent.com/44297391/166126137-1fde84d5-8c09-4526-9207-bc8f60b72f19.png)

&#128998; Modify an individual chest.
  * (Location: see [Location Codes](https://github.com/Ich73/DQM2-FanTranslation/wiki/Event-Files#field); M* is Great Log, A*-F* are Desert-Mistle Key)
  * Item: Select the item found in the chest; or an empty chest; or money.
  * Qty/Stars: Select the quantity of the item; or the number of stars for weapons.
  * Reset the current chest.
  * Randomize the current chest<sup>[4]</sup>.

&#129001; Control buttons for all chests.
  * Reset all chests.
  * Randomize all chests<sup>[4]</sup>.

<details><summary><b>[4] Details</b></summary>

  * Item: random item; or an empty chest; or money.
  * Qty/Stars:
     * for weapons: possible number of stars and probabilities are: 0 (40%), 1 (30%), 2 (20%), 3 (10%).
	 * for money: random amount between 0 and 32767 (maximum value).
	 * for other items: sample a random value and transform it according to <img src="https://latex.codecogs.com/svg.image?%5Cinline%20%5Ctiny%20%5Cleft%5Clfloor%201%20&plus;%201000%20-%20%5Csqrt%5B100%5D%7Brandom%5C(0,%201000%5E%7B100%7D%5C)%7D%20%5Cright%5Crfloor" title="Equation"/>.
</details>
