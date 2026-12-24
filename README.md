# DuoDeck

Your Mac, but it fits in a coffee shop.

DuoDeck streams your Mac to your iPhone or iPad, with sound, touch, keyboard and mouse. On a folding iPhone, **Performative Mode** turns the lower half into a Mac keyboard and trackpad. You know what you're doing.

It comes in two halves: **DuoDeck** on your iPhone or iPad, and **DuoMacHost** on your Mac.

## Get the Mac app

**[Download DuoMacHost](https://github.com/IsThisMeta1/DuoDeck/releases/latest/download/DuoMacHost.zip)** (Apple silicon and Intel)

1. Double-click **DuoMacHost** in Downloads. If you see a zip file, double-click that first.
2. Your Mac will ask if you're sure, because it came from the internet. You are. Click **Open**.
3. Click **Move to Applications**. It moves itself and reopens.

Apple has checked and notarized it. This page is the only official place to download it. If you find it somewhere else, that's not us.

The iPhone and iPad app is still in private testing, so for now the Mac app is only useful if you've been invited. Patience is a feature.

You'll need macOS 15 or later.

## Set it up

DuoMacHost opens a window with three steps, and ticks each one off as you go:

1. **Accessibility**, so your phone can click and type on your Mac. Click the button, then turn on the DuoMacHost switch.
2. **Screen Recording**, so your phone can show your Mac's screen. If your Mac says **Quit & Reopen**, click it. Only want Control Deck? You can skip this one.
3. **Your iPhone or iPad:** open DuoDeck and scan the code. That's it.

After that, DuoMacHost lives in your menu bar.

Both devices need to be on the same network. To connect from elsewhere, install [Tailscale](https://tailscale.com/download) on both.

## Something's broken

- **Your Mac doesn't show up:** check that DuoMacHost is running, both devices are on the same Wi-Fi, and DuoDeck is allowed under iOS Settings → Privacy & Security → Local Network.
- **Black screen:** check Screen Recording under System Settings → Privacy & Security, then reopen DuoMacHost.
- **It keeps asking for Screen Recording:** this can happen if you had an earlier test version. Quit DuoMacHost, open Terminal, run the two lines below, then open DuoMacHost and allow both permissions again.
  ```
  tccutil reset ScreenCapture com.charlestrejo.duodeck.host
  tccutil reset Accessibility com.charlestrejo.duodeck.host
  ```
- **You can see but not click:** check Accessibility in the same place.
- **It's blurry or slow:** move closer to your router. We've all been there.

Still stuck? [Open an issue](../../issues/new). Issues are public, so please leave out passwords, addresses and anything private.

## Privacy

No accounts, no ads, no tracking. Read the [privacy policy](PRIVACY.md).

---

Mac, macOS, iPhone and iPad are trademarks of Apple Inc. DuoDeck isn't affiliated with or endorsed by Apple.
