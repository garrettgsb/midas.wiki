**Note: This whole article is prospective and should not be regarded as design canon.**

# Overview

Markets have two purposes (that I can think of right now): 

The first is to allow players to sell the goods that they've produced. Players are incentivized to keep track of the fluctuating(...?) market value of different goods, which will guide what they choose to produce. 

The second is to allow players to procure goods that they may need for alchemical recipes (or other, unforeseen purposes). The player will not buy things exceedingly often, and will mostly be a producer.


# Types 

## Option A: "The Market" Entity

One idea is to have one big monolithic entity, which abstracts away all of the individual venues where goods are bought and sold, leaving just "The Market," in the broad economic sense. 

This paradigm does not obviously support the idea of different prices/goods at different markets, or any shipping/logistics mechanics. On the other hand, dealing with one "The Market" might make for a cleaner UI and more streamlined user experience than having many individual markets to keep track of.

## Option B: Many "Market" Entities

The other idea is to have many different Markets, which can be thought of as physical locations, where there are a bunch of merchants hanging out, probably yelling. When they buy/sell things, they decide which specific market their things will be bought/sold at.

## Options C: Many markets, one clearinghouse

Markets are multiple physical locations, and some rare interactions require interacting with these individual markets.  Run-of-the-mill activities, however, are performed by interacting with a unified interface.  Presumably this means buying and selling, and presuming the unified interface just gives you the best price.

This model might interact poorly with ideas listed below about bundling multiple goods into a single shipment.

# Interaction with Industries

## Option A: Industries send resources to market

In this model, the industry is responsible for choosing the market that it will sell to. All of the industry-market interaction happens on the industry pane.

## Option B: The player "goes to market" to sell resources

In this model, the Market pane is where the player handles selling. The player would choose a market, choose a resource, and handle the deal there.

I favor Option B, for a few reasons:

* Industries already have alot going on, UI-wise. What are markets going to do if _not_ handle transactions?
* Resources don't really "live" at the industry that produced them, right? They go into a pool. So when you sell them, it makes more sense for the transaction to be between the pool and the market-- The industry can stay out of it.

# Ideas

## Elastic Pricing

Jeremy is stoked about the idea of some item types having elastic pricing, some not. I will let him expand on the idea.

## Shipping

Unclear who is going to be responsible for shipping (industry or market or other), but I think more and more that there ought to be a shipping mechanic. Here is why:

* I still think markets should be responsible for most of the process of selling stuff
* I think it's interesting for the player to realize "Oh, I'm sending half-shipments. I should up my production," and then 15 minutes later think "Oh, I can no longer ship all that I'm producing. I should upgrade my wagon." That back-and-forth feels like it would create a sense of progress.
* Early shipping should be free, then cheap. Mid-to-late shipping should seem prohibitively expensive... Until it's not. At first, the player thinks "10,000 thalers just to send one land-galleon to market?! That's insane!" then 30 minutes later think "10,000 thalers? Is that all?"
* I feel like it's satisfying to do a bunch of mining, and then open up your "What do you want to ship?" screen, and see all the stuff that you've mined, then throw it in a wagon, and watch it go.
* I would like the player to be able to interact with a wainwright named Wayne.

## Stores/Stalls/Shopfronts

Maybe the way that markets work is that you pay to set up a stall/shop in some particular market, which you ship goods to. Those goods sell automatically, based on demand relative to your set price, kind of like the selling mechanic at the very beginning of Universal Paperclips.

Before the player has acquired a shop, perhaps the person doing the shipping needs to sit at market with their wheelbarrow (or whatever) selling stuff on the side of the road. That means that owning a shop frees the shipper to just drop things off and head back, instead of waiting around until goods are sold.

Other shops can be set up at other markets, which can be shipped to instead, and maybe the wagon(s) can be told to drop off certain goods at certain shops, where they will sell for the best price.

# Discussion

## August 7th, 2018

Stuff we agreed on:

* There are multiple markets (not that the player has access to them at the start of the game)
* Markets exist at a location (at least under the hood, if not in a way that is presented to the player)
* There are hot spots where demand is unusually high, and cool spots where demand is unusually low
  - Some of these hotspots are permanent, present from the time the game initializes
  - Others are temporary, caused by player interaction
* The player is able to search for markets in some way
* _Probably_ upgrades are on a per-market basis, as opposed to upgrading _the_ market
* We think shops are a good idea as fluff, and may be a good idea as a mechanic