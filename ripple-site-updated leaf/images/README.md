# Photos on the site

To swap a photo, save yours with the **same file name** and it appears on the site.
Then update the `alt="..."` text next to it in the page so it describes your new photo
(screen reader users hear this).

| File name          | Where it shows                 | Shape        | What's in it now                    |
|--------------------|--------------------------------|--------------|-------------------------------------|
| `photo-cafe.jpg`   | Home page, top                 | 4:3          | Café interior, window and red door  |
| `photo-plants.jpg` | Home, "Take a peek inside"     | 4:3          | Lamp and plants                     |
| `photo-drinks.jpg` | Home, "Take a peek inside"     | 4:3          | Hot chocolate and toasts            |
| `photo-people.jpg` | Home, "Take a peek inside"     | 4:3          | Jelly and Jo                        |
| `photo-menu-1.jpg` | Menu page, top row             | 4:3          | Cured-meat toast                    |
| `photo-menu-2.jpg` | Menu page, top row             | 4:3          | Banana and pistachio toast          |
| `photo-menu-3.jpg` | Menu page, top row             | 4:3          | Banana toast from above             |
| `photo-visit.jpg`  | Visit page                     | 16:9 (wide)  | Café interior                       |
| `photo-hosts.jpg`  | Events page                    | 16:9 (wide)  | Jelly and Jo                        |

## Before you upload a new photo
1. **Crop** to the shape in the table (4:3 is a little wider than tall; 16:9 is a wide banner).
   The site crops to that shape anyway, but cropping yourself means you choose what's kept.
2. **Resize** to about 1600px wide. Phone photos are huge and slow the site down.
3. **Compress** to under ~300KB. Squoosh.app is free and works in the browser.

## Adding an extra photo
Copy an existing `<figure class="photo"> ... </figure>` block in the page and change `src` and `alt`.
Keep `loading="lazy"` on photos that are further down the page.

## Logos
`logo-*.png` are web-sized copies of your original logos, so pages load quickly.
Your original large logo files in the main folder are untouched.
