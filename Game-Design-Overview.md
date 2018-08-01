# 0.2.0

```diff
+ green text
- red text
```

Currently thinking of the game as broken into phases.  Current plan:

* You have one industry and one market.  Make some money.
* Build up to 3 industries and 3 (?) markets, make lots more money.
* Build a alchemy contract lab.
  - this is an industry which periodically offers a "job"
  - "jobs" require ingredients, which you can buy at market, or farm/mill/mine, or whatever
  - when jobs are successful, they pay money (but not enough to buy all ingredients at market at bad prices), and have a chance of giving a research recipe, which if paid for (with ?? resources?) give you upgrades and shit
    - maybe doing a job permanently gives you the recipe.  or maybe it has a chance.
      - though maybe the clients are lending you essential equipment; possibly just catalysts that improve conversion efficiency

## Basic Industries

Basic Industries (maybe all industries) seem to be re-targetable; their target is selectable somehow.  Maybe there's some delay or penalty for doing so, but the current theory is that that shouldn't be too heavy.  Each Basic Industry has a list of resources it could possible select, but not all are available at all times.

All three Basic Industries should be balanced so that, under the conditions of early game, they are _roughly_ equivalent in value.  That is, players in the first phase of the game should gain no _large_ advantage or disadvantage from the choices they make in this phase; it should be largely a flavour choice.  This is because they're temporarily trapped into living with the choice they've made.

### Mines

Mines produce a type of metal.  Clicking on the _"Mine"_ button it does some mining, yielding a certain amount of the target resource, and consuming some of that mine's reservoir.  If the reservoir is _depleted_, the mine's performance is severely diminished (to discuss: lower yield per success?  lower success rate?).  A mine may _"Prospect"_, which adds to the reservoir.

to discuss: how do we determine what the mine is going to produce?  when you mine, what do you get?

Mill-unique upgrade path possibility: prospecting is more effective.

### Mills

Mills represent processing materials from a raw form into some refined form.  We represent this mechanically by clicking a sequence of buttons in order, thereby simulating the milling/refining process.  "Higher-grade" tasks/resources require clicking more buttons in order, but have higher yield per completed sequence.

The initial fluff concept for a mill is that people are bringing large batches of raw goods to be milled, and the profit is a share of the output, and thus for this level of output, no inputs are needed.  On the other hand, late game, we think that maybe there's some option to switch to providing the inputs, resulting in much larger yields (but consuming the inputted resource).  Maybe this is not available for all processes.


Mill-unique upgrade path possibility: mill button hitboxes are larger (especially the currently-wanted button gets larger).

### Farms

Farm-unique upgrade path possibility: how slowly the watering rate goes down (i.e. how long between needing to attend to it)


## Fluff revelation!

Aha!  The central conceit just changed.  At game-start you have 100 lead and one philosopher's stone (which you found in a fluke event).  You can press the Transmute button, and get 1 gold, which is terrific, but oh noes, your PStone broke!  That should be a 1 in 1 million chance!  Goddamnit.  But bless my stars, the transmutation worked!  If you can just get enough money together to build a lab and figure out how to make another philosopher's stone, the world will be your oyster.