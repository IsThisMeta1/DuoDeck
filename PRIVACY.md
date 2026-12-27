# DuoDeck Privacy Policy

Last updated: December 27, 2026

This policy covers DuoDeck for iPhone and iPad and DuoMacHost for Mac.

## The short version

DuoDeck has no accounts, ads, analytics or tracking, and we run no server that receives your data. We don't collect anything.

## How your data travels

Your screen, sound, typing and clicks travel encrypted between your device and your own Mac, over your local network or your own Tailscale network. We never see them.

So DuoDeck can find your Mac, DuoMacHost announces its name on your local network. While Tailscale is on, it also announces the Mac's Tailscale address, so the setup guide can check it. Only devices allowed on your Tailscale network can use that address.

If you use Control Deck, your Mac also sends your device the names and icons of its apps, which apps are open, the names of your Shortcuts, and its volume and mute settings, so the buttons can show them. Your Mac also tells your device whether Accessibility and Screen Recording are on.

## What is stored on your devices

- **On your iPhone or iPad:** your Macs' names and addresses, pairing keys and settings. Pairing keys are kept in the Keychain.
- **Your Mac password, only if you set up Touch ID or Face ID unlock:** it's kept in that device's Keychain behind Touch ID or Face ID, and sent encrypted to your paired Mac when you unlock it.
- **Control Deck:** your buttons, any text you give them, any photos you choose for them, and your Mac's app and Shortcut names and app icons are kept on your iPhone or iPad.
- **On your Mac:** the list of paired devices and DuoMacHost's settings.

## Permissions

- **Local network:** to find and connect to your Mac.
- **Camera:** to read the pairing QR code. No photos or video are saved.
- **Microphone:** only while Auto Fine-Tune runs, to hear test chirps from your Mac and your device. Nothing it hears is saved or sent.
- **Motion:** if you choose a foil look, the way you tilt your device moves the shine. It's used in the moment and never saved or sent.
- **System audio on the Mac:** to play your Mac's sound on both devices in sync.
- **Touch ID or Face ID:** to protect a saved Mac password.
- **Screen Recording and Accessibility on the Mac:** to show your screen and to type and click for you.

## Purchases

Apple handles the 7-day trial and the one-time unlock. We never see your name, Apple Account or payment details. Apple gives us sales reports, which don't identify you. DuoDeck asks the App Store on your device whether you've started the trial or bought the unlock, and the app doesn't send us the answer.

## Mac updates

About once a day, DuoMacHost asks GitHub whether there's a new version, and downloads it if there is. Like any download, GitHub can see your IP address and which version of DuoMacHost is asking. Nothing about you or your Mac is added. If you turn off **Update Automatically** in DuoMacHost's menu, it still checks, but asks before installing anything.

## Keeping and deleting data

Data stays on your devices until you remove it.

- **iPhone or iPad:** open Settings → Privacy → Forget All Macs in DuoDeck. Do this before deleting the app, because iOS can keep Keychain items after an app is removed. Deleting the app removes your Control Deck buttons and photos.
- **Mac:** use Revoke in DuoMacHost to remove a paired device.

## Other services

Tailscale, Apple's Shortcuts and App Store, and GitHub, which hosts this page and the Mac app, are separate services with their own privacy policies. Diagnostic reports stay on your device unless you share one.

## Questions

[Open an issue](https://github.com/IsThisMeta1/DuoDeck/issues/new). Issues are public, so please don't include private information.
