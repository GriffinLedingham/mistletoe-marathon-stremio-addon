<p align="center">
  <img src="assets/logo.png" width="128" alt="Mistletoe Marathon logo">
</p>

<h1 align="center">Mistletoe Marathon for Stremio</h1>

<p align="center">
  338 made-for-TV Christmas movies. Roughly one plot.<br>
  <a href="https://griffinledingham.github.io/mistletoe-marathon-stremio-addon/"><b>Install it</b></a>
</p>

---

Someone with a very important job in the big city goes home for the holidays. The family inn/bakery/tree farm is in trouble. A real estate developer wants to turn it into condos. There is a festival. There is a misunderstanding, which takes four minutes to fix. Someone almost leaves town. Nobody ever leaves town.

Now do that 338 times.

This addon puts 338 made-for-TV Christmas romance movies from 2010 to 2026 into Stremio, so you can browse all of them.

## Who this is for

Anyone who says "I'll just put one on in the background" and is still on the couch three movies later.

Maybe that's someone you love. Maybe it's you. Install it on the family TV, and nobody has to admit anything. It makes a great gift for the people in your life who already know every plot twist, because there is only one.

## What's inside

- **Mistletoe Marathon**: every movie, newest first. Filter by year if you have a favorite vintage of the same movie.
- **Mistletoe Marathon · Top Rated**: 294 movies sorted by IMDb rating. The average is 6.4. The worst is 5.1. The best is 7.7, which in this genre is *The Godfather*.

### By the numbers

| | |
|---|---|
| Movies | 338 |
| With "Christmas" in the title | 206, at least |
| Royals of some kind | 8 (there is a *Private Princess Christmas*, and yes it's real) |
| Real estate developers defeated by a bake sale | Most of them |
| Snow that is actually foam | Suspiciously often |
| Small towns that look a lot like British Columbia | Also suspiciously often |
| First kisses interrupted right before the end | Yes |

## Install

1. Open **[griffinledingham.github.io/mistletoe-marathon-stremio-addon](https://griffinledingham.github.io/mistletoe-marathon-stremio-addon/)** and click **Install in Stremio**.
2. Or paste this into the search box on Stremio's Addons page:

   ```
   https://griffinledingham.github.io/mistletoe-marathon-stremio-addon/manifest.json
   ```

This addon is a catalog only. It shows posters and movie info. It does not provide streams.

## How it works

No server. The whole addon is static JSON files in this repo, hosted on GitHub Pages:

- `manifest.json`: tells Stremio what this addon is.
- `catalog/movie/<catalog>.json`: the first page of each catalog.
- `catalog/movie/<catalog>/genre=<year>.json` and `skip=<n>.json`: year filters and paging.

## FAQ

**Are these movies good?**
No. Next question.

**Then why does this exist?**
Because someone you love is going to watch them anyway, and they deserve a nice row of posters to pick from.

**Are any of them good?**
*A Biltmore Christmas* (2023) has time travel. Make of that what you will.

**Is this affiliated with a TV network?**
No. Not with any network or studio, and not with any small-town bakery that's about to be bought by a developer.
