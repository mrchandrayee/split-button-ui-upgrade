# Marquee UI Upgrade

A responsive HTML/CSS recreation of the **MARQUEE UI UPGRADE** shown in the supplied 11.3-second video.

## What is visible in the source video
- Main title: **MARQUEE UI UPGRADE**
- Subtitle: **HTML | CSS**
- **BASIC MARQUEE UI**: two dark rows of rounded technology tiles, including HTML, CSS, JavaScript, PHP, Next JS and Angular.
- **PREMIUM MARQUEE UI**: two rows of teal-accented technology cards with small icons and sparkle separators. The visible labels include JavaScript, React JS and Next JS.
- Two dark source preview panels labeled HTML and CSS.

## Implemented behavior
- Two continuously scrolling rows in the Basic section.
- Two continuously scrolling rows in the Premium section.
- The two rows move in opposite directions.
- Tracks are duplicated to create a seamless looping effect.
- Hovering either marquee pauses its animation.
- Responsive tile sizing for mobile and desktop.
- Reduced-motion preference disables auto animation and allows manual horizontal scrolling.

## Run locally
No dependencies, build tools or JavaScript are required. This is a static HTML/CSS project.

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Project structure
```text
marquee-ui-upgrade/
├── index.html
├── css/
│   └── styles.css
└── README.md
```

## Source fidelity
The small source panels in the video show an HTML marquee structure and CSS animation using a duplicated track and a `translateX(-50%)` loop. The project follows that visible approach. The exact full original source is not legible at the video resolution, so this is a working reconstruction, not a byte-for-byte extraction. Some technology tiles are repeated to make the loop seamless.
