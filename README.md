# KBR Popup Maker

A lightweight, customizable WordPress plugin for triggering Gravity Forms in modal popups. Built for flexibility, speed, and style.

## Features

- Trigger popups via shortcode
- Supports themes, animations, auto-close
- Admin UI for managing presets (coming soon)
- Clean, responsive design

## Usage

```php
[kbr_popup id="3" context="homepage_cta" theme="dark" animation="fade" auto_close="true"]

kbr-popup-maker/
├── assets/
│   └── screenshot-1.png        # Optional: plugin preview
├── css/
│   └── kbr-popup-style.css     # Styles for modal, themes, animations
├── js/
│   └── kbr-popup-script.js     # JS for modal behavior
├── includes/
│   └── admin-ui.php            # Admin UI (coming next)
├── kbr-popup-maker.php         # Main plugin file
├── readme.txt                  # WordPress plugin readme
├── README.md                   # GitHub-friendly readme
├── CHANGELOG.md                # Version history
└── .gitignore                  # Ignore unnecessary files
