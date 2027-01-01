# NyumbaSync Mobile

The React Native and Expo client for NyumbaSync. A tenant can review a lease, check payments and request a repair. A landlord can manage units, track tenants and follow the same repair from the other side.

[Explore NyumbaSync](https://nyumbasync.co.ke/) · [Product case study](https://mokuavincent.co.ke/work/nyumbasync/) · [Backend and API setup](https://github.com/Vinniemoks/nyumbasync_backend)

## One repair, two views

A tenant reports a leaking tap in unit D4. The property team assigns the job, then the tenant gets an update when the repair is closed. These illustrations from the product site show the two stages.

<p align="center">
  <img src="https://mokuavincent.co.ke/assets/img/nyumba-m1.webp" width="32%" alt="A tenant reports a leaking tap in unit D4">
  <img src="https://mokuavincent.co.ke/assets/img/nyumba-m2.webp" width="32%" alt="The repair is closed and the tenant is notified">
</p>

Compare the [tenant maintenance screen](src/screens/Tenant/MaintenanceScreen.js) with the [landlord maintenance screen](src/screens/Landlord/MaintenanceScreen.js). For the rent workflow, follow [payments](src/screens/Tenant/PaymentsScreen.js) through the [receipt service](src/services/receiptService.js) to [receipt history](src/screens/Shared/ReceiptHistoryScreen.js).

## Start a local build

Use a Node.js version compatible with Expo SDK 54, npm and a native development environment. Android builds need the Android SDK and an emulator or connected device. Local iOS builds need macOS and Xcode.

```sh
git clone https://github.com/Vinniemoks/NyumbaSyncMobile.git
cd NyumbaSyncMobile
npm install
cp .env.example .env
```

Start the [backend](https://github.com/Vinniemoks/nyumbasync_backend) on port 3001. Set the two public endpoints in `.env` **before launching the app**. The [configuration](src/config/apiConfig.js) can fall back to the hosted service when no override is set.

| Device | `EXPO_PUBLIC_API_URL` | `EXPO_PUBLIC_SOCKET_URL` |
| --- | --- | --- |
| Android Studio emulator | `http://10.0.2.2:3001/api` | `ws://10.0.2.2:3001` |
| iOS Simulator | `http://localhost:3001/api` | `ws://localhost:3001` |

On a physical phone, use the development computer’s reachable LAN address in both values. Keep credentials out of `EXPO_PUBLIC_` variables.

Run `npm run android` or `npm run ios` to build and launch the native client. Use `npm start` for the Expo development server with an installed development build. Use `npm run web` for a browser preview.

## How the client works

- [Navigation](src/navigation/) separates tenant, landlord, property manager, agent, vendor and admin screens.
- [AuthContext](src/context/AuthContext.js) restores the session through the [secure storage helper](src/utils/secureStorage.js). The [Axios client](src/services/api.js) attaches the token and handles refresh.
- [WebSocket service](src/services/websocket.js) and [notifications](src/services/notifications.js) handle updates. See the [theme guide](docs/THEME_GUIDE.md) for the interface.

## Verify a change

With test accounts in a development database, create a maintenance request as a tenant. Confirm the matching property appears in the landlord view, update the request and check the tenant’s status after reopening the app. Record the device, OS and build profile with the result.

## Build profiles

[EAS configuration](eas.json) defines `development`, `preview` and `production`. For an internal build, use `eas build --platform android --profile preview` or `eas build --platform ios --profile preview` with an authorised Expo account. Check the target API and signing configuration before a release. Store submission is a separate step.
