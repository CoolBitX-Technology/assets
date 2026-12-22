# CoolWallet DApp logos

Logos for the DApp list shown on the CoolWallet App's Explore page (popular DApps and the DApp search list).
The DApp list's `logo_url` should point to a file in this folder, not to a third-party site:
third-party logo URLs have repeatedly broken (files moved, signed image-proxy URLs expired, domains shut down),
and the App then shows an empty icon.

This folder is CoolWallet's own and is not part of the upstream `trustwallet/assets` tree,
so upstream syncs never change or delete these files.

## Rules

- File name: the host of the DApp's `dapp_url`, without a leading `www.`, plus `.png`
  (for example `https://app.uniswap.org` → `app.uniswap.org.png`).
- Format: PNG, 256×256, square. SVG is not supported by the App's image loader.
- URL to put in the DApp list:

  ```
  https://raw.githubusercontent.com/CoolBitX-Technology/assets/refs/heads/master/coolwallet/dapps/<file name>
  ```

- To change a logo, replace the file with the same name; the DApp list does not need to change.
  Renaming or deleting a file breaks the logo in the App.
