# Starship Themes for Home Assistant

Three dark palettes for dashboards, wall panels and phones. One YAML file installs all three. No custom cards or JavaScript are required.

![Bridge, Matrix and Dreadnought palette examples](preview.svg)

The illustration uses example readings. Home Assistant controls the layout of native cards. The theme sets colours, typography, card borders, corner radii and control states.

| Theme | Appearance |
| --- | --- |
| **Starship Bridge** | Deep navy, turquoise and ice blue with amber highlights |
| **Starship Matrix** | Black and evergreen surfaces with luminous green controls |
| **Starship Dreadnought** | Near-black surfaces, bright white text, crimson accents and sharper corners |

## Install

If your configuration already loads the themes directory, keep that setup. Otherwise add the following to `configuration.yaml`, merging it into any existing `frontend` section.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Check the configuration and restart Home Assistant if you changed the frontend configuration.

### HACS custom repository

1. Open HACS and select **Custom repositories** from the menu.
2. Add `https://github.com/ArrowSK/ha-starship` with the **Theme** category.
3. Download **Starship Themes**.
4. In Developer Tools → Actions, run `frontend.reload_themes`.
5. Open your profile, choose a Starship theme and use dark mode. Each device can have its own selection.

### Manual installation

Copy [starship.yaml](themes/starship.yaml) to `config/themes/starship.yaml`, then reload themes. Use one installation method at a time to avoid duplicate theme keys.

## Dashboard integration

A view with a fixed theme can override your profile. For a dashboard that follows the profile, leave its view theme unset. Cards with fixed colour values may retain those colours.

For dashboard authors, all three palettes include these optional CSS variables.

| Purpose | Variables |
| --- | --- |
| Card surfaces | `--bridge-surface`, `--bridge-panel`, `--bridge-line` |
| Text | `--bridge-text`, `--bridge-muted`, `--bridge-ink` |
| Accents | `--bridge-accent`, `--bridge-alt`, `--bridge-gold` |

For example, this optional [card-mod](https://github.com/thomasloven/lovelace-card-mod) snippet adds a coloured edge to a card.

```yaml
card_mod:
  style: |
    ha-card {
      background: var(--bridge-surface, #081924);
      color: var(--bridge-text, #eff8ff);
      border-left: 4px solid var(--bridge-accent, #59e1cc);
    }
```

Use text or icons alongside colour for alarms and critical actions. The themes do not modify automations, permissions, entities or device behaviour.

## Remove

Select another theme, remove the package through HACS or delete the manually installed YAML file, then reload themes.

[Home Assistant frontend documentation](https://www.home-assistant.io/integrations/frontend/) · [HACS theme documentation](https://www.hacs.xyz/docs/publish/theme/)

## Licence

Released under the [MIT Licence](LICENSE).
