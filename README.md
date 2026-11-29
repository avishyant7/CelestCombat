# CelestCombat

[![Modrinth](https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact/available/modrinth_vector.svg)](https://modrinth.com/plugin/celestcombat)

A comprehensive combat management plugin for Minecraft servers.

## Requirements

- **Minecraft Version:** 26.2
- **Server Software:** Paper, Purpur, Folia (verify each server implementation independently)
- **Java Version:** 25+

### Optional Dependencies
- **WorldGuard** - For region protection integrations
- **GriefPrevention** - For claim-based protection integrations

## Installation

1. Download the latest release from [Modrinth](https://modrinth.com/plugin/celestcombat)
2. Place the `.jar` file in your server's `plugins` folder
3. Restart the server
4. Configure the plugin in `plugins/CelestCombat/config.yml`

## Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/cc help` | `celestcombat.command.use` | Display command help |
| `/cc reload` | `celestcombat.command.use` | Reload plugin configuration |
| `/cc tag <player1> [player2]` | `celestcombat.command.use` | Manually tag players |
| `/cc removetag <player/world/all>` | `celestcombat.command.use` | Remove tags |

**Aliases:** `/cc`, `/combat`, `/celestcombat`

## Permissions

| Permission | Default | Description |
|------------|---------|-------------|
| `celestcombat.command.use` | OP | Access to all plugin commands |
| `celestcombat.update.notify` | OP | Receive update notifications |
| `celestcombat.bypass.tag` | false | Bypass tagging |

## Building

Requires JDK 25.

```bash
git clone https://github.com/avishyant7/CelestCombat.git
cd CelestCombat
./gradlew build
```

The compiled JAR will be available in `build/libs/`.

## Compatibility Notes

This updates the compile target and plugin metadata for Paper 26.2. Compilation alone does not prove runtime compatibility. Test on a disposable 26.2 server before production use and verify optional integrations separately.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly

## Support

- **Issues & Bug Reports:** [GitHub Issues](https://github.com/avishyant7/CelestCombat/issues)
- **Discord Community:** [Join our Discord](https://discord.com/invite/FJN7hJKPyb)

## Statistics

[![bStats](https://bstats.org/signatures/bukkit/CelestCombat.svg)](https://bstats.org/plugin/bukkit/CelestCombat/25387)

## License

This project is licensed under the GPLv3 License - see the [LICENSE](LICENSE) file for details.
