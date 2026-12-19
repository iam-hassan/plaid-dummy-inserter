# plaid-dummy-inserter

![Node.js](https://img.shields.io/badge/Node.js-18+-5FA04E?logo=nodedotjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white)

Two tiny serverless handlers for seeding and clearing Plaid sandbox rows in a Supabase table. Useful for load-testing a sync dashboard or reproducing list/table states without connecting real bank accounts.

## Endpoints

Both files in `api/` follow the Vercel/Next.js API route signature `(req, res)`.

| File | Purpose |
| --- | --- |
| `api/add-dummy-plaid-items.js` | Inserts dummy Plaid items in batches of 800 (up to 18 batches) |
| `api/delete-all-plaid-items.js` | Removes the dummy rows again so you can reset the table |

Each generated row contains realistic-looking fields: `owner_email`, `plaid_access_token`, `plaid_item_id`, `institution_name`, `google_sheet_id`, `google_sheet_name`, `tab_name`, `sheet_mode`, `account_nickname`, `account_mask`, `sync_enabled`, `status`, timestamps, and so on.

## Getting started

### 1. Install

```bash
npm install
```

### 2. Set environment variables

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

The service role key bypasses row-level security, so keep these handlers local or behind auth.

### 3. Run

Drop the `api/` folder into any Next.js or Vercel project and call:

```text
GET/POST /api/add-dummy-plaid-items
GET/POST /api/delete-all-plaid-items
```

Or copy the logic into a script if you only need a one-off seed.

## Project structure

```text
plaid-dummy-inserter/
├── api/
│   ├── add-dummy-plaid-items.js
│   └── delete-all-plaid-items.js
└── package.json
```

## Notes

- The `NEXT_PUBLIC_` prefix is kept for convenience in Next.js; the value is only read on the server here.
- Delete handler matches dummy rows (tokens starting with `dummy_access_token_`) — review the filter before pointing it at production data.
