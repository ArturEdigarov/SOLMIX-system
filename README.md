# SOLMIX · cocktail machine software

Software for a real cocktail machine: a guest scans a QR code, picks a recipe, and nine pumps pour the drink. Built for a client and used at an event with 250 guests.

**[Phone web app](https://solmix-bar.vercel.app)** · [Case study](https://artur-yediharov.vercel.app)

![The machine and its interface](docs/mockup-machine.webp)

## How it works
1. The guest picks or mixes a drink on the touch screen or on the phone web app.
2. The phone encodes all nine pump values into a CODE128 barcode; a USB scanner on the machine reads it. No Wi-Fi, no pairing, no server.
3. The Go controller turns millilitres into pump runtimes from each pump's measured flow rate and switches the pumps through the Raspberry Pi GPIO pins.

## Features (this repository: controller and touch screen)
- Fullscreen kiosk app (Wails) with recipe grid, recipe view and a live progress dial
- A separate phone web app lets guests mix their own drink, locked to 200 ml per glass and 50 ml of alcohol
- Tracks how much liquid is left in each container (`amounts.json`)
- Admin screen to calibrate and prime every pump

## Tech stack
Go · Wails · React · TypeScript · Tailwind CSS · go-rpio (Raspberry Pi GPIO) · Docker (ARMv7 build)

## Screenshots
| Menu | Recipe | Pouring |
|---|---|---|
| ![](docs/menu.webp) | ![](docs/recipe.webp) | ![](docs/progress.webp) |

## Run it
```bash
wails dev      # development with hot reload
wails build    # production build
```

To build for the Raspberry Pi (ARMv7), use the `Dockerfile`.
