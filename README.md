# Steel & Soil

A farm venture in Mahoning County, Ohio. The site is one page of hand-written HTML and
CSS: no framework, no build step, no JavaScript, no analytics, no third-party fonts.

Live at https://kylewhitevc.github.io/steel-and-soil/

## Editing

Everything is in `index.html` and `styles.css`. There is no build. Open the file, or run
`python3 -m http.server 3000` in this folder.

## What the copy will not claim

No acreage, yields, partners, grant awards, or testimonials. The only figures on the page
are the county's, and the page credits them to the USDA 2022 Census of Agriculture in the
same block.

## House option

The contact band carries one extra block, "A house on a slice." It offers GRIDWORKS, a factory-made house built by robots, as an option for owners of a lot or a few acres near town. It adds no acreage, partner, or award claim. The farm pitch stays first. The block is styled by a small `<style>` tag in `index.html`.

## Search

The site ships with `noindex` and a `robots.txt` disallow while the venture settles its
name. Remove both when the name and domain are live.
