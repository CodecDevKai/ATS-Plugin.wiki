# Welcome to the ATS Wiki!

### I'll explain some of the basic functions this plugin has to offer here.

## Configuration Options

### `plugin-enabled`
- **Description**: Enables or disables the functionality of the plugin.
- **Type**: Boolean
- **Default**: `true`
- **Usage**: Set to `true` to activate the plugin or `false` to deactivate it.

```yaml
plugin-enabled: true
```

---

### `base-health`
- **Description**: The default amount of health (HP) each player has.
- **Type**: Double
- **Default**: `10.0`
- **Usage**: Represents the base health a player starts with. Each heart equals 2 HP, so 10 HP is equal to 5 hearts.

```yaml
base-health: 10.0
```

---

### `added-health`
- **Description**: The amount of additional health a player receives when near other players.
- **Type**: Double
- **Default**: `2.0`
- **Usage**: Players will gain this amount of health when within a specified range of another player. Each heart is 2 HP, so 2 HP is equal to 1 heart.

```yaml
added-health: 2.0
```

---

### `toggle-max-health`
- **Description**: Enables or disables the limit on the maximum amount of health a player can have.
- **Type**: Boolean
- **Default**: `false`
- **Usage**: Set to `true` to enforce a maximum health cap on players, or `false` to allow unlimited health gain.

```yaml
toggle-max-health: false
```

---

### `max-health`
- **Description**: The maximum amount of health a player can have if `toggle-max-health` is enabled.
- **Type**: Double
- **Default**: `40.0`
- **Usage**: This defines the maximum health limit a player can have. If the maximum health is enabled, players' health will not exceed this value. Each heart is 2 HP, so 40 HP equals 20 hearts.

```yaml
max-health: 40.0
```

---

### `range`
- **Description**: The detection range in which players need to be for the health boost to apply. Measured in blocks for the X, Y, and Z axes.
- **Type**: Object (x, y, z as integers)
- **Default**: 
  - `x`: 16
  - `y`: 16
  - `z`: 16
- **Usage**: Defines the proximity range in blocks where players must be to activate the health boost.

```yaml
range:
  x: 16
  y: 16
  z: 16
```

---

### `debugging-enabled`
- **Description**: Enables or disables the debug mode of the plugin, which may cause detailed logs to appear in the console.
- **Type**: Boolean
- **Default**: `false`
- **Usage**: Set to `true` to enable debugging. This is useful for development or troubleshooting but may cause excessive logging.

```yaml
debugging-enabled: false
```

## Example Configuration

```yaml
# 1 heart = 2hp

# enables or disables the plugin
plugin-enabled: true

# the default amount of hp a player has
base-health: 10.0

# the added amount of hp a player gets when near other players
added-health: 2.0

# enables or disables a maximum amount of health
toggle-max-health: false

# the maximum amount of hp a player can have
max-health: 40.0

# the player detection range in X, Y, Z
range:
  x: 16
  y: 16
  z: 16

# enables or disables debugging mode; beware of console spam
debugging-enabled: false
```

---

## How it Works

When the plugin is enabled, players will receive a health boost based on their proximity to other players. The plugin monitors the area around each player using the configured `range` values, and if another player is within range, the player receives the `added-health` boost. If `toggle-max-health` is set to `true`, players' health will not exceed the defined `max-health`.

- **Proximity Health Boost**: For every player near the user within the defined range, the user gains the `added-health` bonus.
- **Health Limit**: If enabled, the maximum health a player can have is restricted by the `max-health` setting.

---

## Additional Notes

- **Health Representation**: Minecraft displays health in hearts, with each heart equaling 2 HP. This plugin calculates player health in HP, meaning that a base health of `10` is equivalent to 5 hearts.
- **Debugging**: Debugging is disabled by default; enabling it will result in console spam (I recommend leaving this disabled unless needed).

For further customization, you can modify the values in the `config.yml` file to suit your server's gameplay style, and then run `/ats reload` to reload the config at runtime.

---

## Commands

### `/ats`
- **Description**: This command provides an overview of the plugin's available commands.
- **Usage**: 
   - `/ats`: Shows available commands.

### `/ats reload`
- **Description**: Reloads the plugin configuration without needing to restart the server. Any changes made in `config.yml` will be applied immediately.
- **Usage**: 
   - `/ats reload`: Reloads the plugin configuration.
