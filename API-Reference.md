_Please excuse me if this reference is messy, I've never made one before._

***

**This is a brief documentation of the basic functions included in Cuwo and is intended to make creating scripts (commands) for Cuwo easier.  Also please help me, I don't want to do this all by myself and there are probably those of you who are much better at this than I.**

## Common imports

**`from`**
* `cuwo.script` - [does something]

   **`import`**
   * `ServerScript` - [does something]
   * `command` - [does something]
   * `admin` - [does something]
   * `get_player` - [does something]
   * `ScriptInterface` - [does something]
   * `ConnectionScript` - [does something]
* `cuwo.common` - [does something]

   **`import`**
   * `get_chunk` - [does something]
   * `parse_command` - [does something]
   * `create_file_path` - [does something]
   * `open_create` - [does something]
   * `get_power` - [does something]
   * `get_item_name` - [does something]
   * `is_bit_set` - [does something]
* `cuwo.packet` - [does something]

   **`import`**
   * `HitPacket` - [does something]
   * `HIT_NORMAL` - [does something]
   * `ServerUpdate` - [does something]
   * `PickupAction` - [does something]
* `cuwo.vector` - [does something]

   **`import`**
   * `Vector3` - [does something]
* `cuwo.exceptions` - [does something]

   **`import`**
   * `InvalidData` - [does something]
* `cuwo.entity` - [does something]

   **`import`**
   * `FLAGS_1_HOSTILE` - [does something]
* `cuwo.constants` - [does something]

   **`import`**
   * `WARRIOR_CLASS` - [does something]
   * `RANGER_CLASS` - [does something]
   * `MAGE_CLASS` - [does something]
   * `ROGUE_CLASS` - [does something]

***

## Common Methods
* _Notes:_
* _'...' means some var should go here._
* _This is not finished at all. I still need to add more variables._
* _Currently self is just a placeholder for the vars that will make the functions complete.  These are just all of the functions I have found with self starting them, loosely categorized._
* _All of these I found within already made scripts in Cuwo and once completely finished and listed, I will look into the source code of Cuwo to add to the list._

###   `self`
* `ban_entries[...]` - [does something]
* `save_bans()` - [does something]
* `server` - [does something]
* `interface` - [does something]
* `protocol` - [does something]
* `input_loop` - [does something]
* `input` - [does something]
* `sendLine(...)` - [does something]
* `console` - [does something]
* `io` - [does something]
* `timeout_call` - [does something]
* `connection` - [does something]
* `commands` - [does something]

irc

* `factory` - [does something]
* `join(..., ...)` - [does something]
* `send(...)` - [does something]
* `nickname` - [does something]
* `username` - [does something]
* `realname` - [does something]
* `channel` - [does something]
* `commandprefix` - [does something]
* `chatprefix` - [does something]
* `password` - [does something]
* `channel_password` - [does something]
* `rights` - [does something]
* `describe(..., ...)` - [does something]
* `msg(..., ...)` - [does something]
* `userLeft(..., ...)` - [does something]
* `ops` - [does something]
* `voices` - [does something]
* `bot` - [does something]
* `client_factory` - [does something]

file handling

* `observer` - [does something]
* `file_observer` - [does something]

packets

* `on_packet` - [does something]
* `on_bad_packet` - [does something]
* `transport` - [does something]
* `name` - [does something]
* `max` - [does something]
* `players` - [does something]
* `mode` - [does something]
* `ip` - [does something]
* `location` - [does something]
* `ip` - [does something]
* `address` - [does something]
* `update_loop` - [does something]
* `send_packet(..., ...)` - [does something]
* `on_ack` - [does something]
* `has_response` - [does something]
* `client` - [does something]

anticheat

* `last_entity_update` - [does something]
* `level_cap` - [does something]
* `allow_dual_wield` - [does something]
* `rarity_cap` - [does something]
* `name_filter` - [does something]
* `log_level` - [does something]
* `log_message` - [does something]
* `disconnect_message` - [does something]
* `irc_log_level` - [does something]
* `glider_abuse_count` - [does something]
* `cooldown_margin` - [does something]
* `max_hit_distance` - [does something]
* `max_hit_distance_strikes` - [does something]
* `max_cooldown_strikes` - [does something]
* `max_air_time` - [does something]
* `speed_margin` - [does something]
* `on_name_update` - [does something]
* `on_class_update` - [does something]
* `on_equipment_update` - [does something]
* `on_level_update` - [does something]
* `on_skill_update` - [does something]
* `on_multiplier_update` - [does something]
* `on_flags_update` - [does something]
* `on_appearance_update` - [does something]
* `has_illegal_skills` - [does something]
* `remove_cheater` - [does something]
* `combat_end_time` - [does something]
* `use_ability(...)` - [does something]
* `has_illegal_class` - [does something]
* `has_illegal_multiplier` - [does something]
* `has_illegal_charged_mp` - [does something]
* `has_illegal_consumable` - [does something]
* `has_illegal_flags` - [does something]
* `has_illegal_appearance` - [does something]
* `time_since_update` - [does something]
* `last_entity_update` - [does something]
* `last_mana` - [does something]
* `last_health` - [does something]
* `mana` - [does something]
* `health` - [does something]
* `check_flying` - [does something]
* `is_dead` - [does something]
* `on_death` - [does something]
* `is_item_illegal` - [does something]
* `hit_distance_strikes` - [does something]
* `ability_cooldown` - [does something]
* `log_level` - [does something]
* `irc_log_level` - [does something]
* `disable_irc_logging` - [does something]
* `log` - [does something]
* `format` - [does something]
* `disconnect_message` - [does something]
* `allow_dual_wield` - [does something]
* `cooldown_strikes` - [does something]
* `last_attacking` - [does something]
* `attack_count` - [does something]
* `last_glider_active` - [does something]
* `glider_count` - [does something]
* `glider_abuse_count` - [does something]
* `air_time` - [does something]
* `time_since_update` - [does something]
* `max_air_time` - [does something]
* `last_pos` - [does something]
* `time_traveled` - [does something]
* `distance_traveled` - [does something]

_**Updating**_