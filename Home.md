# Welcome to the BetterDrops-CursedMod wiki!
### Default config
```yml
# How long to wait before drops open themselves.
auto_open: 15
# The configs of random drops
random_drops:
# The minimum time that has to happen until the first random drop.
  first_random_drop_offset: 120
  # Minimum time between random drops.
  min_random_drops_interval: 120
  # Maximum time between random drops.
  max_random_drops_interval: 240
  # Random drop wave settings. (Here you can disable them)
  wave_settings:
  # Is the drop wave enabled.
    is_enabled: true
    # Number of drops in the spawn wave.
    number_of_drops: 5
    # Items per drop, I suggest low values, if you do stupid things with this config it is your fault.
    items_per_drop: 1
    # Drop color. (It accepts Random or hex values like '#ffffff')
    color: Random
    # Cassie message on spawn drop. (Leave blank to disable)
    cassie: pitch_0.2 .g4... pitch_1 Supply jam_020_2 has been arrival
    # Will the cashier announcement sound be played at the beginning and end?
    cassie_bell: true
    # Will the gun have a full ammo?
    fill_max_ammo: true
    # Will the gun have a random attachments?
    random_attachments: true
    # The possible items inside the drop
    possible_items:
    - Adrenaline
    - Coin
    - Medkit
    - GrenadeFlash
    - GrenadeHE
    - Radio
    - Painkillers
    - ArmorCombat
    - ArmorHeavy
    - ArmorLight
    - GunRevolver
    - GunShotgun
    - GunAK
    - GunCOM15
    - GunFSP9
    - GunE11SR
# The configs of the MTF drop waves.
mtf_drop_wave:
# Is the drop wave enabled.
  is_enabled: true
  # Number of drops in the spawn wave.
  number_of_drops: 5
  # Items per drop, I suggest low values, if you do stupid things with this config it is your fault.
  items_per_drop: 1
  # Drop color. (It accepts Random or hex values like '#ffffff')
  color: Random
  # Cassie message on spawn drop. (Leave blank to disable)
  cassie: pitch_0.2 .g4... pitch_1 Supply jam_020_2 has been arrival
  # Will the gun have a full ammo?
  fill_max_ammo: true
  # Will the gun have a random attachments?
  random_attachments: true
  # The possible items inside the drop
  possible_items:
  - Adrenaline
  - Coin
  - Medkit
  - GrenadeFlash
  - GrenadeHE
  - Radio
  - Painkillers
  - ArmorCombat
  - ArmorHeavy
  - ArmorLight
  - GunRevolver
  - GunShotgun
  - GunAK
  - GunCOM15
  - GunFSP9
  - GunE11SR
# The configs of the Chaos drop waves.
chaos_drop_wave:
# Is the drop wave enabled.
  is_enabled: true
  # Number of drops in the spawn wave.
  number_of_drops: 5
  # Items per drop, I suggest low values, if you do stupid things with this config it is your fault.
  items_per_drop: 1
  # Drop color. (It accepts Random or hex values like '#ffffff')
  color: Random
  # Cassie message on spawn drop. (Leave blank to disable)
  cassie: pitch_0.2 .g4... pitch_1 Supply jam_020_2 has been arrival
  # Will the gun have a full ammo?
  fill_max_ammo: true
  # Will the gun have a random attachments?
  random_attachments: true
  # The possible items inside the drop
  possible_items:
  - Adrenaline
  - Coin
  - Medkit
  - GrenadeFlash
  - GrenadeHE
  - Radio
  - Painkillers
  - ArmorCombat
  - ArmorHeavy
  - ArmorLight
  - GunRevolver
  - GunShotgun
  - GunAK
  - GunCOM15
  - GunFSP9
  - GunE11SR
```