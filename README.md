# Royal News Ticker

A lightweight, responsive, and customizable jQuery news ticker plugin supporting **4 animation modes**: Marquee, Typewriter, Horizontal Slide, and Vertical Slide.

## Live Demo & Full Documentation

https://royal-technologies.github.io/royal-news-ticker/

## Features

- 4 built-in animation modes (`marquee`, `typewriter`, `horizontal`, `vertical`)
- Scoped previous, pause/play, and next controls (safe for multiple tickers per page)
- Pause on hover and keyboard focus
- Built-in theme modifiers (`.rnt-theme-breaking`, `.rnt-theme-dark`)
- Easy CSS variable theming (`--rnt-accent`, `--rnt-bg`, `--rnt-height`, etc.)
- Fully responsive across desktop, tablet, and mobile
- Dispatches `royalTickerToggle` event on pause/resume

## Quick Start

### 1. Include CSS & JS

```html
<link rel="stylesheet" href="royalticker.css">
<script src="jquery.js"></script>
<script src="royalticker.js"></script>
```

### 2. Add HTML Markup

```html
<div class="royalnewsticker" id="my-ticker">
    <div class="royalnewsticker-label"><span class="rnt-dot"></span>Breaking</div>
    <div class="royalnewsticker-box">
        <ul class="ticker-list">
            <li><a href="https://example.com/1">First headline goes here</a></li>
            <li><a href="https://example.com/2">Second headline goes here</a></li>
            <li><a href="https://example.com/3">Third headline goes here</a></li>
        </ul>
    </div>
    <div class="royalnewsticker-controls royalnewsticker-horizontal-controls">
        <button class="royalnewsticker-arrow royalnewsticker-prev" type="button" aria-label="Previous"></button>
        <button class="royalnewsticker-pause" type="button" aria-label="Pause or play"></button>
        <button class="royalnewsticker-arrow royalnewsticker-next" type="button" aria-label="Next"></button>
    </div>
</div>
```

### 3. Initialize

```javascript
jQuery(document).ready(function ($) {
    var $wrap = $('#my-ticker');

    $wrap.find('.ticker-list').RoyalTicker({
        type: 'horizontal',
        autoplay: 2500,
        direction: 'left',
        pauseOnFocus: true,
        pauseOnHover: true,
        speed: 600,
        controls: {
            prev: $wrap.find('.royalnewsticker-prev'),
            toggle: $wrap.find('.royalnewsticker-pause'),
            next: $wrap.find('.royalnewsticker-next')
        }
    });
});
```

## Recommended Mode Settings

| Mode | Speed | Autoplay | Directions | Controls |
| --- | --- | --- | --- | --- |
| `marquee` | `0.05 – 0.08` | Not used | `'left'`, `'right'` | `toggle` only |
| `typewriter` | `40 – 60` | `2000` | Not used | `prev`, `toggle`, `next` |
| `horizontal` | `500 – 700` | `2500 – 4000` | `'left'`, `'right'` | `prev`, `toggle`, `next` |
| `vertical` | `500 – 700` | `2500 – 4000` | `'up'`, `'down'` | `prev`, `toggle`, `next` |

## Custom Themes

Use built-in classes `.rnt-theme-breaking` or `.rnt-theme-dark`, or override CSS variables:

```css
.royalnewsticker.my-brand-theme {
    --rnt-height: 50px;
    --rnt-accent: #059669;
    --rnt-accent-end: #0d9488;
    --rnt-bg: #ffffff;
    --rnt-text: #0f172a;
}
```

## Events

```javascript
jQuery(document).on('royalTickerToggle', function (e, $ticker, isPaused) {
    console.log('Ticker toggled:', $ticker, 'Paused:', isPaused);
});
```

## Credits

Developed by [Royal Technologies](https://www.royaltechbd.com/).
