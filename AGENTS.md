<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules
- All business content (branches, services, prices, reviews, journal, FAQs) lives in `src/lib/site-data.ts`; pages render from it and never hard-code business facts. Why: the owner's facts change in one place and nothing is invented in page code.
- Photos are CDN pointers in `src/assets/*.asset.json`, looked up by name with `img()` from `src/lib/images.ts`. Why: keeps binaries out of the repo and one lookup fails loudly on a missing name.
- Colours and fonts are tokens in `src/styles.css`; light sections wrap in `.surface-ivory` rather than using colour utilities. Why: one palette, two surfaces.
- WhatsApp/booking links are built only by `src/lib/whatsapp.ts`. Why: one tested place for the enquiry message format.
