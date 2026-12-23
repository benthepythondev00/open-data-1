# Install Open Data 1 MCP in Cline

Open Data 1 MCP is a hosted remote MCP server with 20 read-only tools for public open data. It returns live JSON rows from the Library of Congress, the Met and Art Institute of Chicago, the Cleveland Museum of Art, DataCite, Monarch Initiative, the US Bureau of Labor Statistics, CelesTrak, EMBL-EBI, the European Nucleotide Archive, Ensembl, ESPN, Eurostat, Fantasy Premier League, football-data.org, geoBoundaries, InterPro, Open Notify, ITIS, KEGG and Launch Library 2. It runs on our own Apify Actors, so Cline needs no source account, API key or cookie.

- Server page and API key: https://mcpize.com/mcp/open-data-1
- Repository: https://github.com/benthepythondev00/open-data-1
- Endpoint: `https://open-data-1.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans on MCPize: Free 50 calls/month, Pro $9/month for 1,111 calls, Business $29/month for 3,580 calls.

## 1. Get a free MCPize key

Open https://mcpize.com/mcp/open-data-1 and create a free MCPize key. Every tool call counts as one MCPize call. The Free plan includes 50 calls a month and needs no card.

The endpoint requires this key on every request. A request without the Authorization header returns HTTP 401 with message `Bearer token required`.

If the user already gave you a key, use it. Otherwise ask the user for their `MCPIZE_API_KEY` or put the placeholder `YOUR_MCPIZE_API_KEY` in the config and tell the user to replace it before the first tool call.

## 2. Add the server to Cline

Cline reads this file and `README.md`. Use one method. Cline for VS Code, Cursor and Windsurf uses the same MCP settings.

### Option A: Cline CLI

```bash
cline mcp add open-data-1 https://open-data-1.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

Check the saved entry:

```bash
cline config mcp --json
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`).

### Option B: Cline settings JSON

Open the Cline panel, click the MCP Servers icon, open Configure, and click Configure MCP Servers. Add this entry under `mcpServers` in `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "open-data-1": {
      "type": "streamableHttp",
      "url": "https://open-data-1.mcpize.run/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MCPIZE_API_KEY}"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Set `MCPIZE_API_KEY` in the environment Cline runs in, or replace `${env:MCPIZE_API_KEY}` with your MCPize key. Cline expects `"type": "streamableHttp"` for a remote Streamable HTTP server. A generic `"type": "http"` value is not valid in `cline_mcp_settings.json`, and omitting `type` defaults to legacy SSE.

### Option C: Cline Remote Servers tab

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `open-data-1`
3. Server URL: `https://open-data-1.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

## 3. Verify the connection

Ask Cline:

"List the tools from open-data-1."

Cline should show 20 read-only tools. Then ask:

"Run search_library_of_congress with query civil war and resource_type books and limit 2."

The result should include two rows with `item_id`, `title`, `date`, `contributors`, `subjects`, `item_url`, `source` and `scraped_at`. Another quick check is:

"Run get_eurostat_data with dataset_code demo_pjan and limit 2."

The result should include Eurostat rows with `dataset_code`, `dataset_label`, `dimensions`, `dimension_labels`, `time_period`, `geo`, `value`, `status`, `updated_at` and `source_url`. The first row is Germany (`DE`) for 2024 with value `83456045` from dataset `demo_pjan`.

A request without an Authorization header returns HTTP 401 `Bearer token required`. If a call answers HTTP 401 `Invalid or expired API key`, replace the key with a fresh key from the server page.

## Tools

Library, museum and cultural heritage:

- `search_library_of_congress`: Library of Congress collection search for books, photos, audio, film and maps with titles, dates, contributors, subjects, formats, image links and item URLs.
- `search_art_museum_collection`: Met and Art Institute of Chicago artworks with artist, bio, nationality, dates, medium, dimensions, department, classification, culture, public-domain flag, on-view status, gallery number and image links.
- `search_cleveland_art`: Cleveland Museum of Art open collection search with object id, accession number, title, creation date, creators, culture, technique, department, measurements, license, image and object URLs.

Research metadata and statistics:

- `search_datacite_dois`: DataCite DOI search across datasets, papers and software with title, creators, publisher, year, resource type, subjects, abstract, registration and update dates and DOI URL.
- `get_bls_labor_statistics`: US Bureau of Labor Statistics time series for one or more series ids with year, period, period name, value, latest flag, footnotes and series URL.
- `get_eurostat_data`: Eurostat dataset rows with dataset code and label, dimension codes and labels, time period, geo, unit, value, status, update time and source URL.

Life sciences and taxonomy:

- `search_monarch_diseases`: Monarch Initiative disease, phenotype and gene search with id, name, description, category, cross-references, synonyms, subsets and phenotype counts.
- `get_ebi_proteins`: EMBL-EBI Proteins API records with accession, description, protein type, comments, feature type, cross-reference, category, existence level, dates and mass.
- `search_ena_sequencing_runs`: European Nucleotide Archive sequencing runs by NCBI taxon id with run accession, description, scientific name, platform, library strategy, first public date and record URL.
- `search_ensembl_species`: Ensembl species and genome assemblies with scientific, display and common names, taxon id, assembly, accession, division, aliases, release and available groups.
- `search_interpro_protein_families`: InterPro protein families, domains and sites with accession, name, type and source database.
- `search_itis_taxonomy`: ITIS common-name species search with taxonomic serial number, common name, language and authoritative taxonomy URL.
- `search_kegg_genes`: KEGG gene search with entry id, gene description, source and timestamp.

Space and sports:

- `get_celestrak_gp_elements`: CelesTrak General Perturbations orbital elements as OMM JSON with object name, NORAD id, epoch, mean motion, eccentricity, inclination, node, mean anomaly and BSTAR.
- `get_iss_position`: Live International Space Station position with timestamp, latitude, longitude and source.
- `get_upcoming_launches`: Launch Library 2 upcoming orbital launches with name, pad, rocket, mission, provider, orbit, status and launch window fields.
- `get_espn_scoreboards`: ESPN scoreboard events for football, basketball, baseball or hockey with league, teams, scores, winners, records, status, season, venue and attendance.
- `get_fantasy_premier_league`: Fantasy Premier League player records with id, name, team, status, form, bonus, bps, saves, news, photo and region.
- `get_football_competitions`: Football leagues and competitions with area, code, type, plan, available seasons, season start and end dates and current matchday.
- `get_geoboundaries_regions`: geoBoundaries administrative boundary for a country and level with boundary id, name, year, type, source, license, unit count and GeoJSON download URL.

## Limits

- Every call returns at most 20 rows and at most 10 series ids, dimension filters or list items.
- Some sources are narrow by design: `get_iss_position` answers one current position per call, `get_geoboundaries_regions` returns one boundary record per country and level, and `search_ensembl_species` can return a single assembly for a narrow query.
- One tool call counts as 1 MCPize subscription call, regardless of row count within the cap.
- Each call runs the source Actor on our account at call time. Results are current snapshots and no history is kept between calls.
- Values use the source's own formats. Fields a source does not publish can be null. Empty search results return an empty list with count 0.
- Upstream failures return a tool error with the HTTP status. No result is cached or reused across subscribers.
- Calls usually finish in 2 to 30 seconds. `search_art_museum_collection` can take up to 120 seconds and `search_library_of_congress` and `get_eurostat_data` can take up to 60 seconds, so set the Cline timeout to at least 180 seconds.

## Example prompts for Cline

- "Find Library of Congress books about the civil rights movement with their item URLs."
- "Show me public-domain impressionist paintings with images from the Art Institute of Chicago."
- "Find recent DataCite datasets about climate and give me their DOI links."
- "What is the latest US unemployment rate from BLS series LNS14000000?"
- "Get Eurostat population rows for Germany in 2024 by sex and age."
- "List CelesTrak orbital elements for the ISS and the current ISS position."
- "Which Ensembl assemblies match zebrafish and what release are they in?"
- "Show today's MLB scoreboard and the next five upcoming rocket launches."

## Help and disclosure

Server page and billing: https://mcpize.com/mcp/open-data-1

Privacy policy: https://mcpize.com/privacy

Support: open an issue at https://github.com/benthepythondev00/open-data-1/issues or email benthepythondev0@gmail.com.

Independent server by benthepythondev. Not affiliated with or endorsed by the Library of Congress, Met, Art Institute of Chicago, Cleveland Museum of Art, DataCite, Monarch Initiative, US Bureau of Labor Statistics, CelesTrak, EMBL-EBI, European Nucleotide Archive, Ensembl, ESPN, Eurostat, Fantasy Premier League, football-data.org, geoBoundaries, InterPro, Open Notify, ITIS, KEGG or Launch Library 2. The same data is available through Apify Actors: https://apify.com/benthepythondev
