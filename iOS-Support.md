# iOS Support

Welcome to the iOS Support Page.  This app is designed to be simple and intuitive, but if you need assistance, you’re in the right place.

## Data Protection and Privacy
Your privacy is our priority.
- The app does not collect any usage data or personal information.
- The only data stored on your device is the name and URL of the systems you connect to.
- No data is shared externally or stored in the cloud.

## How does it work
MoSKito Monitoring App is a Companion App for the MoSKito Control Project, part of the open-source MoSKito ecosystem

### Getting Started
1. You need a running **MoSKito Control **instance to use the app.
2. Explore these resources to set up your environment:

- [MoSKito-Control GitHub Project](https://github.com/anotheria/moskito-control)
- [MoSKito GitHub Project](https://github.com/anotheria/moskito)
- [MoSKito Homepage](https://www.moskito.org)

### Try the Demo instance

If you don’t have your own instance yet, connect to our demo system:
- **Demo App:** [Burgershop Demo](https://burgershop-munich.demo.moskito.org/burgershop/)
- **Demo MoSKito-Control:** [MoSKito Control Instance](https://burgershop-control.demo.moskito.org/control/main)

### Run MoSKito-Control Locally

To run **MoSKito Control** via Docker:
```
docker run -d -p8999:8999 -p8008:8009  -v `pwd`/moskito-control-configuration:/app/moskito-control/moskito-control-configuration anotheria/moskito-control:nightly
```

Refer to burgershop documentation for details on the configuration.

## Adding Systems
![Simulator Screenshot - iPhone 16 Pro Max - 2025-01-16 at 23 16 57](https://github.com/user-attachments/assets/ad0a458d-b445-446e-a919-211aaea777ab)

### Steps to Add a New System
1. Open **Settings**.
2. Tap **Add System**.
3. Enter a **Name** (anything you like).
4. Enter the **URL** of your MoSKito-Control REST API.
- The URL must end with /api/v2.
- Example:

```
https://burgershop-control.demo.moskito.org/api/v2
```

## 🛠️ Troubleshooting 
Encounter any issues? We’re here to help!
- Report bugs or ask questions by opening an issue on [GitHub](https://github.com/anotheria/moskito-app/issues).

## 📩 Need More Help?

If you need further assistance, feel free to reach out via our GitHub page or visit the [MoSKito Homepage](https://www.moskito.org/) for more information.
