# Tziroi.gr

Look up Greek companies in the General Commercial Registry (GEMI), open their public filings and compare annual turnover and net profit in euros. [Tziroi.gr](https://tziroi.gr) covers a growing selection of companies and financial statements.

## Try it

> Find the company with GEMI number 272801000. Compare its 2024 and 2025 turnover and link to each financial statement.

> Βρες τις εταιρείες με την επωνυμία ΣΚΛΑΒΕΝΙΤΗΣ και δείξε την έδρα και τον αριθμό ΓΕΜΗ καθεμιάς.

## Connection

The plugin uses the [public MCP server](https://registry.modelcontextprotocol.io/v0.1/servers/gr.tziroi%2Fmcp/versions/latest) over Streamable HTTP at `https://tziroi.gr/api/mcp`. Guests get five distinct read-only lookups per day. The allowance resets at midnight in Athens. For more, follow the sign-in link returned by the tool. Enter the email code only on Tziroi.gr. To configure it manually, copy the `tziroi` entry from [mcp.json](mcp.json) into your MCP configuration.

Queries go to Tziroi.gr. Send only public company identifiers and search terms. Keep private notes and credentials out of queries.

## Tools and coverage

| Tool | Use |
| --- | --- |
| `search_companies` | Search by name, business VAT number, bare domain or a registry number such as `GEMI 272801000`. Confirm possible domain matches against the legal name and registered office. |
| `get_company` | Retrieve the company profile and available financial figures by GEMI number. |
| `list_filings` | Find indexed public statements and source documents for a company. |
| `rank_companies` | Compare the reviewed 2025 sample of companies with turnover above €10 million. Coverage is partial. |

Check the date of cached records. Compare separate accounts for the same financial years, cite the source filing for each figure and leave missing figures unknown. The sample cannot establish a national ranking.

Registry data comes from [GEMI Open Data](https://opendata.businessportal.gr/) of the Central GEMI Service, Union of Hellenic Chambers, under [ODC-BY-1.0](https://opendata.businessportal.gr/license/). The plugin license covers the connector files only. Tziroi.gr retains its brand and service rights.

[Privacy](https://tziroi.gr/integrations/privacy) · [Support](https://tziroi.gr/integrations/support) · [Terms](https://tziroi.gr/integrations/terms)
