<div align="center">
  <img src="./assets/banner.svg" alt="Highway SOS banner" width="100%">
</div>

# Highway SOS: Emergency Response System on Highways

> When a crash happens on a highway, every minute counts. This project detects an accident from a sensor unit, sends its GPS location to the cloud, alerts people through an Android app and assigns the nearest ambulance and hospital.

![Java](https://img.shields.io/badge/Java-Android-35aadd?style=flat-square) ![Firebase](https://img.shields.io/badge/Firebase-Realtime%20DB%20%2B%20FCM-2b6fd6?style=flat-square) ![Python](https://img.shields.io/badge/Python-bridge%20%2B%20notebooks-0d1b3e?style=flat-square) ![Arduino](https://img.shields.io/badge/Arduino-sensor%20unit-35aadd?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-2b6fd6?style=flat-square)

## How it works

```
Sensor unit (Arduino + GPS)
        |  serial
        v
Python bridge (server.py)  --->  Firebase Realtime Database
                                      |             |
                                      v             v
                          Android app (user + admin)   Notebooks: ambulance
                          push alerts, map, route      assignment, nearest hospital
```

1. **Detect.** The sensor unit (`Accdent Detection/HACKATHON_AISSMS.ino`) reports the accident and the GPS position over a serial link.
2. **Relay.** `Accdent Detection/server.py` reads the serial data and writes the latest location and an accident log to Firebase.
3. **Alert.** The Android app (Java) reads the accident location from Firebase, shows it on a map, fetches a route and receives push notifications through Firebase Cloud Messaging. There are separate user and admin screens.
4. **Dispatch.** The notebooks in `server/` assign an ambulance, find the nearest hospital and release the ambulance again once the job is done.

## What is in this repo

| Path | What it holds |
|---|---|
| `app/` | Android app in Java: user and admin screens, accident location fetcher, route fetcher, Firebase messaging service |
| `Accdent Detection/` | Arduino sketch for the sensor unit and the Python serial-to-Firebase bridge |
| `server/` | Notebooks for ambulance assignment, nearest hospital search and unassigning, plus the dataset they use |

## Run it yourself

You will need your own Firebase project. Do not commit keys or service-account files.

1. Create a Firebase project with Realtime Database and Cloud Messaging, then add your own `google-services.json` to `app/`.
2. Open the project in Android Studio and run the `app` module.
3. Flash the sketch in `Accdent Detection/` to the sensor board.
4. Install the bridge dependencies and start it with your serial port and Firebase service-account file set locally:
```bash
pip install pyserial firebase-admin
python "Accdent Detection/server.py"
```
5. Open the notebooks in `server/` with Jupyter to try ambulance assignment and nearest-hospital search.

## Team

Built by [Rounak Sondawale](https://github.com/Rounaksondawale), [ppattewar17](https://github.com/ppattewar17) and [Aditya01543](https://github.com/Aditya01543).

## License

MIT, see [LICENSE](./LICENSE).
