# FitFindr — planning.md

> Complete this document before writing any implementation code.
> Your spec and agent diagram are what you'll use to direct AI tools (Claude, Copilot, etc.) to generate your implementation — the more specific they are, the more useful the generated code will be.
> Your planning.md will be reviewed as part of your submission.
> Update it before starting any stretch features.

---

## Tools

### Tool 1: search_listings

**What it does:**
Searches the mock listings dataset for items matching the user's description, size, and budget. Scores each listing by keyword overlap with the description (against the listing's `description` field), filters by size and price, and returns results sorted by relevance score, highest first.

**Input parameters:**
- `description` (str): Natural-language keywords describing the item (e.g., "vintage graphic tee"). Matched against each listing's `description` field using word-level keyword overlap.
- `size` (str | None): Size string to filter by, or None to skip size filtering. Case-insensitive partial match — "M" matches "S/M" and "M/L".
- `max_price` (float | None): Maximum price inclusive, or None to skip price filtering.

**What it returns:**
A list of listing dicts sorted by relevance score (highest first). Each dict contains:
- `id` (str): Unique listing identifier (e.g., `"lst_006"`)
- `title` (str): Item name
- `description` (str): Full prose description
- `category` (str): One of `tops`, `bottoms`, `outerwear`, `shoes`, `accessories`
- `style_tags` (list[str]): Style descriptors (e.g., `["vintage", "graphic tee", "streetwear"]`)
- `size` (str): Size string (inconsistent format — `"M"`, `"S/M"`, `"W30"`, `"One Size"`)
- `condition` (str): One of `excellent`, `good`, `fair`
- `price` (float): Listed price
- `colors` (list[str]): Color descriptors
- `brand` (str | None): Brand name or null
- `platform` (str): One of `depop`, `thredUp`, `poshmark`

Returns an empty list if nothing matches — does not raise an exception.

**What happens if it fails or returns nothing:**
The agent sets `session["error"]` to a specific message naming the description, size, and price that produced no results, and suggests relaxing one of the three constraints. It returns the session immediately and does not call `suggest_outfit`.

---

### Tool 2: suggest_outfit

**What it does:**
Given a thrifted item and the user's wardrobe, calls the Groq LLM (llama-3.3-70b-versatile) to suggest 1–2 specific outfit combinations. If the wardrobe is empty, generates general styling advice instead.

**Input parameters:**
- `new_item` (dict): A listing dict from `search_listings`. Uses `title`, `price`, `condition`, and `style_tags`.
- `wardrobe` (dict): A wardrobe dict with an `items` key containing a list of wardrobe item dicts. Each item has `name`, `category`, `colors`, `style_tags`, and optional `notes`. May be empty.

**What it returns:**
A non-empty string with outfit suggestions. When the wardrobe has items, names specific wardrobe pieces by name. When the wardrobe is empty, gives general styling advice (what types of pieces pair well, what vibe suits the item).

**What happens if it fails or returns nothing:**
If `wardrobe["items"]` is empty, the function uses a different prompt asking for general styling ideas rather than crashing or returning an empty string. The LLM call is always made; the prompt changes based on wardrobe state.

---

### Tool 3: create_fit_card

**What it does:**
Calls the Groq LLM to generate a 2–4 sentence Instagram/TikTok-style caption for the thrifted find, incorporating the outfit suggestion. Uses temperature 1.0 so output varies across runs.

**Input parameters:**
- `outfit` (str): The outfit suggestion string returned by `suggest_outfit`.
- `new_item` (dict): The listing dict. Uses `title`, `price`, and `platform`.

**What it returns:**
A 2–4 sentence string written in a casual, authentic OOTD voice — mentions the item name, price, and platform once each. Sounds different each time for the same input due to high temperature.

**What happens if it fails or returns nothing:**
If `outfit` is empty or whitespace-only, returns the string `"Error: no outfit suggestion available — cannot generate a fit card."` without raising an exception.

---

### Additional Tools (if any)

None in the base implementation.

---

## Planning Loop

**How does your agent decide which tool to call next?**

The agent follows a fixed three-step pipeline gated by the output of each previous step.

Step 1 — Parse the query using regex to extract three values:
- `max_price`: looks for a number after "under", "below", "max", or "$"
- `size`: looks for size tokens matching `XS|S|M|L|XL|XXL|W\d+|US\s*\d+`
- `description`: the query string with the price and size tokens removed

Store all three in `session["parsed"]`. Size and max_price may be None if not present in the query — this is valid, not an error.

Step 2 — Call `search_listings(description, size, max_price)`. Store the result in `session["search_results"]`. If the result is an empty list, set `session["error"]` to a specific message and return the session immediately. Do not call `suggest_outfit`.

Step 3 — Select `results[0]` as `session["selected_item"]` (top result is already sorted by relevance score).

Step 4 — Call `suggest_outfit(selected_item, wardrobe)`. Store the result in `session["outfit_suggestion"]`.

Step 5 — Call `create_fit_card(outfit_suggestion, selected_item)`. Store the result in `session["fit_card"]`.

Step 6 — Return the session. The agent is done.

---

## State Management

**How does information from one tool get passed to the next?**

The agent maintains a single session dict initialized by `_new_session()` and updated in place after each step:

```python
session = {
    "query": str,               # original user query string
    "parsed": {                 # extracted by regex in planning loop
        "description": str,
        "size": str | None,
        "max_price": float | None,
    },
    "search_results": list,     # full list returned by search_listings
    "selected_item": dict,      # results[0] — passed into suggest_outfit
    "wardrobe": dict,           # passed in from app.py, forwarded to suggest_outfit
    "outfit_suggestion": str,   # returned by suggest_outfit, passed into create_fit_card
    "fit_card": str,            # returned by create_fit_card, shown in UI panel 3
    "error": str | None,        # set on early termination, None on success
}
```

Each tool reads only the fields it needs. No tool reads from a field it also writes. State is not persisted between sessions.

---

## Error Handling

| Tool | Failure mode | Agent response |
|------|-------------|----------------|
| `search_listings` | Returns empty list | Sets `session["error"]` to a message naming the description, size, and price that produced no results, and suggests trying a broader description, different size, or higher budget. Returns session immediately — does not call `suggest_outfit`. |
| `suggest_outfit` | `wardrobe["items"]` is empty | Switches to a general styling prompt asking the LLM what types of pieces pair well with the item and what vibe it suits. Returns a useful string — does not crash or return empty. Proceeds normally to `create_fit_card`. |
| `create_fit_card` | `outfit` is empty or whitespace-only | Returns the string `"Error: no outfit suggestion available — cannot generate a fit card."` without raising an exception. |

---

## Architecture

```
User query (natural language string)
    │
    ▼
run_agent(query, wardrobe)
    │
    ├─ Step 1: Parse query with regex
    │       → session["parsed"] = {description, size, max_price}
    │
    ├─ Step 2: search_listings(description, size, max_price)
    │       → session["search_results"] = [list of listing dicts]
    │
    │       results == [] ?
    │           YES → session["error"] = "No listings found for ... Try..."
    │                 return session  ◄─────────────────── EARLY EXIT
    │           NO  → continue
    │
    ├─ Step 3: session["selected_item"] = results[0]
    │
    ├─ Step 4: suggest_outfit(selected_item, wardrobe)
    │       │
    │       ├─ wardrobe["items"] empty?
    │       │       YES → general styling prompt → LLM
    │       │       NO  → specific outfit prompt with named wardrobe pieces → LLM
    │       │
    │       └─ session["outfit_suggestion"] = LLM response string
    │
    ├─ Step 5: create_fit_card(outfit_suggestion, selected_item)
    │       │
    │       ├─ outfit empty? → return error string (no exception)
    │       └─ session["fit_card"] = LLM caption string
    │
    └─ Step 6: return session

─────────────────────────────────────────
Session dict (single source of truth)
─────────────────────────────────────────
  query             original string
  parsed            {description, size, max_price}
  search_results    [listing, ...]
  selected_item     listing dict
  wardrobe          wardrobe dict (passed in)
  outfit_suggestion string from suggest_outfit
  fit_card          string from create_fit_card
  error             None on success, message on early exit
─────────────────────────────────────────

app.py (Gradio)
  handle_query(user_query, wardrobe_choice)
      │
      ├─ select wardrobe: get_example_wardrobe() or get_empty_wardrobe()
      ├─ call run_agent(query, wardrobe)
      ├─ error set? → return (error, "", "")
      └─ success?  → return (listing_text, outfit_suggestion, fit_card)
```

---

## AI Tool Plan

**Milestone 3 — Individual tool implementations:**

**Tool 1 — `search_listings`:**
I gave Claude the Tool 1 spec (input parameters, return fields, failure mode) and the `load_listings()` signature from `data_loader.py`. I asked it to implement keyword scoring against the listing `description` field with partial size matching and price filtering. I verified by running three terminal tests: a broad query returning results with the correct top item, an impossible query returning `[]`, and a price-boundary query confirming all returned items have `price <= max_price`. I revised the initial implementation to drop the `title` and `style_tags` from the searchable text after finding that including them caused 37 listings to score above zero for a "vintage graphic tee" query.

**Tool 2 — `suggest_outfit`:**
I gave Claude the Tool 2 spec (input dict shapes, empty-wardrobe failure mode, LLM model name). I asked it to branch on `wardrobe["items"]` being empty and write two separate prompts. I verified by running the tool with `get_example_wardrobe()` and confirmed it named specific wardrobe pieces by name. I also verified with `get_empty_wardrobe()` and confirmed it returned a useful general styling response without crashing.

**Tool 3 — `create_fit_card`:**
I gave Claude the Tool 3 spec (caption style requirements, empty-outfit guard, temperature requirement). I verified by running the tool three times on the same input and confirming the captions differed. I also tested with an empty string and confirmed it returned the error message string rather than raising an exception.

**Milestone 4 — Planning loop and state management:**

I gave Claude the architecture diagram and the session dict schema from this document and asked it to implement `run_agent()` following the six numbered steps. I verified the happy path by running `python agent.py` and checking that `session["selected_item"]` was the same dict passed into `suggest_outfit`, and that `session["outfit_suggestion"]` was the same string passed into `create_fit_card`. I verified the error path by running the ballgown query and confirming `session["error"]` was set and `session["fit_card"]` was None.

---

## A Complete Interaction (Step by Step)

FitFindr takes a user's natural language request, extracts a description, size, and price ceiling, searches a dataset of secondhand listings by keyword overlap, and uses the top result to generate an outfit suggestion and a shareable caption. Each tool only runs if the previous one succeeded — if `search_listings` returns nothing, the agent returns a specific error message and stops without calling the LLM tools. If the wardrobe is empty, `suggest_outfit` falls back to general styling advice rather than failing.

**Example user query:** "looking for a vintage graphic tee under $30"

**Step 1 — Parse query:**
- Tool: regex parsing inside `run_agent`
- Extracted: `description="looking for a vintage graphic tee"`, `size=None`, `max_price=30.0`
- Stored in `session["parsed"]`

**Step 2 — Search listings:**
- Tool: `search_listings("looking for a vintage graphic tee", size=None, max_price=30.0)`
- Why: first tool always — retrieves candidate listings before any LLM call
- Output: list of listings scored by keyword overlap with the description field, all priced ≤ $30
- Top result: `"Vintage Graphic Hoodie — Faded Black"`, $26, Depop, fair condition
- Stored in `session["search_results"]`; `results[0]` stored in `session["selected_item"]`

**Step 3 — Suggest outfit:**
- Tool: `suggest_outfit(selected_item, get_example_wardrobe())`
- Why: called only because search returned results; uses the top listing and the user's wardrobe
- Output (actual): "Pair the Vintage Graphic Hoodie with the Baggy straight-leg jeans, Black combat boots, and the Brown leather belt for a grunge revival look. Or combine it with the Wide-leg khaki trousers, Chunky white sneakers, and the Black crossbody bag for a streetwear chic vibe."
- Stored in `session["outfit_suggestion"]`

**Step 4 — Create fit card:**
- Tool: `create_fit_card(outfit_suggestion, selected_item)`
- Why: called only because suggest_outfit returned a non-empty string
- Output (actual): "Just scored the cutest Vintage Graphic Hoodie for $26.0 on Depop and I'm obsessed. I've been experimenting with different outfits and I'm loving the grunge vibes I'm getting with my baggy jeans and combat boots — it's the perfect laid-back look for a casual day out. The faded black color is giving me all the cool, relaxed feels."
- Stored in `session["fit_card"]`

**Final output to user (three Gradio panels):**

Panel 1 — Top listing found:
```
Vintage Graphic Hoodie — Faded Black
$26.0 — depop
Size: L | Condition: fair
Tags: vintage, grunge, graphic, streetwear

Faded black pullover hoodie with barely-visible vintage graphic on the chest...
```

Panel 2 — Outfit idea:
```
Outfit 1 (Grunge Revival): Baggy straight-leg jeans, Black combat boots, Brown leather belt
Outfit 2 (Streetwear Chic): Wide-leg khaki trousers, Chunky white sneakers, Black crossbody bag
```

Panel 3 — Fit card:
```
Just scored the cutest Vintage Graphic Hoodie for $26.0 on Depop and I'm obsessed...
```

**Error path example:**
Query: "designer ballgown size XXS under $5"
→ `search_listings` returns `[]`
→ `session["error"]` = "No listings found for 'designer ballgown size XXS' under $5.0. Try a broader description, different size, or higher budget."
→ Panel 1 shows the error message; panels 2 and 3 are empty strings.
