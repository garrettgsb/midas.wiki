# How to use this document

Let us stipulate that there are three phases in the design process: Ideation, Design, and Development.  This document is primarily concerned with the second phase, Design, though that won't be exclusive (for example, blobs of Ideation appear throughout).

This is a living document, meant to capture, organize, and refine ideas for the development of Midas. Nothing is ever set in stone, but contents of this document should be thought of as "Canon-for-now," unless otherwise marked. Over time, this document is expected to become increasingly stable as brainstormy ideas converge on design decisions. In general, the document will follow this ordering:

* General to specific (Setting, premise, etc. come before details about game balance and mechanics)
* Early game to late game
* Concrete to nebulous (Within sections, well-developed ideas come before loosey-goosey ones)

Anyone involved in this project may add to the document. If you make a change, please use the tags (listed below) as appropriate.  In general, aside from sections tagged as tentative (e.g. with with the [Idea] tag), edits should be made collectively (with consensus).


### Adding ideas

Many good ideas will not make it into the game. That doesn't mean that we can't add unincorporated ideas to this document, but if we have not explicitly decided that "this is going in," **please prepend the bit about it with an _[Idea]_ tag.**

### When something doesn't seem right

Sometimes, aspects of this document will contradict expectations. When this happens, **feel free to add a _[Discuss]_ tag** to the bit that you think is off. We don't get any notifications about these, so be a sport and bring it up in whatever communication channel makes the most sense.

### When something doesn't seem done

Ideas in this document will sometimes be incomplete or not of a high enough fidelity to be actionable. If an idea is captured here but clearly needs more refinement, **please prepend with a _[Halp]_ tag to indicate that there is still work to be done.**

### When something is actually represented in code

When we think an idea is sufficiently finalized to make a ticket, we should do that: make a ticket and ideally link the ticket.  If you write `[#1](../../issues/1)`, it'll look like this: [#1](../../issues/1)

If there's code in the repo that implements an idea, especially if there's no issue for it, we can link the commit.  If you write `[4bcff63](../../commit/4bcff63)`, it'll look like this: [4bcff63](../../commit/4bcff63).  Alternately, if you write `[PR #12](../../pull/12)`, it'll look like this: [PR #12](../../pull/12).


# Setting

The game takes place in a pre-industrial revolution fantasy setting, perhaps somewhere between standard medieval, and the Steampunk-ish setting of Arcanum: Steamworks and Magick Obscura.


# Player Role

The player is a down-on-their-luck master alchemist and amateur entrepreneur.


# Premise

The player has obtained a Philosopher's Stone, capable of turning lead into gold. The first transmutation succeeded, but due to a miscalculation, the Philosopher's Stone exploded dramatically! Having studied the stone extensively before using it, the player is certain that a new one can be created... But it will take a tremendous amount of resources, both to create the requisite components, and to fund the research & development necessary for the intricate alchemical procedures.

> "Blast and tarnation, your Stone broke! That should be a 1 in 1 million chance! A pox upon it! But bless my stars, the transmutation worked! If you can just get enough money together to build a lab and figure out how to make another philosopher's stone, the world will be your oyster."


# Challenge

Starting from absolutely nothing (except for a small fortune in gold), the player must gradually develop many different income streams, employ competent underlings, and engage in esoteric research.

## Initial Game Challenges

  * **1:** Resource gathering is toilsome
  * **2:** Selling resources is not particularly lucrative
  * **3:** Limited diversity of resources makes the player sluggish to respond to market needs
    - Only one resource type can be gathered at a time (maybe _at all_ to begin with)
    - Only one category of resources can be gathered initially

  **Solutions:**

  * **1** Assets can be upgraded
  * **2** Resources can be sold at market; Market relationships can be improved
  * **3**
    - Players can switch products for a low cost (time, thalers)
    - Other categories of assets may be purchased for a higher cost

## Early Game Challenges

  * **1:** Eventually, having many assets that are highly upgraded becomes unmanageable
  * **2:** _[Idea]_ Resources are being produced at such a rate that prices at the nearest markets are driven down
  * **Competing Goals:** The player must make decisions about how their enterprise will scale.
    - Improve automation by investing in apprentices
    - Improve production by investing in assets
    - Improve profits by investing in markets

  **Solutions:**

  * **1:** Apprentices can be hired, and assigned to toil on behalf of the player.
  * **2:** _[Idea]_ Shipping logistics can be improved to reach markets further away; Merchants can be coaxed into visiting the player more frequently;


# Solutions

## Initial Game
### Assets can be upgraded

At the most basic level, an asset's Tier can be increased, by expending some resources (Thalers and time?).

The primary effect of this is to increase the productivity of the asset, along its main dimension.  Productivity increases linearly with Tier.

Also, increasing the Tier improves a secondary characteristic specific to the asset. For example, decreasing the dehydration rate of farms; Improving the prospect rate of mines; Increasing (and overlapping) the hitbox for mills.  _[NB]_ : those proposals for secondary characteristics are fit to be built, but only as prototypes.

Each tier also gives a Perk Point, which can be spent to buy a Perk.  Perks can usually only be bought once (maybe there are some Perks that can be bought a small number of times more than once).  Different assets have different sets of Perks, which is part of what gives them their unique heritage flavour.

_[Idea]_ maybe perks have inter-perk dependencies

_[Idea]_ Maybe Tier controls what perks you can do

_[Idea]_ Perk idea/examples: 
 * specializing in one resource
 * faster cooldown time
 * a "slurry processor" for mines, which has a chance of adding a small amount of other metals to each haul.

_[Idea]_ Maybe research can unlock new perks.

### Resources can be sold at market

_[Halp]_

### Market relationships can be improved

_[Halp]_

### Different asset types may be purchased (eventually)

_[Halp]_

### Players can switch products for a low cost (time, thalers)

_[Halp]_

### Other categories of assets may be purchased for a higher cost

_[Halp]_


## Early Game
### Apprentices can be hired, and assigned to toil on behalf of the player

_[Halp]_

### _[Idea]_ Shipping logistics can be improved to reach markets further away

_[Halp]_

### _[Idea]_ Merchants can be coaxed into visiting the player more frequently

_[Halp]_ We don't actually have the concept of "merchants," other than when we talked about how mills get their input material: A conversation ensued about merchants showing up with, say, timber, and leaving with lumber... And maybe merchants pick up other stuff, too.

# Sub-Games


## Resource Gathering: The Four M's

### Meta: Basic Industry

By "Basic Industries", we mean the industries that the player can buy at the beginning.  We're still evolving exactly which those will be, but for now the plan is: Farms, Mines, Mills

Basic Industries (_[Idea]_ maybe all industries) are re-targetable; their target is selectable somehow.  Each Basic Industry has a list of resources it could possibly select, but not all are available at all times.

_[Idea]_ Maybe there's some delay or penalty for retargeting, but the current theory is that that shouldn't be too heavy.

All three Basic Industries should be balanced so that, under the conditions of early game, they are roughly equivalent in value. That is, players in the first phase of the game should gain no large advantage or disadvantage from the choices they make in this phase. This is because they're temporarily trapped into living with the choice they've made.

_[Idea]_ On the other hand, Garrett wants a mine-start to play meaningfully differently from a farm-start, differently from a mill-start/smith-start/monkey-start.  Analogy with how Starcraft is fundamentally a better game than Warcraft2, because the Protoss aren't just reskinned Orcs or whatever.  This seems great, though there are some concerns.  1) Maybe that is in tension with other game design goals (handwave, handwave).  2) We're not sure exactly how the transition from 1 industry to many industries goes, but it seems like it might happen early enough to make differences moot.

### Mining

Mines produce a type of metal. Clicking on the "Mine" button does some mining, yielding a certain amount of the target resource, and consuming some of that mine's reservoir. If the reservoir is depleted, the mine's performance is severely diminished (_[Discuss]_: lower yield per success? lower success rate?). A mine may "Prospect", which adds to the reservoir.

_[Discuss]_: how do we determine what the mine is going to produce? when you mine, what do you get?

_[Discuss]_: Mine-unique upgrade path possibility: prospecting is more effective.

### Milling

Mills represent processing materials from a raw form into some refined form. We represent this mechanically by clicking a sequence of buttons in order, thereby simulating the milling/refining process. "Higher-grade" tasks/resources require clicking more buttons in order, but have higher yield per completed sequence.

The initial fluff concept for a mill is that people are bringing large batches of raw goods to be milled, and the profit is a share of the output, and thus for this level of output, no inputs are needed. _[Idea]_ On the other hand, late game, we think that maybe there's some option to switch to providing the inputs, resulting in much larger yields (but consuming the inputted resource). Maybe this is not available for all processes.

_[Idea]_: Mill-unique upgrade path possibility: mill button hitboxes are larger (especially the currently-wanted button gets larger).




#### But wait... 

_[Thought]_ Currently, the abstraction for "milling" is "performing a (comparatively) complex task in sequence to produce a good." This is inconsistent with how Mills work-- It's more like how a Smith or a Workshop would work. I have two thoughts stemming from this:
  - a) Mills should maybe be renamed to Smiths, retaining current behavior
  - b) Instead or in addition, a Mill could be an Asset that works like this:

**_[Idea]_ Alternative Mill Behavior**

A Mill has a Hopper and a Wheel as inputs. While the Hopper contains an input resource, the Mill will produce an output product on each tick as long as the Wheel is turning. At first, turning must be done manually, but eventually a Water Wheel or Wind Vanes (etc.?) may be purchased, causing the wheel to turn automatically. Alternatively, an Apprentice, or perhaps a Beast of Burden may be assigned to do the turning. More than one Apprentice/Beast may be assigned if upgrades such as "Multiple Yokes" and "a Treadmill" are purchased.

### Farming

_[Halp]_

_[Discuss]_: Farm-unique upgrade path possibility: water level goes down more-slowly (or reservoir is larger)


### _[Idea]_ Alchemy Contract Lab

* This industry periodically offers "jobs".
* "Jobs" require ingredients, and maybe other shit like recipes or catalysts.  Ingredients can be locally organically sourced, or they can be imported in bunker-fuel-burning superfreighters, i.e. bought from a market.
* when jobs are successful, they pay you money (but not enough to buy all ingredients at market at bad prices)
  * you also get a chance (100?%) of getting a research recipe.  this might require more spending/investment, but unlocks some cool shit (upgrades?  new options?  whatever?)
* maybe doing a job gives you the recipe for that job
  * maybe the recipe you get isn't as efficient as it was when doing the job.
  * maybe there's something here about borrowed catalysts for the duration of the job, which you do not keep




### Marketing

Products may be bought(...?) and sold at market. Over time, the player gains access to more markets with greater price variety, and the relationship with individual markets may be improved. Markets each have a small number of resources that are particularly in demand, and buy/sell other resources at not-particularly-lucrative prices (described in brainstorming as "RPG equipment prices"). _[Halp]_ Markets behave differently based on their position in the game world (distance from the player's assets, distance from "hot spots?")

_[Idea]_ In the beginning, the player relies on Merchants to wander over and purchase their goods for transport and sale. Early on, the player may unlock one market

## Apprentice Training

_[Halp]_

## Alchemical Research

_[Halp]_

# Late Game

_[Idea]_ We discussed the idea of finally being able to produce large quantities of gold as being the key to driving a new _type_ of alchemy. After the second Philosopher's Stone is created, and the "everything into lead into gold" pipeline is running, the Late Game Phase begins.

_[Idea]_ What if the Late Game Phase is the player's efforts to use advanced alchemy to bring about Utopia or Dystopia? Utopia involves the development of a Panacea (universal cure to disease), an Elixir of Immortality, and other alchemical solutions to suffering and strife. Dystopia would be brought about by the development of alchemical weapons, mind control serums, and mutagens.

_[Idea]_ Maybe in this late phase, the game can actually be won and lost. Progress in this phase is rewarded by unlocks, which make the early and mid phases go more quickly, and also help the player get set up more favorably for the Late Game Phase.
