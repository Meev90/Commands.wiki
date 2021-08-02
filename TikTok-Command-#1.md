
كوماند قلتش قصب السكر

/setblock ~ ~ ~ minecraft:sugar_cane
مكان  ~ ~ ~ حط احداثيات قصب السكر

وكماند بلوك ثاني وراه : 
/setblock ~ ~ ~ air destroy


كوماند تحريك البلوك الاول : 
/execute align y run summon minecraft:armor_stand ~ ~1.5187 ~ {Tags:["armorstand"],NoGravity:1b,Invulnerable:1b,Invisible:1b,Passengers:[{id:"minecraft:shulker",NoAI:1b,Silent:1b,NoGravity:1b,Invulnerable:1b,ActiveEffects:[{Id:14,Amplifier:1,Duration:1000000,ShowParticles:0b}],Tags:["shulker"],DeathLootTable:"empty"},{id:"falling_block",NoGravity:1,Time:-1000000,DropItem:0,BlockState:{Name:"minecraft:stone"},Tags:["fallingblock"]}]}

كوماند الريبيتنق لتحريك البلوك :
/summon minecraft:area_effect_cloud ~ ~ ~ {Tags:["moving"],Duration:21}

كوماند التحريك الثاني : 
/execute as @e[tag=armorstand] at @s if entity @e[tag=moving] run tp @s ~ ~0.05 ~

