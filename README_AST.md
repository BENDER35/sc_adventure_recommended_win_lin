# sc_adventure_recommended_win_lin

Instalador interactivu de **xuegos d'aventura recomendados** pa **Windows** y **Linux**, con documentación en **español**, **inglés** y **asturianu (bable)**, espeyu automáticu bidireicional GitHub ⇄ GitLab y una release en ZIP.

[![Espeyu GitHub → GitLab](https://github.com/BENDER35/sc_adventure_recommended_win_lin/actions/workflows/mirror-to-gitlab.yml/badge.svg)](https://github.com/BENDER35/sc_adventure_recommended_win_lin/actions/workflows/mirror-to-gitlab.yml)
[![Pipeline GitLab → GitHub](https://gitlab.com/BENDER_5000/sc_adventure_recommended_win_lin/badges/main/pipeline.svg)](https://gitlab.com/BENDER_5000/sc_adventure_recommended_win_lin/-/pipelines)

- GitHub: <https://github.com/BENDER35/sc_adventure_recommended_win_lin>
- GitLab: <https://gitlab.com/BENDER_5000/sc_adventure_recommended_win_lin>

## Principios

- **Namás fontes llexítimes**: repositorios de la distro, Flathub, Steam, Epic y webs oficiales de proyeutos llibres.
- **Nun s'usen cracks nin claves nin repositorios pirata**.
- **Nada s'instala ensin confirmación**: usa `--dry-run` / `-DryRun` pa ver el plan primero.
- **Idempotente**: executalu otra vuelta nun duplica les instalaciones.

## Catálogu

| ID | Xuegu | Tipu | Linux | Windows |
|----|------|------|-------|---------|
| `guildwars2` | Guild Wars 2 | Gratis | Steam (nativu) | Steam URI `582890` |
| `neverwinter` | Neverwinter | Gratis | Steam (nativu) | Steam URI `304050` |
| `supertux` | SuperTux | Llibre | Paquete | Descarga oficial |
| `freedink` | FreeDink | Llibre | Paquete | Descarga oficial |
| `scummvm` | ScummVM | Llibre | Paquete / Flatpak | Descarga oficial |
| `frotz` | Frotz | Llibre | Paquete | Descarga oficial |
| `gargoyle` | Gargoyle | Llibre | Paquete | Descarga oficial |
| `wine` | Wine | Llibre | Paquete / Flatpak | Descarga oficial |
| `wine-staging` | Wine Staging | Llibre | Paquete | Descarga oficial |
| `wine-ge` | Wine-GE | Enllaz | — | Descarga oficial |
| `proton` | Proton | Enllaz | — | Descarga oficial |
| `proton-ge` | Proton-GE | Enllaz | — | Descarga oficial |
| `lutris` | Lutris | Llibre | Paquete / Flatpak | Descarga oficial |
| `heroic` | Heroic Games Launcher | Llibre | Flatpak | Descarga oficial |
| `bottles` | Bottles | Llibre | Flatpak | Descarga oficial |
| `playonlinux` | PlayOnLinux | Llibre | Paquete | Descarga oficial |
| `protontricks` | ProtonTricks | Llibre | Paquete / Flatpak | Descarga oficial |
| `gamemode` | GameMode | Llibre | Paquete | Descarga oficial |
| `mangohud` | MangoHud | Llibre | Paquete | Descarga oficial |
| `steam` | Cliente Steam | Lanzador | Xestor de paquetes | winget `Valve.Steam` |
| `epic` | Epic Games Launcher | Lanzador | Xestor de paquetes | winget `EpicGames.EpicGamesLauncher` |

## Entamu rápido

### Linux

```bash
git clone https://github.com/BENDER35/sc_adventure_recommended_win_lin.git
cd sc_adventure_recommended_win_lin
chmod +x install_adventure_recommended.sh
./install_adventure_recommended.sh --list --lang ast
./install_adventure_recommended.sh --dry-run --install guildwars2,supertux --lang ast
./install_adventure_recommended.sh --install guildwars2,supertux --lang ast
```

Opciones: `--list`, `--check`, `--install ID[,ID...]`, `--all`, `--dry-run`, `--yes`, `--lang es|en|ast`, `--help`.

### Windows

PowerShell (5.1 o 7+):

```powershell
.\install_adventure_recommended.ps1 -List -Lang ast
.\install_adventure_recommended.ps1 -All -DryRun -Yes -Lang ast
.\install_adventure_recommended.ps1 -Install guildwars2,neverwinter,steam -Lang ast
```

Opciones: `-List`, `-Check`, `-Install ID[,ID...]`, `-All`, `-DryRun`, `-Yes`, `-Lang es|en|ast`, `-Version`, `-Help`.

> En Windows el script usa `winget` pa los lanzadores y la URI `steam://install/<appid>` pa los xuegos gratis de Steam. Si nun hai `winget`, instala **App Installer** dende Microsoft Store.

## Pruebes

```bash
make test          # bash -n + pruebes Linux + pruebes PowerShell (pwsh)
make lint          # shellcheck (si tá disponible)
```

La batería de PowerShell (`tests/test_windows.ps1`) executase con `pwsh` y comprueba el catálogu, la simulación, los idiomes, los parámetros y los códigos de salida.

## Espeyu bidireicional

| Direición | Mecanismu | Secretu necesariu |
|-----------|-----------|-------------------|
| GitHub → GitLab | GitHub Actions `.github/workflows/mirror-to-gitlab.yml` | `GITLAB_TOKEN` (secretu del repositoriu en GitHub) |
| GitLab → GitHub | GitLab CI `.gitlab-ci.yml` | `GH_TOKEN` (variable CI/CD en GitLab) |

`scripts/mirror.sh` empuja rames y etiquetes **sin `--force`**, refuga divergencies y evita bucles col marcador `[mirror-skip]`. Modu verificación:

```bash
bash scripts/mirror.sh --to gitlab --verify
bash scripts/mirror.sh --to github --verify
```

## Documentación

- [Guía didáctica (español)](GUIA_DIDACTICA.md)
- [Guía didáctica (inglés)](GUIA_DIDACTICA_EN.md)
- [Guía didáctica (asturianu)](GUIA_DIDACTICA_AST.md)
- [README (español)](README.md)
- [README (inglés)](README_EN.md)
- [Notes de la release](RELEASE_NOTES.md)

## Llicencia

MIT. Los xuegos y servicios pertenecen a los sos autores; esti proyeutu namás automatiza enllaces ya instaladores oficiales.
