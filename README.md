# SONOFF R5 – eWeLink Remote Gateway (MQTT)

A Home Assistant automation blueprint for the **SONOFF R5 six-button remote**, using the **eWeLink-Remote Gateway** app and MQTT.

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2F3jam3%2FSONOFF-R5-eWeLink-Remote-Blueprint%2Fblob%2Fmain%2Fsonoff_r5_ewelink_mqtt.yaml)

## Features

- Supports all six buttons on the SONOFF R5.
- Supports **Single Click**, **Double Click** and **Long Click** actions.
- 18 independent action inputs (six buttons × three click types).
- Assign Home Assistant actions to each button interaction.
- Select the R5 device through the MQTT device selector.
- Supports four automation modes: `single`, `restart`, `queued` and `parallel`.

## Requirements

- Home Assistant with the MQTT integration configured.
- A working MQTT broker.
- The **eWeLink-Remote Gateway** app installed and running.
- Bluetooth passive scanning enabled in Home Assistant.
- SONOFF R5 paired with the eWeLink-Remote Gateway and discovered through MQTT.

## Installing the eWeLink-Remote Gateway App

The eWeLink-Remote Gateway app is available from the **iHost Open Source Project** repository.

### 1. Add the repository

In Home Assistant:

1. Go to **Settings → Apps → App Store**.
2. Open the three-dot menu (⋮) in the upper-right corner.
3. Select **Repositories**.
4. Add the following repository URL:

   `https://github.com/iHost-Open-Source-Project/hassio-ihost-addon`

5. Confirm by clicking **Add**.

### 2. Install the app

1. Return to the **App Store**.
2. Search for **eWeLink-Remote Gateway**.
3. Select the app published under **iHost Open Source Project**.
4. Click **Install** and wait for the installation to complete.

**Important:** Install **eWeLink-Remote Gateway**, not **eWeLink Smart Home**. These are two separate apps with different purposes.

Repository: [iHost-Open-Source-Project/hassio-ihost-addon](https://github.com/iHost-Open-Source-Project/hassio-ihost-addon)

### 3. Enable Bluetooth passive scanning

Bluetooth passive scanning must be enabled in Home Assistant for the eWeLink-Remote Gateway to detect and communicate with R5 devices.

Check the Bluetooth adapter configuration and make sure its scanning mode is set to **Passive**.

### 4. Configure and start the app

Configure the eWeLink-Remote Gateway app to use your MQTT broker, then start the app.

Make sure the Home Assistant MQTT integration is connected to the same broker.

### 5. Pair the SONOFF R5

Pair your R5 with the eWeLink-Remote Gateway.

Once paired and discovered through MQTT, the R5 should appear as a device in the Home Assistant MQTT integration.

## Installing the Blueprint

1. Click the **Import Blueprint** button at the top of this page.
2. Home Assistant will open the blueprint import page.
3. Confirm the import.

Alternatively, download `sonoff_r5_ewelink_mqtt.yaml` and place it in your Home Assistant `blueprints/automation/` directory.

## Using the Blueprint

1. Create a new automation.
2. Select the imported **Sonoff eWeLink-Remote Gateway (Add-On MQTT)** blueprint.
3. Select your SONOFF R5 device.
4. Assign the desired Home Assistant actions to the available button interactions.
5. Save the automation.

Each of the six buttons has three independent action slots:

- Single Click
- Double Click
- Long Click

You can leave any action slot empty if you do not need it.

## Automation Modes

The blueprint supports all four standard Home Assistant automation modes:

- **Queued** – actions are executed in the order they are triggered.
- **Single** – ignores new triggers while the automation is running.
- **Restart** – stops the current run and starts again.
- **Parallel** – allows multiple runs to execute simultaneously.

The default mode is `queued`.

## Author

Created by [@3jam3](https://github.com/3jam3).
