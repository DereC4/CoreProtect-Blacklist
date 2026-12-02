# CoreProtect-Blacklist-Settings
Entities take up the most database space in CoreProtect, around 5 times more than blocks. This is an optimal CoreProtect plugin blacklist.txt that can be easily copied for servers, that is easily configurable, allowing the removal of mobs cluttering your database from farms while keeping named mobs tracked.

Copy this into your `blacklist.txt`

<!-- START_BLACKLIST_DEREXXD -->
```
#dispenser
#hopper
#guardian
#cramming
DerexXD
#bonemeal
#gravity
minecraft:water@#portal
minecraft:sand@#portal
UT_Austin

; --- FALL DAMAGE (Drop Farms) ---
minecraft:glow_squid@#fall
minecraft:slime@#fall
minecraft:spider@#fall
minecraft:zombie@#fall
minecraft:skeleton@#fall
minecraft:creeper@#fall
minecraft:enderman@#fall
minecraft:witch@#fall
minecraft:zombie_villager@#fall
minecraft:drowned@#fall
minecraft:husk@#fall
minecraft:stray@#fall
minecraft:pillager@#fall
minecraft:cave_spider@#fall
minecraft:sulfur_cube@#fall
minecraft:axolotl@#fall

; --- LAVA KILLS ---
minecraft:axolotl@#lava
minecraft:bat@#lava
minecraft:cave_spider@#lava
minecraft:chicken@#lava
minecraft:cod@#lava
minecraft:creeper@#lava
minecraft:drowned@#lava
minecraft:enderman@#lava
minecraft:evoker@#lava
minecraft:glow_squid@#lava
minecraft:husk@#lava
minecraft:iron_golem@#lava
minecraft:magma_cube@#lava
minecraft:phantom@#lava
minecraft:pillager@#lava
minecraft:pufferfish@#lava
minecraft:ravager@#lava
minecraft:salmon@#lava
minecraft:silverfish@#lava
minecraft:skeleton@#lava
minecraft:slime@#lava
minecraft:spider@#lava
minecraft:stray@#lava
minecraft:sulfur_cube@#lava
minecraft:tropical_fish@#lava
minecraft:vindicator@#lava
minecraft:witch@#lava
minecraft:zombie@#lava
minecraft:zombie_villager@#lava

; --- FIRE KILLS ---
minecraft:axolotl@#fire
minecraft:bat@#fire
minecraft:cave_spider@#fire
minecraft:chicken@#fire
minecraft:cod@#fire
minecraft:creeper@#fire
minecraft:drowned@#fire
minecraft:enderman@#fire
minecraft:evoker@#fire
minecraft:glow_squid@#fire
minecraft:husk@#fire
minecraft:iron_golem@#fire
minecraft:magma_cube@#fire
minecraft:phantom@#fire
minecraft:pillager@#fire
minecraft:pufferfish@#fire
minecraft:ravager@#fire
minecraft:salmon@#fire
minecraft:silverfish@#fire
minecraft:skeleton@#fire
minecraft:slime@#fire
minecraft:spider@#fire
minecraft:stray@#fire
minecraft:sulfur_cube@#fire
minecraft:tropical_fish@#fire
minecraft:vindicator@#fire
minecraft:witch@#fire
minecraft:zombie@#fire
minecraft:zombie_villager@#fire

; --- CAMPFIRE KILLS ---
minecraft:guardian@#campfire
minecraft:cod@#campfire
minecraft:salmon@#campfire
minecraft:zombie@#campfire
minecraft:skeleton@#campfire
minecraft:creeper@#campfire
minecraft:spider@#campfire
minecraft:pillager@#campfire
minecraft:witch@#campfire
minecraft:silverfish@#campfire
minecraft:cave_spider@#campfire
minecraft:slime@#campfire
minecraft:magma_cube@#campfire
minecraft:zombified_piglin@#campfire
minecraft:enderman@#campfire
minecraft:blaze@#campfire
minecraft:wither_skeleton@#campfire
minecraft:wandering_trader@#campfire
minecraft:snow_golem@#campfire
minecraft:bat@#campfire
minecraft:hoglin@#campfire
minecraft:zoglin@#campfire

; --- OTHER FARM TYPES ---
minecraft:guardian@#suffocation
minecraft:shulker@#shulker_bullet
minecraft:glow_squid@#glow_squid
minecraft:zombie@#zombie

; --- WITHER EFFECTS (Wither Rose/Wither Farms) ---
minecraft:zombie@#wither_effect
minecraft:skeleton@#wither_effect
minecraft:creeper@#wither_effect
minecraft:spider@#wither_effect
minecraft:enderman@#wither_effect
minecraft:husk@#wither_effect
minecraft:stray@#wither_effect
minecraft:shulker@#wither_effect

; Suffocation
minecraft:iron_golem@#suffocation
minecraft:zombie@#suffocation
minecraft:skeleton@#suffocation
minecraft:creeper@#suffocation
minecraft:spider@#suffocation
minecraft:enderman@#suffocation
minecraft:witch@#suffocation
minecraft:drowned@#suffocation
minecraft:salmon@#suffocation
minecraft:cod@#suffocation
minecraft:pufferfish@#suffocation
minecraft:tropical_fish@#suffocation
minecraft:pillager@#suffocation
minecraft:evoker@#suffocation
minecraft:vindicator@#suffocation
minecraft:ravager@#suffocation

; --- DROWNING KILLS ---
minecraft:zombie@#drowning
minecraft:skeleton@#drowning
minecraft:creeper@#drowning
minecraft:spider@#drowning
minecraft:enderman@#drowning
minecraft:witch@#drowning
minecraft:husk@#drowning
minecraft:stray@#drowning
minecraft:cave_spider@#drowning
minecraft:pillager@#drowning
minecraft:evoker@#drowning
minecraft:vindicator@#drowning
minecraft:ravager@#drowning
minecraft:iron_golem@#drowning
minecraft:glow_squid@#drowning
minecraft:slime@#drowning
minecraft:squid@#drowning
minecraft:squid@#dryout
minecraft:glow_squid@#dryout
minecraft:bat@#drowning
minecraft:sulfur_cube@#drowning
minecraft:nautilus@#dryout
minecraft:tropical_fish@#dryout
minecraft:cod@#dryout

; --- CONTACT KILLS (Cactus/Dripstone) ---
minecraft:guardian@#contact
minecraft:cod@#contact
minecraft:salmon@#contact
minecraft:zombie@#contact
minecraft:skeleton@#contact
minecraft:creeper@#contact
minecraft:spider@#contact
minecraft:pillager@#contact
minecraft:witch@#contact
minecraft:silverfish@#contact
minecraft:cave_spider@#contact
minecraft:slime@#contact
minecraft:magma_cube@#contact
minecraft:zombified_piglin@#contact
minecraft:enderman@#contact
minecraft:blaze@#contact
minecraft:wither_skeleton@#contact
minecraft:wandering_trader@#contact
minecraft:snow_golem@#contact
minecraft:glow_squid@#contact
minecraft:drowned@#contact
minecraft:sulfur_cube@#contact
minecraft:squid@#contact
minecraft:nautilus@#contact
minecraft:axolotl@#contact

; --- VOID DAMAGE (End/Perimeter Farms) ---
minecraft:enderman@#void
minecraft:zombie@#void
minecraft:skeleton@#void
minecraft:creeper@#void
minecraft:spider@#void
minecraft:witch@#void
minecraft:zombie_villager@#void
minecraft:drowned@#void
minecraft:husk@#void
minecraft:stray@#void
minecraft:pillager@#void
minecraft:cave_spider@#void
minecraft:glow_squid@#void
minecraft:slime@#void
minecraft:magma_cube@#void
minecraft:silverfish@#void
minecraft:evoker@#void
minecraft:vindicator@#void
minecraft:ravager@#void

; --- REDSTONE ORE & DRIPLEAF SPAM ---
minecraft:deepslate_redstone_ore@#zombie
minecraft:redstone_ore@#zombie
minecraft:big_dripleaf@#zombie
minecraft:big_dripleaf_stem@#zombie
minecraft:big_dripleaf@#enderman
minecraft:big_dripleaf_stem@#enderman

; --- FREEZE DAMAGE (Powder Snow / Snow Farms) ---
minecraft:zombie@#freeze
minecraft:skeleton@#freeze
minecraft:creeper@#freeze
minecraft:spider@#freeze
minecraft:cave_spider@#freeze
minecraft:enderman@#freeze
minecraft:witch@#freeze
minecraft:zombie_villager@#freeze
minecraft:drowned@#freeze
minecraft:husk@#freeze
minecraft:stray@#freeze
minecraft:pillager@#freeze
minecraft:evoker@#freeze
minecraft:vindicator@#freeze
minecraft:ravager@#freeze
minecraft:phantom@#freeze
minecraft:slime@#freeze
minecraft:magma_cube@#freeze
minecraft:silverfish@#freeze

; --- MOB ON MOB VIOLENCE ---
minecraft:endermite@#enderman
minecraft:iron_golem@#skeleton
minecraft:zombie@#iron_golem
minecraft:drowned@#iron_golem
minecraft:enderman@#iron_golem
minecraft:trader_llama@#drowned
minecraft:wandering_trader@#drowned
minecraft:drowned@#llama_spit
minecraft:trader_llama@#zombie
minecraft:zombie@#llama_spit
minecraft:trader_llama@#llama_spit
minecraft:husk@#iron_golem
minecraft:parched@#iron_golem
minecraft:skeleton@#iron_golem
minecraft:pillager@#iron_golem
minecraft:drowned@#iron_golem
minecraft:spider@#iron_golem
minecraft:zombie_villager@#iron_golem
minecraft:slime@#iron_golem
minecraft:zombified_piglin@#iron_golem
minecraft:guardian@#iron_golem
minecraft:witch@#iron_golem
minecraft:endermite@#iron_golem
minecraft:vindicator@#iron_golem
minecraft:evoker@#iron_golem
minecraft:phantom@#pillager
minecraft:pillager@#pillager
minecraft:trader_llama@#pillager
minecraft:iron_golem@#zombie
minecraft:iron_golem@#enderman
minecraft:iron_golem@#drowned
minecraft:iron_golem@#bogged
minecraft:iron_golem@#breeze
minecraft:iron_golem@#cave_spider
minecraft:iron_golem@#creaking
minecraft:iron_golem@#creeper
minecraft:iron_golem@#elder_guardian
minecraft:iron_golem@#evoker
minecraft:iron_golem@#ghast
minecraft:iron_golem@#guardian
minecraft:iron_golem@#hoglin
minecraft:iron_golem@#husk
minecraft:iron_golem@#magma_cube
minecraft:iron_golem@#parched
minecraft:iron_golem@#phantom
minecraft:iron_golem@#piglin
minecraft:iron_golem@#piglin_brute
minecraft:iron_golem@#pillager
minecraft:iron_golem@#polar_bear
minecraft:iron_golem@#ravager
minecraft:iron_golem@#shulker
minecraft:iron_golem@#silverfish
minecraft:iron_golem@#slime
minecraft:iron_golem@#spider
minecraft:iron_golem@#stray
minecraft:iron_golem@#vex
minecraft:iron_golem@#vindicator
minecraft:iron_golem@#warden
minecraft:iron_golem@#witch
minecraft:iron_golem@#wither
minecraft:iron_golem@#wither_skeleton
minecraft:iron_golem@#wolf
minecraft:iron_golem@#zoglin
minecraft:iron_golem@#zombie_villager
minecraft:iron_golem@#zombified_piglin

; --- AXOLOTL HUNTING KILLS ---
minecraft:glow_squid@#axolotl
minecraft:tropical_fish@#axolotl
minecraft:axolotl@#axolotl
minecraft:axolotl@#drowned

; --- PORTAL FALLING BLOCK FARM SPAM ---
minecraft:gravel@#portal
minecraft:white_concrete@#portal
minecraft:orange_concrete@#portal
minecraft:magenta_concrete@#portal
minecraft:light_blue_concrete@#portal
minecraft:yellow_concrete@#portal
minecraft:lime_concrete@#portal
minecraft:pink_concrete@#portal
minecraft:gray_concrete@#portal
minecraft:light_gray_concrete@#portal
minecraft:cyan_concrete@#portal
minecraft:purple_concrete@#portal
minecraft:blue_concrete@#portal
minecraft:brown_concrete@#portal
minecraft:green_concrete@#portal
minecraft:red_concrete@#portal
minecraft:black_concrete@#portal
minecraft:white_concrete_powder@#portal
minecraft:orange_concrete_powder@#portal
minecraft:magenta_concrete_powder@#portal
minecraft:light_blue_concrete_powder@#portal
minecraft:yellow_concrete_powder@#portal
minecraft:lime_concrete_powder@#portal
minecraft:pink_concrete_powder@#portal
minecraft:gray_concrete_powder@#portal
minecraft:light_gray_concrete_powder@#portal
minecraft:cyan_concrete_powder@#portal
minecraft:purple_concrete_powder@#portal
minecraft:blue_concrete_powder@#portal
minecraft:brown_concrete_powder@#portal
minecraft:green_concrete_powder@#portal
minecraft:red_concrete_powder@#portal
minecraft:black_concrete_powder@#portal
```
<!-- END_BLACKLIST_DEREXXD -->
