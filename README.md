<div align="center">

# Property Search Map

### Describe the home you want. The map finds it.

An interactive UK property search prototype built for **ICEBERG Digital** as part of the **Iceberg X R&D internship**.

[**Open the live demo →**](https://property-search-map.vercel.app/)

![React 19](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)
![Tests](https://img.shields.io/badge/tests-180_passing-237049)
![License](https://img.shields.io/badge/license-Apache_2.0-F2A65A)

<img src="docs/screenshots/property-discovery.webp" alt="Discovery page with a natural-language search bar and example searches" width="100%">

</div>

## At a glance

<table>
  <tr>
    <td align="center"><h2>402</h2>fictional listings in real neighbourhoods</td>
    <td align="center"><h2>31</h2>cities, from London to Inverness</td>
    <td align="center"><h2>4</h2>UK nations</td>
    <td align="center"><h2>36</h2>filters for renting and buying</td>
    <td align="center"><h2>361</h2>local authority areas (ONS)</td>
    <td align="center"><h2>0</h2>API keys needed to search</td>
  </tr>
</table>

## One sentence in, six filters out

Type what you want the way you would tell a friend:

> **“1 bed flat in London near the Tube under £2,200 pcm”**

The app reads the sentence and shows what it understood as chips you can remove with one click:

| City | Listing | Budget | Home type | Bedrooms | Nearby |
| :-: | :-: | :-: | :-: | :-: | :-: |
| London | To rent | Up to £2,200/mo | Apartment | 1 bed | Near Tube / station |

**9 homes match everything**, and every result says why: *“Tube 5 min — exactly what you asked for.”*

- Hard criteria (city, rent or buy, budget, bedrooms, home type) become ordinary filters. Soft criteria (Tube, schools, garden, pets…) rank the results and explain each match.
- When nothing matches, the app suggests which criterion to relax and how many homes that would bring back, using real counts.
- The parser runs entirely in the browser. Its output is plain data, so the same interface can later be backed by a language model.

<img src="docs/screenshots/map-search.webp" alt="London rental results with recognized criteria, listing cards and an interactive price map" width="100%">

## 36 filters, each in the right place

Renting and buying ask different questions, so the filter panel shows only what applies. Switching from rent to buy clears the rent-only filters automatically.

<table>
  <tr>
    <th width="33%">Every listing · 11</th>
    <th width="33%">Rentals only · 16</th>
    <th width="33%">Sales only · 9</th>
  </tr>
  <tr valign="top">
    <td>City · Rent or buy · Price range · Home type · Bedrooms · Bathrooms · Floor area (m² or ft²) · Listing status · Garden · Parking · Minimum EPC rating</td>
    <td>Furnishing · Pets · Students · Sharers · HMO licence · Short lets · Home office · Step-free access · Lift · Accessible bathroom · Couples · Income check · Who the listing welcomes · Bills included · Maximum deposit (weeks) · Available by</td>
    <td>Tenure · New build · Completion (ready or off-plan) · Chain-free · Outdoor space type · Parking type · Lease remaining · Service charge · Ground rent</td>
  </tr>
</table>

On top of that: 6 sort orders, a removable chip for every active filter and a one-click reset.

**Rules that keep results honest**

- **Prices never mix.** The price filter opens only once you choose rent or buy, so monthly rents and asking prices are never compared.
- **Unknown is not “no”.** A fact a listing does not state shows as “Not stated”, and filters such as pets or income check never guess.
- **Built for the UK market.** Deposits are counted in weeks, leases in years and energy ratings from A to G. Scottish homes are not affected by leasehold filters.
- **Every search is a link.** All filters and the map view are kept in the URL. Share the link and the other person opens the same search.

## One map, three views

| Homes | Popular areas | Listing density |
| --- | --- | --- |
| Price pins for every home. Nearby homes cluster and open as you zoom in, and a selected card and its pin highlight each other. | Population per km² across 361 local authority areas, from the ONS mid-2025 estimates. | Counts only the homes matching your current filters, area by area, down to ward level when you zoom into a city. |

Map markers can be reached with the keyboard (arrow keys move between listings), and on mobile the results switch between list and map.

## Every result explains itself

- **“Why it matched?”** Each card links the result back to your sentence with concrete evidence, such as “Tube 5 min”.
- **“For you” badge.** A personal profile is built in the browser from the homes you save (weighted ×3) and view (×1). Nothing is sent anywhere.
- **Value check.** The price per m² is compared with the average for similar homes in the same area.
- **Nearby places.** Cards show walking times to the Tube, schools and hospitals. The detail view adds live places from postcodes.io and OpenStreetMap, plus Ofsted ratings from HomeData when a server-side proxy is configured.
- **Automatic summary.** The detail view describes each home in plain sentences, built only from the facts recorded on the listing.

## Save, compare, decide

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/saved-homes.webp" alt="Saved homes compared side by side with prices, floor area, EPC, deposit, bills, pets, star ratings and private notes"></td>
    <td width="50%"><img src="docs/screenshots/saved-insights.webp" alt="What the saved homes have in common, with similar homes suggested by match percentage"></td>
  </tr>
  <tr>
    <td align="center"><b>Side by side.</b> Price, floor area, EPC, deposit, bills, pets and more in one table, plus 1–5 stars and a private note for each home.</td>
    <td align="center"><b>What they share.</b> The traits most of your saved homes have in common, and <i>Find more like these</i> with a match percentage.</td>
  </tr>
</table>

- Tap the heart on any card to add a home to your saved list.
- Saved homes, notes and ratings stay in this browser only. They are never included in shared links or sent anywhere.
- You can also add your own listing. It is stored in your browser and appears next to the demo data.

## How it works

```mermaid
flowchart LR
    A["Your sentence"] --> B["Natural-language parser"]
    B -->|hard criteria| C["Filters"]
    B -->|soft criteria| D["Ranking and match reasons"]
    C --> E["Results"]
    D --> E
    E --> F["Cards"]
    E --> G["Map: pins, clusters, density"]
    F -->|save / view| H["Profile in this browser"]
    H --> I["For you badges and suggestions"]
    I --> F
```

| Area | Choice |
| --- | --- |
| App | React 19, TypeScript, Vite |
| Styling | Tailwind CSS 4 |
| Map | Leaflet 1.9 with react-leaflet 5, OpenStreetMap tiles |
| Area data | ONS ward and local authority boundaries (May 2024), ONS mid-2025 population estimates |
| Tests | Vitest and Testing Library, 180 tests |

## Try it now

<table>
  <tr>
    <td><img src="docs/screenshots/qr-live-demo.png" alt="QR code that opens the live demo" width="180"></td>
    <td>
      <b>Live demo</b><br>
      <a href="https://property-search-map.vercel.app/">property-search-map.vercel.app</a><br><br>
      Scan the code, then describe your home, for example:<br>
      <i>“2 bed flat in Hackney near the Tube, with a garden, pets allowed, under £2,500 pcm”</i>
    </td>
  </tr>
</table>

## About the data

All listings are fictional demo data. Addresses are invented, map positions are approximate points inside real neighbourhoods (not buildings), and photos are illustrative stock images that repeat across listings. Walking times, school ratings and popularity figures on cards are demo estimates. Area boundaries and population figures come from the ONS under the Open Government Licence v3.0 (contains OS data © Crown copyright and database right 2024). The basemap is © OpenStreetMap contributors.

## Learn more

- [Mission](docs/mission.md)
- [Architecture notes](docs/architecture.md)
- [Research report (English)](reports/research-report.en.md) · [Araştırma raporu (Türkçe)](reports/research-report.tr.md)

## License

[Apache License 2.0](LICENSE)
