# GOTOU X Gaming Top-Up Website

GOTOU X is a frontend gaming top-up website for Cambodian players. It provides a modern, responsive interface for browsing game packages and entering account or redeem-code details through a multi-step checkout flow.

The project is currently a static website prototype. Its checkout interfaces demonstrate package selection, validation, discount calculations, order summaries, and confirmation screens. It does not yet process payments or deliver in-game currency automatically.

## Available Games

| Game | Currency or Product | Checkout Page |
| --- | --- | --- |
| Mobile Legends: Bang Bang | Diamonds | `mobile-legends.html` |
| Free Fire | Diamonds | `free-fire.html` |
| PUBG Mobile | UC | `pubg-mobile.html` |
| Genshin Impact | Genesis Crystals | `genshin-impact.html` |
| Roblox | Robux | `roblox.html` |
| Blood Strike | Gold | `blood-strike.html` |

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- Python scripts for generating and rebuilding static checkout pages
- Google Fonts and custom local assets
- VS Code with Live Server for local development

No frontend framework or package manager is required.

## Project Structure

```text
GOTOU X TOP UP V2/
├── assets/
│   ├── css/              # Main, checkout, and game-specific styles
│   ├── img/              # Banners, game logos, and visual assets
│   └── js/               # Site navigation, themes, i18n, and checkout logic
├── scripts/              # Python build, generation, QA, and copy scripts
├── dist/                 # Generated distribution-ready website
├── index.html            # Homepage
├── mobile-legends.html   # Mobile Legends checkout
├── free-fire.html        # Free Fire checkout
├── pubg-mobile.html      # PUBG Mobile checkout
├── genshin-impact.html   # Genshin Impact checkout
├── roblox.html           # Roblox checkout
├── blood-strike.html     # Blood Strike checkout
└── todo.md               # Development progress and remaining tasks
```

Some scripts generate the `dist/` folder or copy source files into it. Edit the source HTML, CSS, JavaScript, and assets first unless a script is intended to update generated pages.

## Run Locally

1. Open the project folder in **VS Code**.
2. Install the **Live Server** extension by Ritwick Dey.
3. Open `index.html`.
4. Right-click anywhere in the editor and select **Open with Live Server**.
5. Alternatively, use the Live Server status-bar button.

Live Server will open the site in a local browser and reload pages when supported files change.

You can also open the contents of `dist/` when testing the distribution build.

## Development Status

The homepage and static game checkout interfaces are built. The project includes:

- Responsive desktop and mobile layouts
- Game search and category filtering
- Package selection and configuration
- Account-ID and redeem-code checkout modes
- Discount and order-summary calculations
- Validation and confirmation UI
- FAQ, order tracking, security, and contact sections
- Dedicated checkout pages for six games
- Generated `dist/` output

Development work on bilingual English and Khmer content is ongoing. Backend and real transaction functionality have not been implemented.

## Planned Features

- Backend API for orders, users, and application configuration
- Database storage for orders, customers, packages, and transaction history
- Secure administrator dashboard
- Package and promotion management
- Real payment gateway integration
- Online payment verification and webhooks
- Automatic top-up delivery through authorized game-provider APIs or supported fulfillment services
- Order tracking connected to a persistent database
- Authentication and role-based administrator access
- Complete English and Khmer localization

These items are future development goals, not currently available features.

## Security and Data Notice

Do not enter real credentials or sensitive personal information into the prototype. In the current frontend-only state, checkout forms and order confirmations are demonstration interfaces. Before a production launch, all order processing, payment data, account information, authorization, and top-up fulfillment must be handled by secure server-side services.

## License

No license has been added yet. Add a `LICENSE` file if you want to define how the project may be used or distributed.
