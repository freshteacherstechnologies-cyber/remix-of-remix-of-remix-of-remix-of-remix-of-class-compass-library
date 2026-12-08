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
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Repository import
- Keep the target TanStack runtime, pinned framework versions, generated Cloud integration, and CSRF/auth middleware while importing app source; this preserves deployment compatibility.
- The app uses bundled public catalogs and compatible external media providers, not account-backed records; preserve its library, radio, FreshFlix, and public movie-data endpoint together.
- Transfer the Query cache during SSR hydration and keep automatic preloads disabled as in the source; this avoids duplicate catalog fetches after the first render.

## FreshFlix homepage
- Keep the Live TV carousel in its own presentation component, using the shared bundled channel catalog; movie shelf selection stays separate so featuring television does not remove movies.
- Carousel navigation stops automatic rotation and reduced-motion visitors start paused; touch and keyboard users must have a visible play/pause control.

## FreshFlix playback
- Replace default Vidstack gestures with shared PlayerGestures: single taps toggle controls only, movie double taps seek in left/right halves, and Live TV never seeks; this keeps screen taps separate from explicit play/pause buttons.
- Use Vidstack seek-button slots for movie arrows and a separate LiveTvControls presentation for broadcast status and the bundled channel tray; channel changes reuse the guide URL state, and only returning to the live edge is allowed on TV.
- A channel page (?channel=) lists "Other TV channels" without search; the all-channels page owns search. Region/category/genre filters on Fresh TV and Fresh Radio use the shared FilterSelect dropdown; keeps both catalogs consistent.

## Shared branding
- Fresh TV and Fresh Radio headers use src/components/shared/live-brand.tsx and all three sections use SiteFooter; keeps branding consistent in one place.

## Media playback
- Music/radio pauses on any capture-phase video `play` event in MusicPlayerProvider; keeps audio and FreshFlix video from overlapping without coupling the players.
