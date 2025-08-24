-------------------------------------------------------------------
README ― preprocessed_data.csv   (Steam New Releases, July 2025)
-------------------------------------------------------------------

Source & date
  • Website: https://store.steampowered.com/search/?sort_by=Released_DESC&category1=998
  • Scraping period: 04 July 2025
  • Records collected: 989 games (after preprocessing)

One-row definition
  • Each row represents a single Steam game detail page at the moment of scraping.

Row / column counts
  • 989 rows × 105 columns 

Column dictionary
  name                 dtype      description
  ------------------------------------------------------------------
  Price                float64    Price in Russian roubles (0 = free)
  Review Count         int64      Total number of user reviews
  Review Sentiment     object     Aggregated sentiment label
  (102 genre dummies)  int64      One-hot columns; 1 if tag present, 0 otherwise
                                   e.g. Action, Simulation, Open-World, etc.

Licensing / usage
  • Data consist solely of publicly visible Steam metadata.
  • Provided for academic coursework; not for commercial use.