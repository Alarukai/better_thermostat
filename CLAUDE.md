# Better Thermostat - Claude AI Development Guide

## Project Overview

**Better Thermostat** is a custom Home Assistant integration that enhances smart thermostat functionality with advanced control algorithms, intelligent automation, and improved TRV (Thermostatic Radiator Valve) management.

- **Current Version**: 1.8.0-beta-11
- **Domain**: `better_thermostat`
- **Min HA Version**: 2024.12 (tested up to 2025.11.3)
- **Python Version**: 3.12
- **License**: Apache 2.0
- **Repository**: https://github.com/KartoffelToby/better_thermostat
- **Documentation**: https://better-thermostat.org/

## Core Purpose

This integration transforms standard TRVs and thermostats into intelligent heating systems by:
- Using remote temperature sensors for accurate room temperature measurement
- Implementing advanced control algorithms (MPC, PID, TPI, AI Time Based)
- Automating window/door detection to prevent energy waste
- Enabling multi-TRV grouping for rooms with multiple radiators
- Providing Google Home compatibility
- Automatic valve maintenance to prevent stuck valves

## Architecture Overview

### Component Structure

```
custom_components/better_thermostat/
├── __init__.py              # Integration setup and entry point
├── climate.py               # Main climate entity (BetterThermostat class)
├── config_flow.py           # Configuration UI flow
├── sensor.py                # Additional sensor entities
├── number.py                # Number entities for preset temperatures
├── switch.py                # Switch entities for features
├── calibration.py           # Core calibration logic
├── diagnostics.py           # Diagnostic data export
├── device_action.py         # Device automation actions
├── device_condition.py      # Device automation conditions
├── device_trigger.py        # Device automation triggers
├── manifest.json            # Integration metadata
├── services.yaml            # Service definitions
├── strings.json             # UI strings (English)
├── adapters/                # Hardware adapter layer
│   ├── __init__.py
│   ├── base.py             # Shared adapter functions
│   ├── delegate.py         # Adapter delegation logic
│   ├── generic.py          # Generic climate entity adapter
│   ├── mqtt.py             # MQTT-specific adapter
│   ├── deconz.py           # deCONZ-specific adapter
│   └── tado.py             # Tado-specific adapter
├── events/                  # Event handlers
│   ├── __init__.py
│   ├── temperature.py      # Temperature change events
│   ├── trv.py              # TRV state change events
│   ├── window.py           # Window/door sensor events
│   └── cooler.py           # Cooler-related events
├── model_fixes/             # Device-specific quirks/fixes
│   ├── __init__.py
│   ├── model_quirks.py     # Quirk loader and registry
│   ├── default.py          # Default model behavior
│   └── [device models].py  # Specific device fixes
├── utils/                   # Utility modules
│   ├── __init__.py
│   ├── const.py            # Constants and configuration
│   ├── helpers.py          # Helper functions
│   ├── controlling.py      # Control logic
│   ├── watcher.py          # State monitoring
│   ├── weather.py          # Weather integration
│   ├── retry.py            # Retry mechanisms
│   └── calibration/        # Calibration algorithms
│       ├── __init__.py
│       ├── pid.py          # PID controller
│       ├── mpc.py          # Model Predictive Control
│       └── tpi.py          # Time Proportional Integral
└── translations/            # Localization files (multiple languages)
```

### Key Design Patterns

1. **Adapter Pattern**: Hardware-specific logic is abstracted into adapters (generic, mqtt, deconz, tado)
2. **Event-Driven Architecture**: State changes trigger events (temperature, window, TRV, cooler)
3. **Strategy Pattern**: Multiple calibration algorithms can be selected at runtime
4. **Model Quirks**: Device-specific behavior is isolated in model_fixes modules
5. **State Persistence**: RestoreEntity ensures state survives HA restarts

## Control Algorithms

### 1. MPC (Model Predictive Control)
- **File**: `utils/calibration/mpc.py`
- Uses physical modeling of room and radiator dynamics
- Predicts future temperature changes
- Optimizes valve opening for energy efficiency
- State: Position in state map, thermal parameters

### 2. PID Controller
- **File**: `utils/calibration/pid.py`
- Proportional-Integral-Derivative control
- Auto-tuning capability (beta)
- Parameters: Kp (proportional), Ki (integral), Kd (derivative)
- Learns room characteristics over time

### 3. TPI (Time Proportional Integral)
- **File**: `utils/calibration/tpi.py`
- Cycles valve on/off or modulates position
- Reduces temperature overshoot
- Good for systems with thermal inertia

### 4. AI Time Based
- **File**: `calibration.py`
- Custom algorithm (not actual AI/ML)
- Calculates required heating power
- Adjusts TRV calibration to achieve target
- Improves upon standard TRV algorithms

## Development Environment

### Prerequisites
- **VSCode** with Remote-Containers extension
- **Docker Desktop** or Docker Engine
- **Git**

### Initial Setup

```bash
# 1. Clone the repository
git clone https://github.com/KartoffelToby/better_thermostat.git
cd better_thermostat

# 2. Open in VSCode
code .

# 3. Reopen in Container
# Click green button in bottom-left corner → "Reopen in Container"

# 4. Wait for container build (first time takes ~5-10 minutes)

# 5. Run Home Assistant
# Open Task Runner (Ctrl+Shift+P → "Tasks: Run Task")
# Select "Run Home Assistant on port 9123"

# 6. Access HA in browser
# http://localhost:9123
```

### DevContainer Configuration
- **Location**: `.devcontainer/devcontainer.json`
- **Base Image**: Home Assistant development container
- **Mounted Volumes**: Project directory, config directory
- **Ports**: 9123 (HA), 9124 (alternative)
- **Extensions**: Python, Pylint, Ruff, GitLens

### VSCode Tasks
Available via Task Runner (`.vscode/tasks.json`):
- **Run Home Assistant on port 9123**: Start HA in normal mode
- **Sync configuration.yaml (Override local)**: Update dev config from repo
- **Install a specific version of Home Assistant**: Test against specific HA version
- **Upgrade Home Assistant to latest dev**: Update to cutting-edge HA

### Debugging
1. Use VSCode Debugger (F5)
2. Configuration in `.vscode/launch.json`
3. Set breakpoints in Python files
4. HA runs on http://localhost:9123
5. No Task Run needed when debugging

## Code Quality & Standards

### Linting & Formatting

#### Ruff (Primary Tool)
- **Config**: `pyproject.toml` → `[tool.ruff]`
- **Target**: Python 3.12
- **Line Length**: 88 characters
- **Enabled Rules**:
  - E, F, W: pycodestyle errors, pyflakes, warnings
  - UP: pyupgrade (modern Python syntax)
  - D: pydocstyle (numpy convention)
  - C4: flake8-comprehensions
  - PL: pylint compatibility
  - I: isort (import sorting)
- **Run**: `ruff check .` or `ruff format .`

#### Pylint (Secondary)
- **Config**: `.pylintrc`
- **Max Line Length**: 150 characters
- **Ignored Paths**: tests, tmp, docs, scripts, blueprints
- **Good Variable Names**: i, j, k, ex, _, id, db, hass
- **Run**: `pylint custom_components/better_thermostat/`

#### Pre-commit Hooks
- **Config**: `.pre-commit-config.yaml`
- **Hooks**:
  - ruff (with --fix)
  - ruff-format
- **Setup**: `pre-commit install`
- **Run manually**: `pre-commit run --all-files`

### Docstring Standards

**Convention**: NumPy-style docstrings

```python
def example_function(param1, param2):
    """Short description of function.

    Longer description with more details about what this
    function does and how it works.

    Parameters
    ----------
    param1 : str
        Description of param1
    param2 : int
        Description of param2

    Returns
    -------
    bool
        Description of return value

    Raises
    ------
    ValueError
        When input is invalid
    """
    pass
```

**Reference**: https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html

### Code Style Guidelines

1. **Imports**: Use isort standards, group by stdlib → third-party → local
2. **Type Hints**: Encouraged but not strictly enforced
3. **Async/Await**: Use async functions for HA compatibility
4. **Error Handling**: Log errors with `_LOGGER.exception()` or `_LOGGER.error()`
5. **Constants**: Define in `utils/const.py`
6. **Magic Numbers**: Avoid; use named constants
7. **Comments**: Explain "why", not "what"

## Testing

### Test Framework
- **Tool**: pytest
- **Config**: `pyproject.toml` → `[tool.pytest.ini_options]`
- **Location**: `tests/` directory

### Test Structure

```
tests/
├── conftest.py                          # Shared fixtures
├── unit/                                # Unit tests
│   ├── test_*.py
│   └── ...
└── integration tests (root level)      # Integration tests
    ├── test_*.py
    └── ...
```

### Key Test Files
- `test_adapters_none_handling.py`: Adapter null safety
- `test_calibration_default_mode.py`: Default calibration behavior
- `test_mpc.py`, `test_pid.py`, `test_tpi.py`: Algorithm tests
- `test_window_no_off_mode.py`: Window detection
- `test_grouped_trv_calibration.py`: Multi-TRV grouping
- `test_control_queue_retry.py`: Retry mechanisms

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_pid.py

# Run with coverage
pytest --cov=custom_components.better_thermostat

# Run with verbose output
pytest -v

# Run only unit tests
pytest tests/unit/

# Run specific test by name
pytest -k "test_pid_controller"
```

### Test Fixtures (conftest.py)
Common fixtures for mocking Home Assistant components:
- `hass`: Mock Home Assistant instance
- Mock climate entities
- Mock sensor entities
- State machine utilities

## Configuration & Constants

### Key Configuration Files

#### manifest.json
- Domain, version, dependencies
- HA version requirements
- Integration metadata
- HACS compatibility

#### utils/const.py
Central location for:
- Configuration keys (`CONF_*`)
- Attribute names (`ATTR_*`)
- Default values
- Enums (CalibrationMode, etc.)
- Service schemas

### Important Constants

```python
DOMAIN = "better_thermostat"
PLATFORMS = [Platform.CLIMATE, Platform.SENSOR, Platform.NUMBER, Platform.SWITCH]

# Calibration modes
CalibrationMode.MPC
CalibrationMode.PID
CalibrationMode.TPI
CalibrationMode.AI_TIME_BASED
CalibrationMode.AGGRESIVE_CALIBRATION

# Configuration keys
CONF_HEATER              # TRV entities
CONF_SENSOR              # Temperature sensor
CONF_WINDOW              # Window/door sensors
CONF_COOLER              # Cooler entity
CONF_HUMIDITY            # Humidity sensor
CONF_WEATHER             # Weather entity
CONF_CALIBRATION_MODE    # Selected algorithm
```

## Adapter System

### Purpose
Adapters handle integration-specific quirks and communication patterns for different hardware/integration types.

### Available Adapters

1. **Generic** (`adapters/generic.py`)
   - Default adapter for standard climate entities
   - Works with most integrations

2. **MQTT** (`adapters/mqtt.py`)
   - For Zigbee2MQTT devices
   - Direct MQTT message handling

3. **deCONZ** (`adapters/deconz.py`)
   - deCONZ-specific behaviors
   - Special attribute handling

4. **Tado** (`adapters/tado.py`)
   - Tado thermostat integration
   - Preset and mode mapping

### Adapter Interface

Key functions all adapters must implement:
- `init()`: Initialize adapter
- `get_info()`: Get device information
- `get_current_offset()`: Get calibration offset
- `get_min_offset()`, `get_max_offset()`, `get_offset_step()`: Offset limits
- `set_temperature()`: Set target temperature
- `set_hvac_mode()`: Set HVAC mode
- `set_local_temperature()`: Set calibration/offset

### Adding New Adapters

1. Create `adapters/your_adapter.py`
2. Implement all functions from `generic.py`
3. Override only what needs special handling
4. Reuse generic functions where possible:

```python
async def set_temperature(self, entity_id, temperature):
    """Set new target temperature."""
    return await generic_set_temperature(self, entity_id, temperature)
```

5. Update `adapters/delegate.py` to register new adapter

## Model Quirks System

### Purpose
Handle device-specific bugs, limitations, and special behaviors.

### Location
`custom_components/better_thermostat/model_fixes/`

### Model Quirk Files
Each file is named after the device model:
- `BHT-002-GCLZB.py`
- `TRVZB.py`
- `TS0601.py`
- `SEA801-Zigbee_SEA802-Zigbee.py`
- etc.

### Quirk Interface

```python
def fix_local_temperature_calibration(self, entity_id, offset):
    """Adjust calibration for device-specific behavior."""
    # Device-specific adjustments
    return adjusted_offset
```

Common quirk functions:
- `fix_local_temperature_calibration()`: Adjust offset calculations
- Device-specific initialization
- State mapping corrections

### Loading Quirks
- `model_quirks.py`: Quirk registry and loader
- Quirks loaded based on device model string
- Falls back to `default.py` if no specific quirk exists

## State Management

### Persistence
Uses Home Assistant's `RestoreEntity`:
- `climate.py` extends `RestoreEntity`
- State saved to `.storage/core.restore_state`
- Survives HA restarts

### Stored State
- Last temperature setting per preset
- Calibration algorithm state (PID parameters, MPC state, etc.)
- Window open state
- Last HVAC mode
- Custom attributes

### Storage Format
JSON-based storage in HA's storage directory:
- PID states: Kp, Ki, Kd, integral, last_error
- MPC states: State map position, thermal parameters
- TPI states: Cycle state, accumulated error

### State Restoration Flow
1. Integration loads → `async_added_to_hass()`
2. Call `await self.async_get_last_state()`
3. Restore from previous state
4. Initialize with defaults if no previous state

## Events & Triggers

### Event Handlers
Located in `events/` directory:

1. **temperature.py** (`trigger_temperature_change`)
   - Handles temperature sensor updates
   - Filters noise/outliers
   - Calculates temperature trends
   - Triggers recalibration

2. **trv.py** (`trigger_trv_change`)
   - Monitors TRV state changes
   - Detects manual adjustments
   - Handles availability changes
   - Updates grouped TRVs

3. **window.py** (`trigger_window_change`)
   - Window/door sensor monitoring
   - Automatic heating pause
   - Configurable timeout
   - Resume after closure

4. **cooler.py** (`trigger_cooler_change`)
   - Cooler mode handling
   - Summer mode detection
   - Cooling vs heating logic

### Event Registration
Events registered in `climate.py`:
```python
async_track_state_change_event(
    hass, sensor_entity, trigger_temperature_change
)
```

## Services

### Custom Services
Defined in `services.yaml`:

1. **set_temp_target_temperature**
   - Dynamically set preset temperatures
   - Deprecated in favor of number entities

2. **reset_pid**
   - Reset PID controller state
   - Useful when room characteristics change significantly

### Service Schemas
Located in `utils/const.py`:
- `BETTERTHERMOSTAT_SET_TEMPERATURE_SCHEMA`
- `BETTERTHERMOSTAT_RESET_PID_SCHEMA`

## Preset Temperature System

### Number Entities
- **File**: `number.py`
- **Purpose**: Configurable preset temperatures
- **Category**: Config
- **Entity IDs**: `number.better_thermostat_preset_{preset_name}`

### Available Presets
Default temperatures:
- **Away**: 16.0°C
- **Boost**: 24.0°C
- **Comfort**: 21.0°C
- **Eco**: 19.0°C
- **Home**: 20.0°C
- **Sleep**: 18.0°C
- **Activity**: 22.0°C

### Preset Selection
During setup/config, users select which presets to enable.
Number entities created only for enabled presets.

### Preset Persistence
Temperatures stored in HA storage, survive restarts.

## Device Actions, Conditions, Triggers

### Device Actions (`device_action.py`)
Automations can call actions on Better Thermostat devices:
- Set temperature
- Set HVAC mode
- Set preset mode

### Device Conditions (`device_condition.py`)
Automations can check device states:
- Current temperature
- Target temperature
- HVAC mode
- Preset mode

### Device Triggers (`device_trigger.py`)
Automations can trigger on:
- Temperature changes
- Mode changes
- Preset changes

## Diagnostics

### File
`diagnostics.py`

### Purpose
Export detailed device state for troubleshooting.

### Included Data
- Configuration
- Current state
- TRV states
- Calibration parameters
- Error history
- Algorithm state (PID/MPC/TPI)

### Usage
Home Assistant → Devices → Better Thermostat → Download Diagnostics

## Translation & Localization

### Files
`translations/*.json`

### Supported Languages
- English (en)
- German (de)
- French (fr)
- Italian (it)
- Greek (el)
- Danish (da)
- Russian (ru)
- Turkish (tr)
- Polish (pl)

### Translation Platform
[Inlang Editor](https://inlang.com/editor/github.com/KartoffelToby/better_thermostat)

### Adding Translations
1. Copy `strings.json` to `translations/{lang_code}.json`
2. Translate all strings
3. Test with HA language setting
4. Submit PR

## Common Development Tasks

### Adding a New Feature

1. **Update constants** in `utils/const.py`
2. **Add config option** in `config_flow.py`
3. **Implement logic** in appropriate module
4. **Add tests** in `tests/`
5. **Update documentation**
6. **Run linters**: `ruff check .` and `ruff format .`
7. **Test in dev environment**

### Modifying Control Algorithm

1. **Locate algorithm file**: `utils/calibration/{mpc,pid,tpi}.py`
2. **Understand state management**: Import/export functions
3. **Test changes**: Run algorithm-specific tests
4. **Update diagnostics** if state structure changes
5. **Consider migration** if breaking changes to state

### Fixing Device-Specific Issues

1. **Identify device model**: Check diagnostics or attributes
2. **Create/modify quirk file**: `model_fixes/{model}.py`
3. **Implement fix**: Override necessary functions
4. **Test with actual device** or create test case
5. **Document quirk** in code comments

### Adding Support for New Integration

1. **Research integration**: Understand how it exposes climate entities
2. **Create adapter**: `adapters/new_integration.py`
3. **Implement adapter interface**: Follow `generic.py` pattern
4. **Register adapter**: Update `adapters/delegate.py`
5. **Test thoroughly**: Different device states, edge cases
6. **Update README**: Add to supported integrations list

## Debugging Tips

### Enable Debug Logging

Add to `configuration.yaml`:
```yaml
logger:
  default: warning
  logs:
    custom_components.better_thermostat: debug
```

### Common Issues

1. **TRV not responding**
   - Check adapter selection
   - Verify entity ID
   - Check TRV availability
   - Review diagnostics

2. **Temperature not updating**
   - Verify sensor entity
   - Check sensor state
   - Review temperature filter settings
   - Check event listeners

3. **Window detection not working**
   - Verify window sensor entity
   - Check timeout configuration
   - Review event logs

4. **Calibration not applying**
   - Check TRV supports calibration
   - Verify offset limits
   - Check model quirks
   - Review adapter implementation

### Useful State Inspection

```python
# In developer console or debug
hass.states.get("climate.better_thermostat_example")
hass.states.get("number.better_thermostat_preset_eco")

# Check internal state
entity = hass.data["better_thermostat"]["entry_id"]["climate"]
```

## Contributing

### Before Submitting PR

1. **Run all tests**: `pytest`
2. **Run linters**: `pre-commit run --all-files`
3. **Test in dev environment**: Verify feature works
4. **Update documentation**: If needed
5. **Follow commit conventions**: Clear, descriptive messages
6. **Reference issues**: Link to related issue numbers

### PR Guidelines

- **Title**: Clear, concise description
- **Description**: What, why, how
- **Testing**: What you tested
- **Breaking Changes**: Highlight if any
- **Screenshots**: For UI changes

### Code Review Expectations

- Follows code style guidelines
- Includes tests for new features
- Doesn't break existing tests
- Documentation updated
- No unnecessary changes
- Handles edge cases

## Project-Specific Conventions

### Entity Naming
- Climate entities: `climate.better_thermostat_{name}`
- Sensors: `sensor.better_thermostat_{name}_{sensor_type}`
- Numbers: `number.better_thermostat_preset_{preset_name}`
- Switches: `switch.better_thermostat_{name}_{feature}`

### Logging
- Use module-level logger: `_LOGGER = logging.getLogger(__name__)`
- Log levels:
  - `DEBUG`: Detailed state information
  - `INFO`: Significant events (mode changes, calibration)
  - `WARNING`: Unexpected but handled situations
  - `ERROR`: Errors that affect functionality
  - `EXCEPTION`: Errors with stack traces

### Async/Await
- All HA interactions must be async
- Use `asyncio.create_task()` for background tasks
- Proper exception handling in async functions
- Use `asyncio.Lock()` for shared state

### State Updates
- Always use `self.async_write_ha_state()` to update state
- Batch updates when possible
- Avoid excessive state writes (rate limiting)

## Dependencies & Requirements

### Home Assistant
- **Minimum Version**: 2024.12
- **Tested Version**: 2025.11.3
- **Dependencies**: climate, recorder
- **After Dependencies**: climate, zwave_js

### Python Packages
Development dependencies in `requirements.dev.txt`:
- homeassistant==2026.1.0
- pre-commit==3.8.0
- codespell==2.3.0
- ruff==0.14.10
- yamllint==1.35.1

### Integration Dependencies
No external Python packages required (defined in `manifest.json`).

## File Locations Quick Reference

| Purpose | Location |
|---------|----------|
| Main integration code | `custom_components/better_thermostat/` |
| Climate entity | `custom_components/better_thermostat/climate.py` |
| Configuration flow | `custom_components/better_thermostat/config_flow.py` |
| Constants | `custom_components/better_thermostat/utils/const.py` |
| PID algorithm | `custom_components/better_thermostat/utils/calibration/pid.py` |
| MPC algorithm | `custom_components/better_thermostat/utils/calibration/mpc.py` |
| TPI algorithm | `custom_components/better_thermostat/utils/calibration/tpi.py` |
| Adapters | `custom_components/better_thermostat/adapters/` |
| Model quirks | `custom_components/better_thermostat/model_fixes/` |
| Event handlers | `custom_components/better_thermostat/events/` |
| Tests | `tests/` |
| Dev config | `.devcontainer/` |
| Documentation | `docs/` |
| Blueprints | `blueprints/` |

## Resources

### Official Documentation
- Website: https://better-thermostat.org/
- GitHub: https://github.com/KartoffelToby/better_thermostat
- Issues: https://github.com/KartoffelToby/better_thermostat/issues
- Discussions: https://github.com/KartoffelToby/better_thermostat/discussions
- Discord: https://discord.gg/9BUegWTG3K

### Home Assistant Developer Docs
- Integration Development: https://developers.home-assistant.io/
- Climate Platform: https://developers.home-assistant.io/docs/core/platform/climate
- Config Flow: https://developers.home-assistant.io/docs/config_entries_config_flow_handler

### Companion Projects
- UI Card: https://github.com/KartoffelToby/better-thermostat-ui-card

## Key Insights for AI Development

### Critical Files to Understand
1. **climate.py** (700+ lines): Core entity, main logic, state management
2. **utils/const.py**: All constants, schemas, enums
3. **calibration.py**: Default calibration algorithm
4. **utils/calibration/*.py**: Advanced algorithms
5. **adapters/delegate.py**: Adapter selection logic

### Common Pitfalls
1. **Async Context**: Always use async/await in HA context
2. **State Updates**: Must call `async_write_ha_state()` after changes
3. **Entity IDs**: Validate entity exists before use
4. **Offset Limits**: Check min/max before setting calibration
5. **Restore State**: Handle None gracefully when no previous state

### Testing Strategy
1. Unit tests for pure functions (helpers, calculations)
2. Integration tests for HA interactions
3. Mock hass, climate entities, sensors
4. Test edge cases: None, unavailable, unknown states
5. Test algorithm convergence and stability

### Performance Considerations
1. Temperature filtering reduces noise but adds latency
2. Calibration updates should be rate-limited
3. Avoid synchronous I/O in async functions
4. Use `async_track_time_interval` for periodic tasks
5. Minimize state writes to reduce database load

### When Making Changes
- **Breaking Changes**: Bump major version, add migration
- **New Features**: Add tests, update docs, config flow
- **Bug Fixes**: Add regression test
- **Refactoring**: Ensure tests still pass
- **Dependencies**: Update manifest.json and requirements

## Support & Community

- **Questions**: Use GitHub Discussions
- **Bugs**: Create GitHub Issue with bug template
- **Features**: Create GitHub Issue with feature template
- **Pull Requests**: Follow CONTRIBUTING.md
- **Chat**: Join Discord server

---

**Last Updated**: 2026-02-14
**For**: Better Thermostat v1.8.0-beta-11
**Maintained By**: Community & @kartoffeltoby
