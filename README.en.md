# Navigation and Screen Mirroring for Electric Motorcycles

[简体中文](README.md) · **English**　|　[Get the app](https://oou.net/en/downloads) · [Hardware SDK docs](https://oou.net/en/docs/hardware) · [Contact us](https://oou.net/en/contact)

Pick a destination on your phone and follow the route, upcoming turns and remaining distance on your dash. The **Infinite Ride app** plans the route and renders the map. The **Hardware SDK** runs in the instrument cluster’s existing firmware, so manufacturers can keep their own dashboard design and choose how much space to give the map, speed and battery level.

[![The Infinite Ride app and dashboard both show a right turn in 10 metres](assets/navigation.jpg)](https://oou.net/en)

**[Watch the 16-second demo ↗](https://oou.net/en)**　See the dashboard send vehicle data to the app, then follow the same route across seven dashboard layouts. The route and vehicle readings are simulated.

## What riders see on the dash

| Display mode | What appears on the dash | Hardware and software requirements |
| --- | --- | --- |
| [Map projection](https://oou.net/en/docs/navigation-projection) | A moving map with the current position and route. Speed and battery level can stay visible alongside it. | The cluster decodes video from the phone, preferably over Wi-Fi. Bluetooth video must be enabled for the model and supported by both devices. |
| [Turn-by-turn guidance (HUD)](https://oou.net/en/docs/navigation) | A cue such as “Turn right onto Hubin Road in 280 m.” | The cluster receives directions, distances and road names over Bluetooth or Wi-Fi and draws the cues locally. No video decoder is needed. |
| [Screen mirroring](https://oou.net/en/docs/screen-projection) | Content the rider chooses to share from the phone screen. | The cluster needs a video decoder, and the rider must allow screen capture. Background screen broadcasting on iOS requires Wi-Fi. |

<p align="center">
  <img src="assets/instrument-alpine-day.png" width="49%" alt="Alpine day layout with the next turn at the top right">
  <img src="assets/instrument-ring-night.png" width="49%" alt="Lightwave night layout with the next turn beside the circular speedometer">
</p>

Alpine places the next turn in the top right corner. Lightwave puts it beside the speedometer. Both LVGL dashboards use the same simulated data, with the layout controlled by the cluster.

Turn cues can stay visible alongside the projected map. End navigation before switching to screen mirroring. The phone blocks sharing of protected content.

## The Infinite Ride app

Available for Android and iOS with English and Chinese interfaces. Riders can manage their vehicles, start navigation and review past trips in one app.

<p align="center">
  <img src="assets/app-home-day.webp" width="27%" alt="Day view with battery level, estimated range and odometer">
  &nbsp;
  <img src="assets/app-navigation-day.webp" width="27%" alt="Simulated navigation on the phone">
  &nbsp;
  <img src="assets/app-dial-night.webp" width="27%" alt="Night view with lock, horn and navigation controls">
</p>

- **Vehicle status and controls**　Check battery level, estimated range, mileage and vehicle alerts. On compatible models, riders can lock or unlock the bike, sound the horn to find it or open the underseat compartment. Models with Bluetooth Low Energy (BLE) proximity unlock let riders calibrate the unlock distance.
- **Routes and alerts**　Pick a destination and set route preferences before the ride, then follow the map or turn cues on the dash. Riders can opt in to notification sharing on supported displays. Call and media controls depend on phone permissions and vehicle integration.
- **Ride history**　Review the route, distance and duration recorded using the phone’s location during navigation.

[Explore the app](https://oou.net/en/app) · [Get the app](https://oou.net/en/downloads)

## Integrating the Hardware SDK

The Hardware SDK provides a **C99 API** for connections, pairing, authentication, messaging and video negotiation. Manufacturers keep their existing wireless drivers, dashboard UI and vehicle controller. The cluster reports vehicle data to the app. When a rider sends a command, the controller executes it and the cluster reports the outcome.

| Product goal | Suggested connection | Implementation |
| --- | --- | --- |
| Turn cues and vehicle data on a compact display | [Bluetooth only](https://oou.net/en/docs/bluetooth-only) | Send data over GATT and draw the arrow, distance and road name on the cluster. |
| A projected map or mirrored phone screen on a colour display | [Wi-Fi only](https://oou.net/en/docs/wifi-only) | Integrate an H.264 or MJPEG decoder and negotiate the frame size and frame rate with the phone. |
| Bluetooth vehicle controls and proximity unlock during projection | [Bluetooth + Wi-Fi](https://oou.net/en/docs/dual-channel) | Prefer Bluetooth for commands and Wi-Fi for video. Proximity unlock uses BLE. |

Optional features include [vehicle data and fault reporting](https://oou.net/en/docs/vehicle-state), [spoken directions](https://oou.net/en/docs/audio), [dashboard themes](https://oou.net/en/docs/instrument) and [over-the-air firmware updates](https://oou.net/en/docs/ota). Check the [feature matrix](https://oou.net/en/docs/capabilities) for model licensing, board drivers and phone requirements.

### Where to start

- **Integrating existing firmware**　Follow the [integration guide](https://oou.net/en/docs/start-here) to connect the kit’s `examples/device` to your communication, storage and display drivers. After [pairing the phone](https://oou.net/en/docs/quick-start), switch the app to night mode and check that the dash changes theme.
- **Evaluating a development board**　The [open-source ESP32-P4 reference application](https://github.com/oounet/moto-esp32p4-example/blob/main/README.en.md) demonstrates Wi-Fi pairing, video reception, HUD rendering and dashboard layouts. It uses simulated vehicle data.
- **Building a branded app**　Use the separate [APP SDK](https://oou.net/en/app-sdk) for mobile integration. Projects using the Infinite Ride app need only the Hardware SDK on the cluster.

## Request a development kit

The Hardware SDK ships as a static library for your platform, with public headers, examples and documentation. Device licences are supplied separately. This repository contains the product overview and demo images. The SDK core is proprietary.

**[Contact our team](https://oou.net/en/contact)** or email **[bd@oou.net](mailto:bd@oou.net)**. Include your processor, operating system, compiler, display resolution, wireless interfaces, video decoding capabilities and the features you want to support so we can assess your hardware.
