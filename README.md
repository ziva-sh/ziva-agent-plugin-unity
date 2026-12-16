# Ziva for Unity

> This repository is archived. Ziva is an AI agent for Godot: https://ziva.sh

[Ziva](https://ziva.sh) is an AI agent made by Zivash Inc. that docks in the Unity Editor: it reads your
scenes and prefabs, edits them, writes C#, runs PlayMode tests and reads the Console. Ziva for Unity is
available to studios through Ziva Enterprise: https://ziva.sh/unity. This repository hosts the Unity
plugin releases.

## Install

1. Download the zip for your platform from the [latest release](https://github.com/ziva-sh/ziva-agent-plugin-unity/releases/latest).
2. Close the Unity editor if your project is open.
3. Unzip, and move every folder from `ziva-unity-v<version>/` into your project's
   `Packages/` directory (they become embedded packages).
4. Open the project (Unity 6000.4+) and open **Window > Ziva**.

The dock, its browser engine, and the Ziva sidecar are all bundled; the only network
dependency at install time is Unity's own package registry.

## Support

- Ziva Discord - Godot AI agent community: https://discord.gg/hFAdBdmWxV (server page: https://discord.com/servers/ziva-sh-1446999654179934231)
- [ziva.sh](https://ziva.sh)
