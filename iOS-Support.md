# iOS Support

Welcome to the iOS Support Page. The app is fairly simple, so this page will be short. 

## Data Protection and Privacy
First things first, the app does not collect any usage information or any personal information. The only information we store, we store on the device and it is the URL and Name of the Systems you want to connect to. 

## How does it work
MoSKito Monitoring App is a Companion App for the MoSKito Control Project, part of the MoSKito Open-Source Project. In order to use the app, you will need a running MoSKito Control Instance. Check out following links for more details:
- [MoSKito-Control GitHub Project](https://github.com/anotheria/moskito-control)
- [MoSKito GitHub Project](https://github.com/anotheria/moskito)
- [MoSKito Homepage] (https://www.moskito.org)

If you don't have a running MoSKito Control instance yet, you can connect to the [Burgershop Demo](https://burgershop-munich.demo.moskito.org/burgershop/) and it's [MoSKito Control Instance](https://burgershop-control.demo.moskito.org/control/main)

If you want to try install a MoSKito Control instance locally, run
```
docker run -d -p8999:8999 -p8008:8009  -v `pwd`/moskito-control-configuration:/app/moskito-control/moskito-control-configuration anotheria/moskito-control:nightly
```

Refer to burgershop documentation for details on the configuration.

## Entering the systems
![Simulator Screenshot - iPhone 16 Pro Max - 2025-01-16 at 23 16 57](https://github.com/user-attachments/assets/ad0a458d-b445-446e-a919-211aaea777ab)


When adding a new system you will be asked for a name and an url. The name can be anything you want, the url is the url of your moskito-control server's REST API. Be sure to end it with /api/v2. For example the demo URL is 
```
https://burgershop-control.demo.moskito.org/api/v2
```

## Troubleshooting 
If you encounter any problems feel free to open an issue [here on GitHub](https://github.com/anotheria/moskito-app/issues) 

