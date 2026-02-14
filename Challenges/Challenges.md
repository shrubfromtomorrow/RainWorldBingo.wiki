There are currently 57 unique challenges in Bingo. Below is each challenge, a brief description of it, and the completion/progression criteria.

# Achievement (Obtaining passages)
This goal requires obtaining passages; it completes when the selected passage is obtained.
# AllRegionsExcept (Entering regions without visiting one)
This goal requires entering to X unique regions without entering a specific one. This goal progresses when a new region is entered (via a new `WorldLoader` being constructed) that is not the excluded region and fails permanently if the excluded region is entered before the goal is completed.
# BombToll (Throwing grenades at scavenger tolls)
This goal requires hitting scavenger tolls with grenades. This goal progresses when a scavenger bomb explodes within 500 pixels of a toll center. If the option to pass tolls is enabled, the scavenger toll `PlayerTracker` must detect the player as having made it to the other side.
# Broadcast (Collecting broadcasts)
This goal requires collecting a specific region-specific Spearmaster broadcast. This goal progresses when you collect the specific broadcast chosen.
# CollectPearl (Collecting pearls)
This goal requires collecting colored pearls. This goal progresses when the player picks up an item and that item is a colored pearl (defined by `DataPearl.PearlIsNotMisc()`).
# Craft (Crafting items)
This goal requires crafting specific items as Gourmand. This goal progresses whenever the player crafts and item and the result matches that required by the goal.
# CreatureGate (Transporting the same creature through gates)
This goal requires transporting the same creature through unique gates. This goal progresses whenever the player enters a new region (via a new `WorldLoader` being constructed) and the correct creature type with a matching (for progress past 1) or new (for first progress) ID is found in the player's room.
# Damage (Hitting creatures with items)
This goal requires damaging creatures with items. This goal progresses whenever the selected weapon hits the creature required for the goal.
# Depths (Dropping a creature in the depth pit)
This goal requires dropping creatures in the depths pit. This goal progresses when the specified creature is found below `2266y` in room `SB_D06`.
# DodgeLeviathan (Dodge a Leviathan's bite)
This goal requires dodging a Leviathan's bite. This goal progresses when the Leviathan's `jawCharge` is greater than 0 and the player is found within ~15.5 tiles of the Leviathan's bite chunk.
# DodgeNoot (Dodging Noodlefly attacks)
This goal requires dodging a NoodleFly's attack. This goal progresses when a Noodle Fly impales a surface that is not a player while their `focusCreature` is a player.
# DontKill (Avoiding killing creatures)
This goal requires avoiding killing a creature. This goal permanently fails when the player kills the specified forbidden creature.
# DontUse (Avoiding items)
This goal requires avoiding using certain items. This goal permanently fails when the player eats the forbidden item if it is food, puts the forbidden item in their stomach, holds the forbidden item for 5 seconds, or throws the forbidden item if it is a weapon.
# Eat (Eating specific food)
This goal requires eating a specific food. This goal progresses when the player eats a food item and it matches the specified type.
# Echo (Visiting echoes)
This goal requires meeting Echoes. This goal progresses when the specified/any Echo begins its conversation. 
# EnterRegion (Entering a region)
This goal requires entering a specific region. This goal progresses when the player enters a new region (via a new `WorldLoader` being constructed) and the region name matches the specified region.
# EnterRegionFrom (Entering a region from another region)
This goal requires that the first time entering a specific region be from another specific region. This goal progresses when the player enters a new region (via a new `WorldLoader` being constructed) and both the entering and leaving region match the specification. This goal permanently fails when the player enters the specified region to enter from a region that is not the specified region to be leaving.
# GourmandCrush (Crushing Creatures)
This goal requires damaging creatures by falling on them as Gourmand. This goal progresses when the player slams a creature and the damage dealt is over 0.25f (this excludes sliding and rolling).
# GreenNeuron (Delivering the green neuron)
This goal requires delivering Hunter's green neuron to an iterator. The green neuron spawns in the shelter with the player at the beginning of the game. The goal progresses when Five Pebbles holds the green neuron and Five Pebbles is the specified iterator to deliver to, or when Moon is begins their reactivation and Moon is the specified iterator to deliver to.
# HatchNoodle (Hatching Noodlefly eggs)
This goal requires hatching Noodle Fly eggs. This goal progresses when the shelter door begins to close and the shelter contains a Noodle Fly egg.
# HellChallenge (Avoiding death before completing challenges)
This goal requires completing challenges in a row without dying. This goal is filtered out of generation by default as it is often too punishing and is occasionally buggy. This goal progresses when an individual player completes a challenge and fails permanently when the player dies before reaching the required amount.
# ItemHoard (Putting items in shelters)
This goal requires putting items in (a) shelter(s). This goal progresses when the specified item is found inside a shelter.
# Iterator (Visiting iterators)
This goal requires visiting iterators. This goal completes when Five Pebbles sees the player if Five Pebbles is the specified iterator to visit, or when Moon begins a conversation with the player if Moon is the specified iterator to visit. If Pebbles is in RM or CL, the goal progresses when he notices the player. If Moon is DM moon, the goal progresses when they see the player (identical to Five Pebbles base behavior).
# KarmaFlower (Consuming karma flowers)
This goal requires eating consuming Karma Flowers. This goal progresses when the player eats, or throws a Spearmaster needle through, a Karma Flower.
# Kill (Killing creatures)
This goal requires killing creatures. This goal progresses when the player kills a creature and that creature is the specified creature.
# Lick (Getting licked by lizards)
This goal requires getting licked by lizards. This goal progresses when any lizard tongue attaches to a chunk and that chunk's owner is the player.
# MaulTypes (Mauling different types of creatures)
This goal requires mauling different types of creatures. This goal progresses when the player mauls a creature and that creature has not already been mauled as a part of the goal progress.
# MaulX (Mauling creatures a certain amount of times)
This goal requires mauling creatures. This goal progresses when the player mauls any creature.
# MoonCloak (Collecting or delivering Moon's cloak)
This goal requires collecting or delivering Moon's cloak. The goal completes when the player touches Moon's cloak (found in MS_FARSIDE) if the goal is to collect the cloak. The goal completes then Moon grabs the cloak if the goal is to deliver the cloak.
# NeuronDelivery (Delivering neurons)
This goal requires delivering neurons to Moon. This goal progresses when the number of neurons given to Moon (tracked by the save data) increases.
# NoNeedleTrading (Do not gift Needles to Scavengers)
This goal requires avoiding giving Scavengers any of Spearmaster's needles. This goal permanently fails when a Scavenger recognizes the player dropping a needle as a gift.
# NoRegion (Avoiding a region)
This goal requires avoiding entering a region. This goal permanently fails when the player enters a new region (via a new `WorldLoader` being constructed) and that region matches the specified region.
# PearlDelivery (Delivering colored pearls)
This goal requires delivering colored pearls to an iterator. This goal progresses the specified pearl is found in the chamber room of the specified iterator.
# PearlHoard (Putting pearls in shelters)
This goal requires putting pearls in (a) shelter(s). This goal progresses when the specified pearl is found inside a shelter.
# Pin (Pinning creatures)
This goal requires pinning creatures to surfaces. This goal progresses when a spear is stuck in both the specified creature and a wall. It is not possible to pin the same creature multiple times.
# Popcorn (Opening popcorn plants)
This goal requires opening popcorn plants. This goal progresses when a popcorn plant is hit by a spear, or live needle in the case of Spearmaster.
# RivCell (Feeding the Rarefaction Cell to a Leviathan)
This goal requires exploding the Rarefaction Cell. This goal completes when the Rarefaction Cell explodes (progress is saved instantly so a death is unpunished.) The cell is deactivated for all players once the goal is completed.
# SaintDelivery (Deliver the music pearl to Five Pebbles)
This goal requires delivering Five Pebble's music pearl to them. The pearl spawns in the shelter with the player at the beginning of the game. This goal completes when Five Pebbles first is `FocusedOnHalcyon`.
# SaintPopcorn (Eating popcorn plant seeds)
This goal requires eating popcorn plant seeds. This goal progresses when the eaten object is a popcorn seed
# Score (Scoring points)
This goal requires scoring points by killing creatures. This goal progresses when a creature dies by the player and progresses by the amount of points the creature killed is worth.
# Steal (Stealing items)
This goal requires stealing items from Scavengers or Scavenger tolls. This goal progresses when a Scavenger, or Outpost player tracker, recognizes that the player has stolen the specified item.
# Tame (Befriending creatures)
This goal requires befriending creatures. This goal progresses when the `FriendTracker` for a creature increases its temporary or permanent like of the player by 0.5f. This equates to taming a lizard or doing some wizardry with a Squidcada (I won't pretend to understand this).
# Trade (Trading items to merchants)
This goal requires trading items to Scavenger merchants. This goal progresses when a Scavenger merchant grabs an item it recognizes as a trade from the player and progresses the goal by the amount the item is worth to the Scavenger.
# TradeTraded (Trading same items between merchants)
This goal requires trading items between different merchants. When the player trades with a merchant, the items the merchant drops are "blessed" with a sprite indicating they are from a merchant. This goal progresses when one of those "blessed" items is traded to a different merchant.
# Transport (Transporting creatures)
This goal requires transporting creatures from a specific region to another specific region. This goal tracks when the player grabs or stomachs a creature in a specified starting region and completes when the player enters new region (via a new `WorldLoader` being constructed) that is the specified end region while still stomaching or holding the original creature
# Unlock (Collecting arena unlocks)
This goal requires collecting arena unlocks. This goal allows the specified unlock token to spawn on the map and completes when the player collects the specified unlock token.
# Vista (Collecting vistas)
This goal requires collecting vistas. These vistas (3 per region) are the same used as those used in Expedition, and are community made for The Watcher (found on the Watcher interactive map). The goal completes when the player collects the vista.
# WatcherAllRegionsExcept (Entering regions without visiting one)
This goal requires entering to X unique regions without entering a specific one. This goal progresses when a new region is entered (via a portal changing its state to `SpawnItems`) that is not the excluded region and fails permanently if the excluded region is entered before the goal is completed.
# WatcherCollectRippleSpawn (Collecting ripplespawn eggs)
This goal requires collecting Ripple Spawn eggs. This goal progresses when the player collects a Ripple Spawn egg.
# WatcherCreaturePortal (Transporting the same creature through portals)
This goal requires transporting the same creature through unique gates. This goal progresses whenever the player enters a new region (via a portal changing its state to `SpawnItems`) and the correct creature type with a matching (for progress past 1) or new (for first progress) ID is found in the player's room.
# WatcherEnterRegion (Entering a region)
This goal requires entering a specific region. This goal progresses when the player enters a new region (via a portal changing its state to `SpawnItems`) and the region name matches the specified region.
# WatcherHatchMothGrub (Hatching Moth Grubs)
This goal requires hatching Moth Grubs. This goal progresses when the shelter door begins to close and the shelter contains a Moth Grub.
# WatcherMeetPrince (Visiting The Prince)
This goal requires visiting the Prince. The goal completes when the Prince initiates a conversation.
# WatcherNoRegion (Avoiding a region)
This goal requires avoiding entering a region. This goal permanently fails when the player enters a new region (via a portal changing its state to `SpawnItems`) and that region matches the specified region.
# WatcherOpenMelons (Opening pomegranates)
This goal requires opening Pomegranates. This goal progresses when a Pomegranate smashes.
# WatcherSpinningTop (Visiting Spinning Top)
This goal requires meeting Spinning Top. This goal progresses when Spinning Top starts a conversation.
# WatcherWeaver (Visiting The Weaver)
This goal requires meeting the Weaver. In the specified region, one of the dynamic warp targets holds a sealed portal (can be found on the Watcher interactive map). Once this portal is sealed, the Weaver will spawn at its closest location to the portal. The goal progresses when the Weaver begins its monologue.