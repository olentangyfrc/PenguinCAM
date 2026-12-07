# Multi-Team Architecture

## Overview

PenguinCAM now supports hosting for multiple FRC teams with team-specific configuration stored in Onshape. This architecture allows each team to customize their PenguinCAM experience without requiring separate deployments.

## Architecture Changes

### 1. Onshape Authentication

The main app prompts for Onshape sign-in when there is no active Onshape session.

### 2. Team Configuration (YAML)

Teams store configuration in Onshape documents as `PenguinCAM-config.yaml`:

```yaml
team:
  number: 6238
  name: "Popcorn Penguins"

machining:
  # Future: default_material, custom_feed_rates

ui:
  # Future: logo_url, primary_color
```

**Why YAML?**
- Comments allowed (self-documenting)
- FRC teams already familiar with YAML (WPILib configs)
- More human-friendly than JSON
- Excellent Python support via PyYAML

### 3. User Identity from Onshape

When launched from Onshape, PenguinCAM fetches:
- **User info:** Name, email from `/users/sessioninfo`
- **Team info:** Company/org name from document owner
- **Team config:** YAML file from team's documents

This information is:
- Stored in Flask session
- Displayed in UI header
- Used in G-code comments (future)

### 4. Config-Driven Features

- Custom machining presets per team
- UI branding (logo, colors)
- Default materials and feed rates

## File Structure

### New Files

- **`team_config.py`** - TeamConfig class for loading/managing config
- **`PenguinCAM-config-template.yaml`** - Template for teams to customize

### Modified Files

- **`frc_cam_gui_app.py`** - Removed mandatory auth, added config loading
- **`onshape_integration.py`** - Added `fetch_config_file()`, `get_user_session_info()`, `get_document_company()`
- **`requirements.txt`** - Added flask-limiter and PyYAML dependencies

## Usage Flow

### Scenario 1: Standalone DXF Upload (Anonymous)

```
User visits penguincam.popcornpenguins.com
  ↓
No authentication required
  ↓
Uploads DXF, generates G-code
  ↓
Downloads .nc file
```

### Scenario 2: Onshape Import and Download

```
User clicks "Send to PenguinCAM" in Onshape
  ↓
Onshape OAuth (one-time per session)
  ↓
Fetches user info, team info, team config
  ↓
Imports DXF, generates G-code
  ↓
User downloads the generated .nc file
```

## Team Config Setup

### For Teams Using Onshape:

1. **Create Config Document:**
   - In Onshape, create new document: `PenguinCAM-config`
   - Add a Text/Plain tab
   - Name it: `PenguinCAM-config.yaml`

2. **Copy Template:**
   - Use `PenguinCAM-config-template.yaml` as starting point
   - Update team number, name

3. **Test:**
   - Import any part from Onshape
   - Check logs to verify config is loaded

### For Teams NOT Using Onshape:

- No config needed
- Use standalone DXF upload

## Security Model

### Public Routes (No Auth)

- `/` - Home page
- `/process` - G-code generation (rate limited: 10/min)
- `/download` - File download
- `/uploads` - Serve uploaded DXFs
- All `/onshape/*` routes (protected by Onshape OAuth)

### Rate Limiting

All routes protected by Flask-Limiter:
- Global default: 200 requests/hour
- `/process`: 10 requests/minute (CPU intensive)
- `/onshape/import`: 20 requests/minute

## Future Enhancements

### Planned Config Properties

```yaml
machining:
  default_material: "plywood"
  custom_feed_rates:
    aluminum: 55
    plywood: 75
  default_tool_diameter: 0.157
  sacrifice_board_depth: 0.008

ui:
  logo_url: "https://team-website.com/logo.png"
  primary_color: "#1976d2"
  team_motto: "Popcorn Power!"
  show_cycle_time: true

safety:
  require_confirmation_for_aluminum: true
  max_feed_rate: 100
```

### Planned Features

- **Per-Team Branding:** Custom logo, colors in UI header
- **Custom Material Presets:** Team-specific feed rates
- **Usage Analytics:** Track G-code generation per team
- **Team Directory:** Public list of teams using PenguinCAM

## Migration from Single-Team

### Team 6238 (Popcorn Penguins)

1. **Create config in Onshape** using the supplied template
2. **No code changes needed** - config system is backwards compatible
3. **Test the Onshape sign-in and import workflow**

### Breaking Changes

- **None!** Existing Team 6238 workflows continue to work
- Direct DXF upload always worked, still works
- Onshape import works the same

## Deployment Checklist

- [ ] Add `PenguinCAM-config.yaml` to Team 6238 Onshape
- [ ] Test Onshape import (verify config loading)
- [ ] Test standalone DXF upload (verify no auth required)
- [ ] Monitor Railway logs for errors
- [ ] Update documentation/README for other teams

## Benefits

### For Teams

- **No barriers to entry:** Try PenguinCAM without any setup
- **Easy customization:** Edit YAML file in Onshape
- **Familiar:** YAML format used in FRC robot code

### For PenguinCAM

- **Single deployment:** One app serves all teams
- **Scalable:** Add teams without code changes
- **Maintainable:** Team-specific logic in config, not code
- **Observable:** Track usage per team via logs

### For FRC Community

- **Lower friction:** Teams can start using immediately
- **Shared improvements:** All teams benefit from updates
- **Best practices:** Template config documents good defaults
- **Community growth:** More teams = more contributors
