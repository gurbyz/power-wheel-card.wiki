You could have run into an issue with a custom card. Please be sure to have followed these steps **before** you submit an issue report. It can save you and me a lot of time.

### Check if you use the latest version of the card
Because the cards are improving version by version your issue maybe has been solved already in a next version of the card. You can check the latest version [here](https://github.com/gurbyz/custom-cards-lovelace/releases). You can check which version you are using in a couple of ways:
- By looking into the first few lines of the code.
- By using the [custom_updater](https://github.com/custom-components/custom_updater) custom component (for advanced users).
- By enabling the debug mode and look in the dev console of your browser. You can enable the debug mode by supplying an extra parameter to the config of the card: `debug: true`.

### Check if you don't use a old cached version of the card
Nb. Refreshing your browser is not enough! Nb. Refreshing Lovelace (button in upper right corner) is not enough! After each change in the code of the card you have to perform an action to tell the browser to skip the cached version of the card. This is needed e.g. if you copy a new version of the code into the `.js` file. But it's also needed if you make custom changes. And don't forget to do it when you recover a previous version of your HA. In all cases you could end up using an old cached version of the card.
What to do to skip the cache?
1. Update your `ui-lovelace.yaml` where it imports the card in the top of this file. Look for the `?v=<number>` part. Increase the number by one.
2. Refresh your browser (usually by pressing F5).
3. Refresh Lovelace by clicking `Refresh` in the menu in the upper right corner of HA.