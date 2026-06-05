# Chrome Web Store Bulk Loader & Sorter

A bookmarklet that automatically loads **all** extensions from any Chrome Web Store category or search result page, then sorts them by your preferred criteria (Featured first + highest rating, rating only, author name, etc.). No installation – just a browser bookmark.

## ✨ Features

- 🔄 **Auto‑load** – repeatedly clicks “Load more” until no more extensions remain.
- 🎯 **Multiple sort options** (change one variable in the full script):
  - `featured+rating` (default) – Featured extensions first, then by rating (highest → lowest)
  - `rating` – only by rating
  - `author` – alphabetical by author name
  - `featured` – Featured first, then others (original order)
  - `title` – alphabetical by extension name
- 📊 **Console table** – shows rating, Featured status, and title for every extension.
- 🖱️ **One‑click** – runs as a bookmarklet; click again to stop.

## 🚀 How to Install

### Option 1 – Use the minified version (recommended)

1. Create a new bookmark in your browser:
   - **Right‑click** the bookmarks bar → **Add page…**
   - **Name:** `Load & Sort CWS`
   - **URL:** Paste the minified code below
2. Save the bookmark.

#### Minified code (Featured + rating sort)

If you want a different sort, change the `SORT_BY` variable.

```javascript
javascript:void%20function(){javascript:(function(){function%20a(){for(let%20a%20of%20e){let%20c=[...document.querySelectorAll(%22button,a,[role='button']%22)].find(b=%3Eb.innerText%3F.trim().toLowerCase()===a%26%26!b.disabled%26%26null!==b.offsetParent);if(c)return%20c}return%20null}function%20b(a){let%20b=a.innerText,c=b.split(%22\n%22).filter(a=%3E0%3Ca.trim().length),d=c[0]||%22%22,e=b.match(/\b\d+\.\d+\b/),f=e%3FparseFloat(e[0]):0,g=b.match(/[Bb]y\s+(.+)/),h=g%3Fg[1].trim():%22%22,i=b.includes(%22Featured%22);return{title:d,rating:f,author:h,isFeatured:i,tile:a}}function%20c(){console.log(%22\uD83D\uDD01%20Processing%20extensions...%22);let%20a=[...document.querySelectorAll(%22div.Cb7Kte%22)];if(!a.length)return%20console.warn(%22No%20tiles%20found%22),void%20alert(%22\u274C%20No%20extension%20tiles%20found.%20Make%20sure%20you%20are%20on%20a%20Chrome%20Web%20Store%20listing%20page.%22);let%20c=a.map(b);c.sort((c,a)=%3Ec.isFeatured===a.isFeatured%3Fa.rating-c.rating:a.isFeatured-c.isFeatured),console.table(c.map(a=%3E({Title:a.title.substring(0,40),Rating:a.rating,Author:a.author.substring(0,30),Featured:a.isFeatured})));let%20e=a[0].parentNode;c.forEach(a=%3Ee.appendChild(a.tile)),console.log(`%25c✅%20Sorted%20${c.length}%20extensions%20by%20${d}.`,`color:green`),alert(`✅%20Done!%20Sorted%20${c.length}%20extensions%20by%20%22${d}%22.`)}const%20d=%22featured+rating%22;if(window._autoLoadMore)return%20clearInterval(window._autoLoadMore),delete%20window._autoLoadMore,void%20console.log(%22%25c\uD83D\uDED1%20Stopped%22,%22color:orange%22);console.log(`%25c🚀%20Auto-load%20started%20–%20will%20sort%20by%20${%22featured+rating%22}%20after%20loading%20all`,`color:green;font-weight:bold`);const%20e=[%22load%20more%22,%22show%20more%22,%22view%20more%22,%22more%22,%22see%20more%22,%22\u52A0\u8F7D\u66F4\u591A%22];let%20f=0;window._autoLoadMore=setInterval(()=%3E{let%20b=a();return%20b%3Fvoid(f=0,b.click(),console.log(%22\uD83D\uDDB1\uFE0F%20Clicked%20'Load%20more'%22)):(f++,void(4%3C=f%26%26(clearInterval(window._autoLoadMore),delete%20window._autoLoadMore,c())))},2e3)})()}();
```

### Option 2 – Custom sort (full script)

If you want a different sort, change the `SORT_BY` variable.

```javascript
javascript: (function () {
  // ===== CHOOSE YOUR SORT =====
  const SORT_BY = "featured+rating";  // Options: "featured+rating", "rating", "author", "featured", "title"
  // ============================

  if (window._autoLoadMore) { clearInterval(window._autoLoadMore); delete window._autoLoadMore; console.log("%c🛑 Stopped", "color:orange"); return; }
  console.log(`%c🚀 Auto-load started – will sort by ${SORT_BY} after loading all`, `color:green;font-weight:bold`);
  const TEXTS = ["load more", "show more", "view more", "more", "see more", "加载更多"];
  let fail = 0;
  function findBtn() { for (let t of TEXTS) { let b = [...document.querySelectorAll("button,a,[role='button']")].find(el => el.innerText?.trim().toLowerCase() === t && !el.disabled && el.offsetParent !== null); if (b) return b; } return null; }
  function extractDetails(tile) {
    let text = tile.innerText;
    let lines = text.split('\n').filter(l => l.trim().length > 0);
    let title = lines[0] || "";
    let ratingMatch = text.match(/\b\d+\.\d+\b/);
    let rating = ratingMatch ? parseFloat(ratingMatch[0]) : 0;
    let authorMatch = text.match(/[Bb]y\s+(.+)/);
    let author = authorMatch ? authorMatch[1].trim() : "";
    let isFeatured = text.includes("Featured");
    return { title, rating, author, isFeatured, tile };
  }
  function sortAndLog() {
    console.log("🔁 Processing extensions...");
    let tiles = [...document.querySelectorAll('div.Cb7Kte')];
    if (!tiles.length) { console.warn("No tiles found"); alert("❌ No extension tiles found. Make sure you are on a Chrome Web Store listing page."); return; }
    let extensions = tiles.map(extractDetails);
    if (SORT_BY === "featured+rating") {
      extensions.sort((a, b) => {
        if (a.isFeatured !== b.isFeatured) return b.isFeatured - a.isFeatured;
        return b.rating - a.rating;
      });
    } else if (SORT_BY === "rating") extensions.sort((a, b) => b.rating - a.rating);
    else if (SORT_BY === "author") extensions.sort((a, b) => a.author.localeCompare(b.author));
    else if (SORT_BY === "featured") extensions.sort((a, b) => b.isFeatured - a.isFeatured);
    else if (SORT_BY === "title") extensions.sort((a, b) => a.title.localeCompare(b.title));
    else extensions.sort((a, b) => b.rating - a.rating);
    console.table(extensions.map(e => ({ Title: e.title.substring(0, 40), Rating: e.rating, Author: e.author.substring(0, 30), Featured: e.isFeatured })));
    let container = tiles[0].parentNode;
    extensions.forEach(ext => container.appendChild(ext.tile));
    console.log(`%c✅ Sorted ${extensions.length} extensions by ${SORT_BY}.`, `color:green`);
    // 🔔 NOTIFICATION – user alert
    alert(`✅ Done! Sorted ${extensions.length} extensions by "${SORT_BY}".`);
  }
  window._autoLoadMore = setInterval(() => {
    let btn = findBtn();
    if (!btn) { fail++; if (fail >= 4) { clearInterval(window._autoLoadMore); delete window._autoLoadMore; sortAndLog(); } return; }
    fail = 0; btn.click(); console.log("🖱️ Clicked 'Load more'");
  }, 2000);
})();
```

## 📖 How to Use

1. Go to any **Chrome Web Store Search** page that lists extensions, for example:
   - [Spotify](https://chromewebstore.google.com/search/spotify)
2. **Click the bookmarklet** you just created or run the js code in chrome console.
3. Watch the console (F12 → Console) – it will:
   - Log each “Load more” click.
   - Wait 2 seconds between clicks.
   - When no more buttons appear, automatically sort the page.
4. The page **reorders instantly** – Featured extensions with 5‑star ratings move to the top.
5. To **stop** the auto‑loader early, click the same bookmarklet again.

## 🧪 What Gets Extracted (from the listing page)

| Field          | Availability | Notes |
|----------------|--------------|-------|
| Title          | ✅ Always     | First line of the tile |
| Rating (0–5)   | ✅ Always     | Second line (e.g., “4.7”) |
| Featured badge | ✅ If present | Detects “Featured” text |
| Author         | ⚠️ Sometimes  | Only when description contains “By Name” |
| Reviews count  | ❌ Not shown  | Only visible on detail pages |
| Download count | ❌ Not shown  | Only visible on detail pages |

## 🛠️ Customisation – Change the Sort Order

In the **script** locate this line near the top:

```javascript
const SORT_BY = "featured+rating";  // change this to one of the options below
```

Available values:

| Value             | Behaviour |
|-------------------|-----------|
| `"featured+rating"` | Featured first, then by rating (highest → lowest) |
| `"rating"`          | Only by rating (ignores Featured) |
| `"author"`          | Alphabetical by author name |
| `"featured"`        | Featured first, then original order |
| `"title"`           | Alphabetical by extension name |

After changing, re‑minify the script and update your bookmark URL.

## ⚠️ Limitations

- **Only works on the main listing / search pages** of the Chrome Web Store. Does **not** work on an extension’s own details page.
- **Does not extract review counts or download numbers** – those are not present in the page HTML.
- **Author extraction** depends on the description containing “By …” – many extensions omit this.
- The script may break if Google changes the HTML structure (class names like `Cb7Kte`, `.R6nElb`). If it stops working, open an issue.

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Nothing happens when clicking the bookmark | Make sure you are on a **category or search results page** (e.g., `/category/extensions`). Open DevTools (F12) and check the Console for errors. |
| “Load more” is never clicked | The “Load more” button text may have changed. Edit the `TEXTS` array in the script to include the exact wording (e.g., “더보기” for Korean). |

## 📄 License

This project is licensed under the **MIT** license – you are free to use, modify, and share it as long as you give appropriate credit and share under the same terms.

## 🙏 Acknowledgements

- Inspired by solutions on [Super User](https://superuser.com/questions/1837348) (CC BY‑SA 4.0).
- Community contributions for class name discovery and infinite‑loading logic.
