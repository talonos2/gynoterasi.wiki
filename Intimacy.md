The kill satiety need is the game mechanic that controls the [https://rimworldwiki.com/wiki/Need need] of [https://rimworldwiki.com/wiki/Characters Characters] with the [[Dyadic Hormonal Regulation]] gene to seek out an initiate intimate contact with other characters. 

## Levels of Intimacy

A characters' intimacy level is grouped into five thresholds: Critical Imbalance, Severe Imbalance, Mild Imbalance, Balanced, and Dyadic Peace. Each threshold exhibits different effects on a character. None are yet implemented.

Intimacy has a floor of 0% and a cap of 100%.

The intimacy levels are as follows:

<table>
<tr>
<td>Label</td>
<td>Intimacy</td>
</tr>
<tr>
<td>Dyadic Peace</td>
<td>>= 95%</td>
</tr>
<tr>
<td>Balanced</td>
<td>>= 40% and < 95%</td>
</tr>
<tr>
<td>Mild Imbalance</td>
<td>>= 22.5% and < 40%</td>
</tr>
<tr>
<td>Severe Imbalance</td>
<td>>= 5% and < 22.5%</td>
</tr>
<tr>
<td>Critical Imbalance</td>
<td> < 5%</td>
</tr>
</table>

## Intimacy Changes
### Negative
Every 150 ticks, the intimacy need of a character will decrease by 0.01667%. This results in a loss of 6.667% per day, meaning a fully filled intimacy bar would decrease to zero over the course of 15 days. This slow decrease over time is the only way to lose intimacy.

This decay is ignored for pawns that are *currently* engaging in lovin'.
### Positive
The intimacy need of a pawn will increase under many different conditions. With few exceptions, gaining intimacy is done by *reducing* the *missing* intimacy. For instance, if a certain activity reduces the missing intimacy of a character by 10%, then it will change a 0% intimacy into a 10% intimacy (100% of the intimacy is missing, and this is reduced to 90% missing, meaning the intimacy rises to 10%) but it would only change a 90% intimacy to a 91% intimacy. (Only 10% of the intimacy is missing, which is reduced by 10% to 9%.)
#### Lovin'
The Most effective way for a character to replenish intimacy is by engaging in lovin'. After each fully completed session of lovin', the character's missing intimacy is reduced by 11%. In addition, the character gains a flat 1.6% increase to their intimacy; the only way in the mod to get such a flat bonus. Both effects are affected by the Possessive Philia modifier and the Relationship Modifier of the character towards their partner. 
#### Observing Lovin'
Characters near (within a 6 cell radius of) other characters that are engaging in lovin' will get a small boost to intimacy. Every 150 ticks, those conditions are checked. If true, the missing intimacy of the character will be reduced by 0.6%. This is affected by the Possessive Philia and Relationship Modifier of the character towards whichever pawn in the listed area would give the best combined modifier, and further modified by the vulnerability modifier of the *observing* character.
#### Breastfeeding
While breastfeeding does not provide the same raw thrill that lovin' does, it has been shown to increase oxytocin levels, resulting in similar calm, happy feelings afterwards, making it useful for the hormonal regulation of characters with the Intimacy need. While breastfeeding, every 150 ticks, the missing intimacy of the character will be reduced by 0.7%.
### Possessive Philia Modifier
Some types of Intimacy recovery (namely Lovin' and Observing Lovin' are affected by the [[Possessive Androphilia]] and [[Possessive Gynophilia]] genes.

## Todo:
- Mod compatibility for Mass Lovin' should check the Relationship and Possessive Philia modifiers of all partners involved. Right now I don't know how it determines which pawn counts as `pawn.CurJob.targetA.Pawn`.