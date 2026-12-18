# ☕ Philips Coffee Machine Dashboard for Home Assistant

A "liquid glass" style Home Assistant dashboard for Philips Series 2200 / 2300 / 3200 espresso machines (LatteGo and classic milk frother), controlled with the **Smart Coffee ESP8266 board** / ESPHome component.

![Coffee dashboard](screenshots/desktop.png)

It gives you:

- **Live machine status**, such as Ready, Heating up, Brewing cappuccino…, Water tank empty or Empty the grounds, plus a power button.
- **One-tap drinks**: espresso, coffee, cappuccino, hot water, and 2× for espresso and coffee. Each tap asks for confirmation ("Is the cup in place?").
- **Per-drink statistics** for today, this month and all time, with each drink's share of the month.
- **Consumption charts** for 7 days, 30 days, 12 months, or any custom range using Home Assistant's date picker. There's also a monthly mix donut, your favorite drink, daily average and a month-end forecast.
- **Maintenance reminders** that follow Philips' guidance:
  - brew group grease;
  - AquaClean filter;
  - descaling.
- **Responsive layout**: on phones, the hero card hides its stats pills and the drink cards get more compact.

Tested on an **EP2333** (Series 2300 LatteGo).

---

## Contents

| File | What it is | Where it goes |
|---|---|---|
| [`coffee_machine_package.yaml`](coffee_machine_package.yaml) | Backend: counters, statistics sensors, today/month meters, maintenance helpers, the drink-counting automation and the scripts the dashboard calls | `/config/packages/coffee_machine.yaml` |
| [`coffee_machine_dashboard.yaml`](coffee_machine_dashboard.yaml) | The dashboard | Pasted into the dashboard's raw configuration editor |
| `README.md` | This guide | — |

---

## Requirements

- Home Assistant **2024.10 or later**, because the package uses the `triggers:` / `actions:` syntax.
- The **Smart Coffee** board (or any setup using the same ESPHome component) already added to Home Assistant.
- Two frontend cards from **HACS**:
  - [button-card](https://github.com/custom-cards/button-card)
  - [apexcharts-card](https://github.com/RomRider/apexcharts-card)
- *Optional:* the [Geist](https://vercel.com/font) font. Without it the dashboard falls back to Inter or your system font.

---

## Installation

### 1. Match your entity names

Both files use the prefix **`coffee_machine_`** for the ESPHome entities. Check what yours are called in **Settings → Devices & services → ESPHome → your coffee board**. Then do a **find & replace** of `coffee_machine_` with your own prefix in **both** files.

For example, if your status sensor is `sensor.kitchen_coffee_status`, replace `coffee_machine_` with `kitchen_coffee_`.

The entities used from the board are:

| Entity | Purpose |
|---|---|
| `sensor.coffee_machine_status` | Machine status text (drives everything) |
| `switch.coffee_machine_power` | Power with rinse on switch-off |
| `switch.coffee_machine_power_no_clean` | Power switch configured with `clean: false` (used to turn on without rinsing) |
| `button.coffee_machine_select_espresso`, `…_espresso_2x` | Select espresso / 2× espresso |
| `button.coffee_machine_select_coffee`, `…_coffee_2x` | Select coffee / 2× coffee |
| `button.coffee_machine_select_cappuccino` | Select cappuccino |
| `button.coffee_machine_select_hot_water` | Select hot water |
| `button.coffee_machine_play_pause` | Start / stop |

> Don't rename the entities the package creates itself, such as `counter.coffee_*`, `sensor.coffee_*_today` or `input_datetime.coffee_*`. The dashboard expects those exact names.

### 2. Add the package

1. Save `coffee_machine_package.yaml` as **`/config/packages/coffee_machine.yaml`**. The *File editor* or *Studio Code Server* apps work well for this.
2. If you don't use packages yet, add this to `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Go to **Tools → YAML → Check configuration**. In versions before 2026.8 this is under **Developer tools**. Then **restart** Home Assistant.

### 3. Install the cards

In **HACS**, search for and install **button-card** and **apexcharts-card**, then reload the browser.

### 4. (Optional) Add the font

Go to **Settings → Dashboards → ⋮ → Resources → Add resource**:

- URL: `https://fonts.googleapis.com/css2?family=Geist:wght@200..700&display=swap`
- Type: **Stylesheet**

### 5. Create the dashboard

1. Go to **Settings → Dashboards → Add dashboard → New dashboard from scratch**, and give it a name and icon.
2. Open it, then click **✏️ (edit) → ⋮ → Raw configuration editor**.
3. Delete everything, paste the content of `coffee_machine_dashboard.yaml`, and **Save**.

### 6. Set your maintenance starting point

Open these helpers and set the date you last did each task:

- `input_datetime.coffee_grease_last`
- `input_datetime.coffee_aquaclean_last`
- `input_datetime.coffee_descale_last`

Until a date is set, its ring shows **"not logged"**. From then on, **tap a task card right after you do it**. That stores the date and the current cup count.

---

## 📸 Photos: how they work and how to host them locally

### How they're referenced

The photos are **not** stored in Home Assistant. Each one is a plain web link to **Unsplash** (free license), written straight into the dashboard YAML:

- **Drink cards:** the `img` variable of each card.
  ```yaml
  variables:
    img: https://images.unsplash.com/photo-1664142638093-9a78da96c425?w=720&h=540&fit=crop&...
  ```
- **Hero card** (the big image at the top): the `background` style of the first card.
  ```yaml
  background: linear-gradient(...), url('https://images.unsplash.com/photo-1558416165-5fb04b79b0e7?w=1800&auto=format&q=80') 70% 45%/cover no-repeat
  ```

When the dashboard opens, **the browser downloads each photo directly from Unsplash**. The parameters after `?` ask Unsplash's image service for a ready-cropped version:

- `w` / `h`: size
- `fit=crop` and `fp-x` / `fp-y`: crop focus point
- `q`: quality

This has some consequences:

- ✅ It works as soon as you paste the YAML, with nothing to upload.
- ⚠️ The device showing the dashboard needs **internet access**. Offline, cards show a dark brown background instead of the photo.
- ⚠️ If Unsplash ever removes a photo, that card loses its picture.

### Hosting the photos locally (recommended for offline setups)

Home Assistant serves anything in **`/config/www/`** at the URL **`/local/`**. For example, `/config/www/coffee/espresso.jpg` is served as `/local/coffee/espresso.jpg`.

**1. Download the photos** into `/config/www/coffee/`. From the *Terminal & SSH* app:

```bash
mkdir -p /config/www/coffee && cd /config/www/coffee
U=https://images.unsplash.com
wget -O hero.jpg       "$U/photo-1558416165-5fb04b79b0e7?w=1800&fm=jpg&q=80"
wget -O espresso.jpg   "$U/photo-1664142638093-9a78da96c425?w=720&h=540&fit=crop&crop=focalpoint&fp-z=1&fp-x=0.47&fp-y=0.55&fm=jpg&q=80"
wget -O coffee.jpg     "$U/photo-1580661869408-55ab23f2ca6e?w=720&h=540&fit=crop&crop=focalpoint&fp-z=1&fp-x=0.53&fp-y=0.48&fm=jpg&q=80"
wget -O cappuccino.jpg "$U/photo-1765878237071-f3d771db660a?w=720&h=540&fit=fill&fill=blur&fm=jpg&q=80"
wget -O hot_water.jpg  "$U/photo-1646288401762-632357729f59?w=720&h=540&fit=crop&crop=focalpoint&fp-z=1&fp-x=0.5&fp-y=0.5&fm=jpg&q=80"
```

You can also open each link in a browser, save the image, and upload it with the *File editor* app.

**2. Restart Home Assistant** if `/config/www` didn't exist before. Home Assistant only picks up a new `www` folder on start.

**3. Point the dashboard to the local files.** In the raw configuration editor, replace each Unsplash URL:

| Card | New value |
|---|---|
| Hero | `url('/local/coffee/hero.jpg') 70% 45%/cover no-repeat` (keep the `linear-gradient(...)` in front) |
| Espresso | `img: /local/coffee/espresso.jpg` |
| Coffee | `img: /local/coffee/coffee.jpg` |
| Cappuccino | `img: /local/coffee/cappuccino.jpg` |
| Hot water | `img: /local/coffee/hot_water.jpg` |

### Using your own photos

Any image works. For the best result:

- Use a **side view** of the cup on a **dark background**, so all four cards match.
- Use a **4:3 landscape** photo, about **720 × 540 px**. The card shows the top of the image, and the bottom fades into the stats panel.
- Keep the cup in the **upper-middle** part of the frame.

If you replace a file but keep its name, the browser may keep showing the old one from cache. Add `?v=2` to the URL, as in `/local/coffee/espresso.jpg?v=2`, to force a reload.

### Credits

Drink and hero photos are from [Unsplash](https://unsplash.com), used under the [Unsplash License](https://unsplash.com/license). Each photo's page is `https://unsplash.com/photos/<id>`, where `<id>` is the part after `photo-` in its URL.

---

## Customizing

- **Phone notifications.** The scripts use `persistent_notification.create`, for alerts like "machine is in *Water empty*" or "selection not confirmed". Replace it with `notify.mobile_app_<your_phone>` to get them on your phone.
- **Maintenance intervals.** Each maintenance card has two variables: `interval` (days) and `cups_limit` (cups). A task is due at whichever limit comes first. The defaults follow Philips' guidance for the 2300 series:

  | Task | Default |
  |---|---|
  | Brew group grease | Every 2 months; switches automatically to monthly above 10 cups/day |
  | AquaClean filter | 90 days or 600 cups (≈95 l) |
  | Descaling | When the machine's Calc/Clean light comes on (no timer; with AquaClean changed on time, up to 5,000 cups) |

  If you change them, change them in both places: the task card and the `tasks:` list of the *Maintenance* summary card above it.
- **Colors.** Each drink has a `col` variable, used for its progress bar. The same colors are repeated in the chart `series`.
- **Language.** All texts are plain strings in the YAML and can be translated freely. The status texts the machine sends, such as `Brewing Cappuccino` or `Water empty`, must stay as they are in the `brewing:` / `selected:` lists and in the automation.

---

## How drink counting works

The `coffee_count_drinks` automation watches `sensor.coffee_machine_status` and adds a cup each time a drink starts brewing. It counts drinks started from the machine's own buttons as well as from Home Assistant. It handles these cases:

- **2×** drinks count as **2 cups**.
- **ESP reconnects** are ignored (transitions from `unavailable` / `unknown`).
- If the machine **resumes the same drink** within 5 minutes after *Water empty*, a grounds warning or an error, it is not counted twice.

The counters feed `total_increasing` sensors. Those build Home Assistant's long-term statistics, which the charts use. The **12-month chart needs time to fill up**, so it starts out mostly empty.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Hero says **Offline**, all numbers are 0 | The package isn't loaded, or the `coffee_machine_` prefix wasn't replaced. Check that `sensor.coffee_machine_status` (or your renamed one) exists. |
| Cards show **"Custom element doesn't exist: button-card"** | button-card isn't installed, or the browser cache is stale. Install it from HACS and hard-reload. |
| **No chart** under Consumption | `input_select.coffee_stats_period` is `unknown`. Tap one of the 7 days / 30 days / 12 months chips. |
| Drinks aren't counted | Your machine may report different status texts. Watch `sensor.coffee_machine_status` under **Tools → States** while brewing, and compare it with the `brewing` lists. |
| Photos don't show | No internet on that device, or a wrong `/local/` path. Open the image URL directly in the browser to test it. |
| Maintenance shows **"not logged"** | Set the `input_datetime.coffee_*_last` dates (installation step 6). |

---

## Feedback

Questions, screenshots of your setup and suggestions are welcome in the [Home Assistant community thread](https://community.home-assistant.io/t/smart-coffee-boards-esp8266-for-philips-coffee-machines-with-cable-and-3d-printed-case/1038388) or as a GitHub issue. If your model reports different status texts, please share them so the package can support more machines.
