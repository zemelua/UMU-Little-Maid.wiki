# Data
Lists of some blocks, items, etc. can be customize by similar format to tags in vanilla data packs.  
Just place the files at `data/umu_little_maid/tag` and use it as a normal data pack.  
Objects from other mods can also be defined (but we cannot guarantee that they will work correctly)

いくつかのブロックやアイテムのリストを、バニラのデータパックと同様の形式でカスタマイズできます。  
`data/umu_little_maid/tag`下にファイルを配置して、通常のデータパックとして使用するだけです。  
もちろん他のmodの要素も定義できます！（正しく動作するかはわかりません）

## Blocks
### Harvest Crops
**Flie: [maid_harvests.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/blocks/maid_harvests.json)**

Farmer harvests the blocks defined in the file. If the block is coded as a crop block, it will not be harvested unless it has grown to maximum.  
`Farmer`はこのファイルで定義されたブロックを収穫します。内部で作物ブロックとしてコーディングされているブロックの場合、最大まで成長してから収穫します。
### Scarecrow Heads
**File: [scarecrow_head.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/blocks/scarecrow_head.json)**

Define valid blocks as the top of a scarecrow.  
カカシの一番上として有効なブロックを定義します。
## Items
### Job Tools
**Files:**
> **[maid_fencer_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_fencer_tools.json)**  
> **[maid_cracker_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_cracker_tools.json)**  
> **[maid_archer_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_archer_tools.json)**  
> **[maid_guard_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_guard_tools.json)**  
> **[maid_healer_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_healer_tools.json)**  
> **[maid_farmer_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_farmer_tools.json)**  
> **[maid_poseidon_tools.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_poseidon_tools.json)**

Maids will be on the job according to the items defined in the files. If the same item is set for different jobs, one of the jobs may take precedence over the other. Also, just because an item is defined in the file does not mean that the item you have can be used correctly. For example, Fencer may be able to use a cudgel correctly, but Archer will only be able to stand around with a AK-47.  
メイドさんはこのファイルで定義されたアイテムによって職業を決定します。同一のアイテムを異なる職業道具として設定した場合、どちらかの職業が優先される可能性があります。また、職業道具として定義されているからといって、持っているアイテムを正しく使用できるとは限りません。例えば、`Fencer`は棍棒を振り回すことができるかもしれませんが、`Archer`はAK-47の使い方がわからずに立ち尽くしてしまうでしょう...><

* [maid_contract_foods.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_contract_foods.json)
* [maid_engage_batons.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_engage_batons.json)
* [maid_heal_foods.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_heal_foods.json)
* [maid_reinforce_foods.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_reinforce_foods.json)
* [maid_dripleafs.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_dripleafs.json)
* [maid_change_costumes.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_change_costumes.json)
* [maid_crops.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_crops.json)
* [maid_products.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/items/maid_products.json)

## Entity Types
* [maid_bravery_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_bravery_hostiles.json)
* [maid_diligent_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_diligent_hostiles.json)
* [maid_audacious_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_audacious_hostiles.json)
* [maid_gentle_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_gentle_hostiles.json)
* [maid_shy_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_shy_hostiles.json)
* [maid_lazy_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_lazy_hostiles.json)
* [maid_tsundere_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_tsundere_hostiles.json)
* [maid_general_hostiles.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/entity_types/maid_general_hostiles.json)

## Point Of Interest Types
* [maid_fencer_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_fencer_site.json)
* [maid_cracker_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_cracker_site.json)
* [maid_archer_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_archer_site.json)
* [maid_guard_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_guard_site.json)
* [maid_farmer_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_farmer_site.json)
* [maid_healer_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_healer_site.json)
* [maid_poseidon_site.json](https://github.com/Zemelua/UMU-Little-Maid/blob/1.19.1/src/main/resources/data/umu_little_maid/tags/point_of_interest_type/maid_poseidon_site.json)