# Factory Sim OPC UA Food Plant Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **Food plant (OPC UA)**
simulator (`opcua-food-plant`), which is [Part 1, Factory Sim OPC UA Food Plant](https://marketplace.fuuz.com/apps/factory-sim-opc-ua-food-plant) and runs in Docker on your own computer.

A fluid-milk dairy on OPC UA: silos, an HTST pasteurizer (a food-safety CCP), a PackML filling line with an MES interface (order download handshake, andon light, good count, heartbeat), CIP, refrigeration, utilities. 189 tags. The everyday OPC UA plant: subscriptions, OEE, label printing off the filler, MES order download. Bootcamp courses 1, 4 and 11, and the MES developer course.

The package adds 1 device, 11 device subscriptions, 3 data flows and 1 screen to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim OPC UA Food Plant](https://marketplace.fuuz.com/apps/factory-sim-opc-ua-food-plant): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim OPC UA Food Plant@1.3.2.fuuz](Plant%20Sim%20OPC%20UA%20Food%20Plant@1.3.2.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **Food Plant Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: simsFoodPlantOpcua
- Screens: Plant Sim Food Plant Dashboard
- Routes: Food Plant Dashboard
- Data flows: simsDeviceDashboard, simsNativeSeed, simsFoodPlantOpcuaLive
- Roles: Plant Simulators
- Device subscriptions: 11

Version 1.3.2. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
