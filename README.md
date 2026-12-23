# Open Data 1 MCP

Hosted Model Context Protocol server with 20 read-only open-data tools. It returns live JSON rows from the Library of Congress, museum collections, DataCite DOIs, US BLS and Eurostat statistics, satellite orbital elements, protein and genome records, sports scoreboards and rocket launches.

- Server page and API keys: https://mcpize.com/mcp/open-data-1
- MCP endpoint: `https://open-data-1.mcpize.run/mcp` (Streamable HTTP)
- Authentication: `Authorization: Bearer YOUR_MCPIZE_API_KEY`
- Plans: Free 50 calls/month ($0), Pro $9/month for 1,111 calls, Business $29/month for 3,580 calls.
- Install guide for agents: [llms-install.md](llms-install.md)
- Cline MCP docs: https://docs.cline.bot/mcp/mcp-overview

The server runs its own Apify Actors at call time. It needs no Library of Congress, Met, Art Institute of Chicago, Cleveland Museum of Art, DataCite, Monarch Initiative, US Bureau of Labor Statistics, CelesTrak, EMBL-EBI, European Nucleotide Archive, Ensembl, ESPN, Eurostat, Fantasy Premier League, football-data.org, geoBoundaries, InterPro, Open Notify, ITIS, KEGG or Launch Library 2 login, cookie or API key. The server is unofficial and not affiliated with or endorsed by those sources.

## Connect in Cline

Cline for VS Code, Cursor and Windsurf uses the same MCP settings and remote server flow.

Get a free MCPize key on https://mcpize.com/mcp/open-data-1 first. The Free plan includes 50 calls a month and needs no card. The endpoint requires this key on every request; a request without the Authorization header returns HTTP 401 `Bearer token required`.

### Option 1: Cline CLI

```bash
cline mcp add open-data-1 https://open-data-1.mcpize.run/mcp --transport http --header "Authorization: Bearer YOUR_MCPIZE_API_KEY" --yes
```

The CLI settings file is `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`). Check the entry with `cline config mcp --json`.

### Option 2: Cline panel (VS Code, Cursor, Windsurf)

1. Open the Cline panel, click the MCP Servers icon, open Configure, then Remote Servers.
2. Server Name: `open-data-1`
3. Server URL: `https://open-data-1.mcpize.run/mcp`
4. Transport Type: `Streamable HTTP`
5. Click Add Server, then add the `Authorization: Bearer YOUR_MCPIZE_API_KEY` header in `cline_mcp_settings.json` if the form has no header field.

### Option 3: Cline settings JSON

Add this entry under `mcpServers` in `cline_mcp_settings.json`:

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

### Verify the connection

Ask Cline: "List the tools from open-data-1."

Cline should show 20 read-only tools. Then ask: "Run search_library_of_congress with query civil war, resource_type books and limit 2."

The result should include two book rows with `item_id`, `title`, `date`, `contributors`, `subjects`, `item_url`, `source` and `scraped_at`. Another quick check is: "Run get_eurostat_data with dataset_code demo_pjan and limit 2." The result should include Eurostat population rows with `dataset_code`, `dataset_label`, `dimensions`, `dimension_labels`, `time_period`, `geo`, `value`, `source_url` and `source`, such as Germany (`DE`) for 2024 with value `83456045`. If a call answers HTTP 401 `Invalid or expired API key`, replace the key with a fresh key from the server page.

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
- Each call runs the source Actor on our account at call time. Results are current snapshots and no history is kept between calls.
- Values use the source's own formats. Fields a source does not publish can be null. Empty search results return an empty list with count 0.
- Upstream failures return a tool error with the HTTP status. No result is cached or reused across subscribers.
- One tool call counts as one MCPize call against your plan, whatever the row count up to the tool's hard cap. Calls usually finish in 2 to 30 seconds. `search_art_museum_collection` can take up to 120 seconds and `search_library_of_congress` and `get_eurostat_data` can take up to 60 seconds, so set the Cline timeout to at least 180 seconds.

## Plans

| Plan | Quota and price |
|---|---|
| Free | 50 calls/month ($0) |
| Pro | 1,111 calls/month ($9/month, $0.0081/call) |
| Business | 3,580 calls/month ($29/month, $0.0081/call) |

See https://mcpize.com/mcp/open-data-1 for the current plans and key.

## Example prompts

- "Find Library of Congress books about the civil rights movement with their item URLs."
- "Show me public-domain impressionist paintings with images from the Art Institute of Chicago."
- "Find recent DataCite datasets about climate and give me their DOI links."
- "What is the latest US unemployment rate from BLS series LNS14000000?"
- "Get Eurostat population rows for Germany in 2024 by sex and age."
- "List CelesTrak orbital elements for the ISS and the current ISS position."
- "Which Ensembl assemblies match zebrafish and what release are they in?"
- "Show today's MLB scoreboard and the next five upcoming rocket launches."

## Security and data notes

- The server has 20 read-only tools, marked `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: true`, and performs no writes.
- The only credential Cline stores is your MCPize API key in the local MCP settings file. The endpoint sees that header over HTTPS; no credential is sent to the source sites.
- The tools read public pages and public first-party APIs only and never ask for or use a Library of Congress, Met, Art Institute of Chicago, Cleveland Museum of Art, DataCite, Monarch Initiative, BLS, CelesTrak, EMBL-EBI, ENA, Ensembl, ESPN, Eurostat, Fantasy Premier League, football-data.org, geoBoundaries, InterPro, Open Notify, ITIS, KEGG or Launch Library 2 password, cookie or developer key.
- The tools return public collection, statistics, biology, space and sports metadata only. They do not place orders, move funds, touch wallets, change accounts or give investment advice.
- MCPize privacy policy: https://mcpize.com/privacy. MCPize terms: https://mcpize.com/terms.
- This repository holds the client install docs and icon for the hosted server. There is no local binary or code download.

## Feedback and issues

Open an issue at https://github.com/benthepythondev00/open-data-1/issues.

Independent server by benthepythondev. Not affiliated with or endorsed by the Library of Congress, Met, Art Institute of Chicago, Cleveland Museum of Art, DataCite, Monarch Initiative, US Bureau of Labor Statistics, CelesTrak, EMBL-EBI, European Nucleotide Archive, Ensembl, ESPN, Eurostat, Fantasy Premier League, football-data.org, geoBoundaries, InterPro, Open Notify, ITIS, KEGG or Launch Library 2. The same data is available through Apify Actors: https://apify.com/benthepythondev
