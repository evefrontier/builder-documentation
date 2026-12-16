# EVE Vault Browser Extension

Install the EVE Vault browser extension to use the vault from Chrome or Firefox. There is also a [web app](https://evevault.evefrontier.com/), which needs no installation.

## Download

Download the latest version for your browser:

- **Chrome:** [eve-vault-chrome.zip](https://github.com/evefrontier/evevault/releases/latest/download/eve-vault-chrome.zip)
- **Firefox:** [eve-vault-firefox.zip](https://github.com/evefrontier/evevault/releases/latest/download/eve-vault-firefox.zip)

Every version is on the [releases page](https://github.com/evefrontier/evevault/releases).

## Installation (Chrome)

1. **Unzip** the downloaded file to a folder on your computer (e.g. `evevault-extension`).
2. Open Chrome and go to **chrome://extensions/**.
3. Turn on **Developer mode** (toggle in the top-right).
4. Click **Load unpacked**.
5. Select the folder where you unzipped the extension.
6. The EVE Vault extension will appear in your extensions list and in the Chrome toolbar.

Keep the folder: Chrome loads the extension from it. An extension installed this way doesn't update itself. To update, download the new version, replace the folder's contents, and click the reload button on the extension's card in **chrome://extensions/**.

## Installation (Firefox)

1. Open Firefox and go to **about:debugging#/runtime/this-firefox**.
2. Click **Load Temporary Add-on…**.
3. Select the downloaded zip file.

Firefox removes temporary add-ons when it closes, so you load it again the next time.

## Sign in

After installing, open the extension and sign in with your EVE Frontier account:

### 1. Create a 6-digit PIN

When you open the extension for the first time, you’ll be asked to create a **6-digit PIN**. This PIN is used to unlock the vault on this device.

![Create PIN](./images/create-pin.png)

### 2. Open the sign-in flow

On the sign-in screen, select the server you play on. For the live game, that's **Stillness**. Click **Login**. This opens the EVE Frontier sign-in flow.

![Sign in](./images/sign-in.png)

### 3. Sign in with your Frontier credentials

Use your **Frontier credentials** (for your selected server) to sign in. Enter your email and password when prompted.

### 4. Use the dashboard

After signing in successfully, you’ll see the **EVE Vault dashboard**, where you can manage your wallet and transactions.


![Dashboard](./images/dashboard.png)

---

For source code and more releases, see the [evevault repository](https://github.com/evefrontier/evevault).
