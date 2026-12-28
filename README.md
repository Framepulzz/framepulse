# Framepulse

The portfolio of **Vaishnav Saxena**, senior visual content creator and filmmaker at Marketing At Play, North Goa.

**Live site:** https://framepulzz.github.io/framepulse/

Framepulse is a one-person creative pipeline: planning, shooting, editing and design for real estate, retail, restaurants, brands and creators. The site shows the work itself rather than describing it:

- **Reels:** 40 shot-and-edited reels, filterable by food and drink, real estate, retail and products, brands and creators, and AI content. Hover to preview, click to watch with sound.
- **Stills:** food, drink and lifestyle photography.
- **Graphic design:** event posters, festival campaigns and menus.
- **Films and personal work:** cinematic pieces and art projects.
- **Mode dial:** a camera-style dial in the corner jumps between sections, and the whole page turns like a cube with a film slate in between.
- **Behind the scenes:** set clips and photos from real shoots, with the full kit laid out.
- **About:** services, and experience from 2021 to now.

Clients include The Fisherman's Wharf, Miri, Specto Opticals, Madanant Constructions, Prime Builders, Total Wireless, Electronic Hub, Jamsons, The Red Ginger, The Nami Organic, The Purple Fox and Sage University.

## Contact

- Email: vaishnavsaxena43@gmail.com
- WhatsApp: +91 84840 46392
- Instagram: [@vaishnav_prolly](https://instagram.com/vaishnav_prolly)

## How the site is built

A single static page (`index.html`) with no build step, served by GitHub Pages from the `main` branch.

- `i/`: photos, posters and the logo
- `v/`: web-compressed videos (H.264, 432×768 for reels, 854 wide for landscape films)
- `p/`: preview frames for each video

To update a caption, client name or contact detail, edit the lists near the top of the `<script>` in `index.html`. To swap a video, upload a new file with the same name to `v/` (and its preview frame to `p/`).
