# Privacy Policy -- Kite OI Overlay (Fyers Data)

**Last updated:** November 30, 2026

## 1. About this extension

Kite OI Overlay is a Chrome extension that displays a strike-wise
options open-interest (OI) panel on the Zerodha Kite website. It
retrieves options-chain market data using the user's own Fyers API
application and Fyers authentication.

This is an independent utility and is not affiliated with, endorsed by,
or officially connected to Zerodha or Fyers.

## 2. Information accessed

The extension accesses or handles the following information to provide
its functionality:

-   The current Kite chart URL, to identify the selected underlying
    index when automatic detection is enabled.
-   Options-chain market data retrieved from Fyers, including strike
    prices, Call and Put open interest, open-interest change, last
    traded prices, expiry information, spot price and related market
    indicators.
-   Fyers API application credentials entered by the user (App ID and
    Secret).
-   The Fyers access token and token date generated during the Fyers
    authentication flow.
-   Extension preferences, such as selected index, expiry, refresh
    interval, display layout, opacity and OI comparison window.

The extension does not read Zerodha account holdings, positions or
orders as part of the inspected implementation.

## 3. How information is used

The selected index and preferences are used to request the relevant
options-chain data from Fyers and display it in the overlay. The access
token is used to authenticate requests to the Fyers API. The extension
stores OI snapshots and history locally to calculate changes over
selected time windows.

## 4. Storage

The extension uses Chrome local storage to save settings, the Fyers API
credentials entered by the user, the access token and date, status
information, options-chain snapshots and OI history. This information is
stored in the user's browser profile.

## 5. Data transmission and third parties

The extension sends API requests to Fyers services at `api-t1.fyers.in`
to authenticate the user and retrieve options-chain data. These requests
include the information required by Fyers to authenticate and fulfil the
API request, such as the App ID and access token.

The extension does not send this information to a server operated by the
extension developer. The extension does not include advertising or
analytics services.

Fyers processes information received through its API according to its
own terms and privacy practices.

## 6. Permissions

-   `storage`: saves extension settings, credentials, tokens, snapshots
    and OI history locally.
-   `alarms`: schedules periodic refresh checks.
-   `identity`: runs the Fyers OAuth authentication flow.
-   `browsingData`: clears Fyers-related cookies and local storage when
    the user chooses to log out.
-   `https://api-t1.fyers.in/*`: connects to Fyers API services.
-   `https://kite.zerodha.com/*`: runs the overlay on the Kite website
    and detects the selected index from the chart URL.

## 7. Data retention and control

The user can change or remove saved settings and can use the extension's
logout function to remove the stored Fyers token, token date, current
snapshot and OI history. Uninstalling the extension removes its Chrome
extension storage according to Chrome's storage behavior. Logging out
also attempts to clear cookies and local storage for the specified Fyers
domains.

## 8. Security

The extension stores its settings and authentication material in Chrome
local storage in the user's browser profile. Users should protect their
browser profile and Fyers account credentials. Do not share the
extension's stored credentials or access token.

## 9. Changes to this policy

This policy will be updated if the extension's functionality or data
practices change.

## 10. Contact

For privacy questions, contact the publisher using the contact email
shown on the Chrome Web Store listing.
