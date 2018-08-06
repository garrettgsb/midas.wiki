**Note: This whole article is prospective and should not be regarded as design canon.**

# Overview

Markets have two purposes (that I can think of right now): 

The first is to allow players to sell the goods that they've produced. Players are incentivized to keep track of the fluctuating(...?) market value of different goods, which will guide what they choose to produce. 

The second is to allow players to procure goods that they may need for alchemical recipes (or other, unforeseen purposes).


# Types 

## Option A: "The Market" Entity

One idea is to have one big monolithic entity, which abstracts away all of the individual venues where goods are bought and sold, leaving just "The Market," in the broad economic sense. 

This paradigm does not obviously support the idea of different prices/goods at different markets, or any shipping/logistics mechanics. On the other hand, dealing with one "The Market" might make for a cleaner UI and more streamlined user experience than having many individual markets to keep track of.

## Option B: Many "Market" Entities

The other idea is to have many different Markets, which can be thought of as physical locations, where there are a bunch of merchants hanging out, probably yelling. When they buy/sell things, they decide which specific market their things will be bought/sold at.

# Interaction with Industries

## Option A: Industries send resources to market

In this model, the industry is responsible for choosing the market that it will sell to. All of the industry-market interaction happens on the industry pane.

## Option B: The player "goes to market" to sell resources

In this model, the Market pane is where the player handles selling. The player would choose a market, choose a resource, and handle the deal there.

I favor Option B, for a few reasons:

* Industries already have alot going on, UI-wise. What are markets going to do if _not_ handle transactions?
* Resources don't really "live" at the industry that produced them, right? They go into a pool. So when you sell them, it makes more sense for the transaction to be between the pool and the market-- The industry can stay out of it.