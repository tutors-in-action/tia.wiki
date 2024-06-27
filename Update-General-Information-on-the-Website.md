Organisation Name, Description, About Us, etc. are considered static content, meaning they don't change frequently. You can find them in several locations:

- `config.toml` stores organisation names (`title` and `subtitle` fields), descriptions, registration links, statistics, social accounts, and more. Additionally, the `pages` field specifies the pages on the navigation bar in a format like `[<text_shown>, <page_uri>]`;
- data files:
  - `data/faqs.json` stores the frequently asked questions displayed on the "Join Us" page;
  - `data/team.json` stores information for each TIA committee member, displayed in the "Meet the Team" section of the "About Us" page; and
- `content/` folder holds the website content for each page.

If you need to update these details, edit the corresponding file based on its format.
