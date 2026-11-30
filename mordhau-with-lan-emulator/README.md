# Mordhau LAN

This egg runs the Mordhau dedicated server under Wine alongside the Mordhau LAN API Emulator for local network play.

## Server setup

Installation requires an x86-64 Wings node with internet access. The installer uses SteamCMD to download the Windows dedicated server (app `629800`) and sets up the emulator and its dependencies. Once installed, the server can run offline.

1. Import [egg-mordhau-lan.json](egg-mordhau-lan.json) into the panel and create a server with the egg.
2. Assign all four required port allocations listed below to the Pelican server.
3. Set **Advertised IPv4 address** (`ADVERTISED_IP`) to the address players use to reach the Wings node on the LAN.
4. Set **Starting map** (`START_MAP`) if you want to change the default, `FFA_Contraband`.
5. Start the server and wait for `Mordhau LAN ready` in the console.

Set **Server name** (`MORDHAU_SERVER_NAME`) in Pelican's startup settings to change the name shown in Mordhau's server browser. The launcher writes the name to `game/Mordhau/Saved/Config/WindowsServer/Game.ini` on the next start. Leaving the variable blank keeps the name in that file. For servers installed with an older egg, update the egg and reinstall once to deploy the updated launcher.

Administrators can change **Emulator repository** (`EMULATOR_REPO`) and **Emulator branch** (`EMULATOR_BRANCH`) in the panel. Reinstall the server to apply either change. Player data is stored in `player-data/Users.json` and is preserved by the installer on reinstall.

## Pelican console

The console streams the dedicated server log from `game/Mordhau/Saved/Logs/Mordhau-console.log`. The previous run's log is saved as `Mordhau-console-previous.log` in the same directory.

After `Mordhau LAN ready`, enter a Mordhau RCON command such as `playerlist` or `say Server restart in five minutes`. Responses appear in the same console. Pelican's **Stop** button and the `stop` console command ask Mordhau to shut down over RCON and wait for it to exit before stopping the emulator. If Mordhau is still running after 15 seconds, the launcher falls back to stopping Wine.

The launcher manages `RconPort` and `RconPassword` in `Game.ini`, using TCP 27020 inside the server container and generating a password each start. Keep TCP 27020 unpublished in Pelican.

## Client setup

Set up GameTool in each Mordhau client. [GameTool instructions](https://github.com/sebh974/Mordhau-LAN-API-Emulator/blob/perf-cache-catalog-fix-timer-leak/README.md#gametool-usage)

In the client's `config.ini`, set `Master` to `http://<ADVERTISED_IP>:3333`, using the Wings node's LAN IPv4 address. Launch the client with `Mordhau-Win64-Shipping.exe`.

## Required Server Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 25565 | UDP | Mordhau gameplay. Set this as the primary allocation. |
| 27015 | UDP | Mordhau server queries |
| 15000 | UDP | Mordhau beacon |
| 3333 | TCP | LAN API emulator |

The game port comes from the primary allocation. If you change the query or beacon allocation, update `QUERY_PORT` or `BEACON_PORT` to match. The three UDP ports must be distinct. The LAN API uses a fixed port of `3333`.
