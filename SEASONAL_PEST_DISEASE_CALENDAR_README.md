# 🌱 Seasonal Pest & Disease Calendar

The **Seasonal Pest & Disease Calendar** is a lightweight WordPress plugin designed for farmers, gardeners, and agriculture professionals to **track, visualize, and plan pest and disease management** activities throughout the year.  
This tool provides an interactive, dynamic calendar that shows which pests or crop diseases are most likely to appear in each season, helping farmers prepare ahead of time.

---

## 🚀 Features
- **Interactive Calendar**: View pests and diseases by month and season.
- **Dynamic Data Loading**: Seasonal information loaded from JSON data files.
- **Simple Shortcode Integration**: Embed the calendar directly into any WordPress post or page.
- **Responsive Design**: Mobile-friendly interface for on-field use.
- **Customizable Data**: Easily update `seasonal_sample.json` with your own region-specific data.

---

## 🧩 Shortcode Usage
Add the calendar to any **post** or **page** using the shortcode:

```
[seasonal_pest_disease_calendar]
```

Or, if you need to include it in a PHP template:

```php
<?php echo do_shortcode('[seasonal_pest_disease_calendar]'); ?>
```

---

## 📦 Installation

1. **Download & Upload**
   - Download this repository as a ZIP file.
   - In WordPress, navigate to **Plugins → Add New → Upload Plugin** and upload the ZIP.

2. **Activate the Plugin**
   - Go to **Plugins → Installed Plugins** and click **Activate**.

3. **Add to a Page or Post**
   - Use the `[seasonal_pest_disease_calendar]` shortcode.

---

## 📁 Project Structure
```
seasonal-pest-disease-calendar/
├── seasonal-pest-disease-calendar.php   # Main plugin file with hooks and shortcode
├── README.txt                           # Basic plugin readme (WordPress style)
└── assets/
    ├── css/
    │   └── style.css                    # Calendar styling
    ├── data/
    │   └── seasonal_sample.json         # Example pest & disease data
    └── js/
        └── app.js                        # Client-side logic for dynamic calendar
```

---

## ⚙️ How It Works
- The plugin loads seasonal pest and disease data from a JSON file (`assets/data/seasonal_sample.json`).
- Data is displayed on a responsive calendar interface using **JavaScript**.
- Users can customize the JSON file to include pests and diseases relevant to their own crops and region.

---

## 🛠️ Customization
- **Custom Data:** Replace the contents of `assets/data/seasonal_sample.json` with your own data.
- **Styling:** Update `assets/css/style.css` to match your site design.
- **Localization:** Add translation support by wrapping text strings in `__()` or `_e()` functions.

---

## 📜 License
This project is licensed under the **MIT License** - you are free to use, modify, and distribute it.

---

## 👨‍💻 Author
**Author:** Khadam Hussain Shah  
**GitHub:** [Khadimhussain12](https://github.com/Khadimhussain12)

For bugs or feature requests, please open an issue in the GitHub repository.

---

## 📌 Changelog
**v1.0.0** - Initial release with calendar display and sample seasonal data.

