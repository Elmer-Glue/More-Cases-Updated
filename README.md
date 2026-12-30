# More Cases

Custom storage cases for SPT. Original mod by Randomizzatore.

## Requirements

- SPT 5.0
- [WTT CommonLib](https://github.com/WelcomeToTarkov/WTT-CommonLib) 4.0.0 (server and client)

## Install

Copy the `RandomizzatoreMoreCases` folder into `SPT_Runtime\user\mods`.

The folder should contain:

- `RandomizzatoreMoreCases.dll`
- `bundles.json`
- `bundles\`
- `db\CustomItems\morecases.json`

## Cases

| Case | Trader |
| --- | --- |
| Weapon Modifications case | Mechanic |
| T H I C C Weapon Modifications case | Mechanic |
| Equipment Chair | Ragman |
| Equipment Cabinet | Ragman |
| Safe | Jaeger |
| Fridge RZRV-98 | Jaeger |
| T H I C C Ammunition case | Prapor |
| T H I C C Grenade case | Prapor |
| T H I C C Medcase | Therapist |
| Weapon Rack | Prapor |

## Build

Set `GameDir` to your SPT 5.0 folder, then build `source\RandomizzatoreMoreCases.csproj`. A successful build deploys the mod into that install.

```powershell
dotnet build source\RandomizzatoreMoreCases.csproj -c Release -p:GameDir="D:\SPT_5.0"
```

## License

MIT
