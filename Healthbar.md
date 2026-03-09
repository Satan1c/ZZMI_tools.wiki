Remade version of [Healthbar](https://gamebanana.com/mods/547423) library, extended with new characters and tracking of all 3 characters hp

Usage is simple as add `run = CommandList\Healthbar\RequestUpdate` in character Blend

```ini
[TextureOverride Anby Hair Blend]
hash = 313933a0
handling = skip
local $draw_type = DRAW_TYPE
if $draw_type == 2 || $draw_type == 4
	vb1 = Resource.Anby.Hair.Texcoord
	vb2 = Resource.Anby.Hair.Blend
	run = CommandList\Healthbar\RequestUpdate
elif $draw_type == 1
	vb0 = Resource.Anby.Hair.Position
	vb2 = Resource.Anby.Hair.Blend
	Draw = 321, 0
endif
```

And use variable related to it. Character variable represents hp % value in range 0-1

```ini
[TextureOverride Anby HairA]
hash = 5c0240db
match_first_index = 0
match_index_count = 12897
handling = skip
ib = Resource.HairA

if $\Healthbar\Anby > 0.75
	DrawIndexed = 1337, 0, 0
elif $\Healthbar\Anby > 0.25
	DrawIndexed = 321, 1337, 0
else
	DrawIndexed = 123, 1658, 0
endif
```

<details>
<summary>Variables/Support list</summary>

- $Alice
- $Anby
- $Anby0
  - $Soldier0Anby
- $Anton
- $Aria
- $Astra
  - $AstraYao
- $Banyue
- $Ben
- $Billy
- $Burnice
- $Caesar
- $Corin
- $Dialyn
- $Ellen
- $Evelyn
- $Grace
- $Harumasa
  - $AsabaHarumasa
- $Hugo
- $Jane
  - $JaneDoe
- $JuFufu
- $Koleda
- $Lighter
- $Lucia
- $Lucy
- $Lycaon
- $Manato
- $Miyabi
  - $HoshimiMiyabi
- $Nekomata
- $Nicole
- $Orphie
- $Pan
  - $PanYinhu
- $Piper
- $Pulchra
- $Qingyi
- $Rina
- $Seth
- $Seed
- $Soldier11
- $Soukaku
- $Sunna
- $Trigger
- $Vivian
- $Yanagi
  - $TsukishiroYanagi
- $YeShunguang
- $Yidhari
- $Yixuan
- $Yuzuha
- $Zhao
- $ZhuYuan

</details>