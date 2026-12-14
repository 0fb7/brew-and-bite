# Brew & Bite - Assignment 2: Styling, Input and Forms

**Student:** Fares Salem Basaleh · **Course:** Mobile Application Development · **Section:** 250


## Project Overview

This builds on the Assignment 1 app (student profile + café catalog). Assignment 2 adds:

- a light and a dark theme, generated from one caramel seed colour, that follow the device by default
- a manual theme toggle
- the **Poppins** font, applied once through the theme's text theme
- a **registration form** for the café's rewards club, with validation, a summary dialog and swipe-to-delete for submitted members

The three screens are connected by a bottom `NavigationBar`: **Profile**, **Menu** and **Join**.



## Screenshots

Captured from the running app (release web build, 390 × 844 phone viewport). Dark mode screenshots were captured with the system set to dark, so the app is following `ThemeMode.system`.

| Light - Profile | Light - Menu | Light - Registration |
|---|---|---|
| <img src="screenshots/light_profile.png" width="230"> | <img src="screenshots/light_catalog.png" width="230"> | <img src="screenshots/light_register.png" width="230"> |

| Dark - Profile | Dark - Menu | Dark - Registration |
|---|---|---|
| <img src="screenshots/dark_profile.png" width="230"> | <img src="screenshots/dark_catalog.png" width="230"> | <img src="screenshots/dark_register.png" width="230"> |

| Validation errors (light) | Validation errors (dark) | Successful submit |
|---|---|---|
| <img src="screenshots/form_validation_errors_light.png" width="230"> | <img src="screenshots/form_validation_errors_dark.png" width="230"> | <img src="screenshots/form_success_dialog.png" width="230"> |

## Project Structure

```text
lib/
├── main.dart                        # MaterialApp: light/dark themes, themeMode
├── theme/
│   ├── app_theme.dart               # ColorScheme.fromSeed, Poppins textTheme, component themes
│   └── theme_controller.dart        # ValueNotifier<ThemeMode> + toggle
├── widgets/theme_toggle_button.dart # Sun/moon button used in every AppBar
├── models/
│   ├── catalog_item.dart            # A1 catalog data (10 items)
│   └── registration.dart            # Submitted registration + experience levels
└── screens/
    ├── home_shell.dart              # NavigationBar + IndexedStack
    ├── profile_screen.dart          # A1 Screen 1 (restyled)
    ├── catalog_screen.dart          # A1 Screen 2 (restyled)
    └── registration_screen.dart     # A2 registration form
assets/fonts/                        # Poppins TTF files + licence
assets/images/avatar.png             # Profile picture
bin/dart_problems.dart               # A1 Part 1
test/                                # Dart, theme, screen and form tests
screenshots/                         # README screenshots
```


